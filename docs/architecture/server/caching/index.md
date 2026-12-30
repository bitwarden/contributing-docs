# Caching

**Audience:** Developers and AI agents designing or implementing caching in server services.

Services in Bitwarden's
[service-oriented architecture](../../adr/0035-service-oriented-architecture.md) read each other's
data through APIs, and caching keeps that affordable. The server SDK provides it, and a developer
declares what may be cached instead of writing caching code. By default, a service cache never
answers with data older than the last committed change to it.

## Notation

The keywords `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, and `MAY` are to be interpreted as
described in [RFC 2119](https://www.rfc-editor.org/info/rfc2119/).

Text in braces, such as `{service}`, is a placeholder for a value.

## Why services cache

A service that owns data answers for it, and every other service asks the owner through its
[API](../apis/index.md). Some questions are asked far more often than the data changes. Every
product service checks a person's membership in an organization on every request, and a single sync
can ask the same question many times, in many services. Without caching, each of those questions is
a network call and a database query, and the cost grows with the number of services involved.

[ADR 0035](../../adr/0035-service-oriented-architecture.md) sets the boundaries. Service clients
`SHOULD` use a network cache, any cache `MUST` be owned and invalidated by the owning service, and
serving from a cache `MUST NOT` bypass authorization the owner would otherwise enforce.

## Private caches and service caches

There are two kinds of cache, and they have different needs.

|                     | Private cache                                       | Service cache                                          |
| ------------------- | --------------------------------------------------- | ------------------------------------------------------ |
| **Who writes it**   | The service that owns it                            | The service that owns the data                         |
| **Who reads it**    | The same service                                    | Other services, through the owner's client             |
| **What it holds**   | Whatever the service chooses                        | Resources exactly as the owner's API returns them      |
| **How fresh**       | As fresh as the service chooses                     | Never older than the last committed change, by default |
| **Where it lives**  | In memory, Redis, or both                           | Redis, under the owner's key prefix                    |
| **How it is built** | [FusionCache](../../adr/0028-adopt-fusion-cache.md) | The server SDK, calling Redis directly                 |

A **private cache** is one a service keeps for its own use, such as a value that is expensive to
compute. Only the service that writes it reads it, so the service decides what staleness it can
tolerate. Private caches follow [ADR 0028](../../adr/0028-adopt-fusion-cache.md) and use
FusionCache, whose in-memory layer, backplane, and fail-safe options suit that purpose.

A **service cache** is owned by one service and read by others. Its readers are different services,
deployed separately and running different versions, and many of the answers they read decide access,
such as a person's role in an organization. A stale entry would grant access that has already been
removed. A service cache therefore has needs a private cache does not:

- Every reader sees only what the owner's API would return to it.
- By default, no reader sees data older than the last committed change.
- The format of an entry is a contract between the owner and every reader.

A service cache cannot use FusionCache. Keeping an entry fresh needs Redis to refuse a write that is
older than what it already holds, checked and written in one step, and FusionCache's writes always
overwrite. [How service caches work](./service-caches.md#why-not-fusioncache) explains why.

## What is cached

Three mechanisms make up caching between services:

- **[Request-local caching](./request-local-caching.md)** remembers the answers to the reads a
  service makes while it handles one request, until the request writes anything. It is automatic.
- **[Read-one caching](./service-caches.md#read-one-caching)** keeps one resource, read by its
  identifier or another unique key, in the owner's service cache.
- **[Read-many caching](./service-caches.md#read-many-caching)** keeps one caller's whole list in
  the owner's service cache, for lists of one narrow shape.

Everything else is read from the owner. Lists of other shapes and computed answers are not cached,
since keeping them fresh depends on someone listing every table that can change them.

```mermaid
flowchart LR
  subgraph vault["Vault Service"]
    handler["Request handler"]
    client["Organization Service client"]
  end
  org["Organization Service"]
  redis[("Redis")]
  db[("Organization database")]
  handler --> client
  client -->|"1. reads the entry"| redis
  client -->|"2. on a miss, calls the API"| org
  org -->|"3. reads"| db
  org -->|"4. writes the entry"| redis
```

> _Perspective: For developers, how a read of another service's data is answered from that service's
> cache. Container level, showing one owner and one reader. Omits request-local caching and the
> invalidation of an entry when its data changes._

## Rules

Services `MUST` follow these rules for service caches:

1. Only the owner writes its service cache. Other services read it through the owner's client.
2. An entry `MUST` be the resource as the owner's API returns it to any caller with the read scope.
   An attribute that depends on who is asking `MUST NOT` be cached.
3. A read `MUST NOT` be cached unless a reader can repeat its whole authorization: the read scope
   and the owner of the data.
4. A change to cached data `MUST` invalidate its entries before it commits. A change that cannot
   reach the cache is refused, unless the owner has declared that a stale copy of that data does no
   harm. An owner `MUST NOT` make that declaration for data that grants or removes access.
5. An entry `MUST NOT` hold anything the owner's API does not return, such as secrets the server
   keeps.
6. Developers declare what may be cached. The server SDK reads, writes, and invalidates entries, and
   service code `MUST NOT` write to a service cache directly.

[Security](./security.md) covers who can read and write a service cache, what it holds, and how
caching is turned off in an incident.

## Correct by construction, not by care

A cache is usually kept fresh by care: every developer who changes the data remembers to invalidate
every entry that holds it. That works until one change, in one code path, forgets. In a service
cache the mistake is silent, and it can leave a person with access that was revoked.

Service caches are built so that nobody has to remember anything:

- **The read writes the entry.** An entry is filled only by the owner's own read, so the cached copy
  is always exactly what the owner would answer.
- **The database sees every change.** The server SDK watches every insert, update, and delete of a
  cached table in the owner's database layer, whichever code makes it, and invalidates the affected
  entries before the change commits. Nobody lists what invalidates what. A bulk update of a cached
  table, which bypasses that layer, is refused.
- **Redis decides the race.** Each entry carries the version of the row it was read from, and Redis
  refuses a write older than what it holds, in the same step that checks it. A slow request can
  never put back data that a change has already replaced.
- **Unsafe declarations do not start.** A service refuses to start with a read whose authorization a
  reader could not repeat, or a list whose answer depends on another table. A database cascade into
  a cached table that nobody declared stops the service in development and tests, and logs a warning
  elsewhere. Each mistake is caught before it reaches anyone.

The cost is that only reads of a known shape can be cached. A read that does not fit stays an
ordinary call to the owner, which is always correct.
