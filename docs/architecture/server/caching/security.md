---
sidebar_position: 3
---

# Security

Notation follows the [Caching index](./index.md#notation).

A service cache exposes nothing that the owner's API does not already return. Only the owner can
write it, readers see only what they could ask the owner for, and Vault Data stays encrypted.

## Who can read and write

- All services share one Redis. Each service owns the keys that start with its name and connects as
  its own Redis user.
- The owner's user `MUST` be able to read and write only the owner's own keys. Every other service's
  user `MUST` be able only to read them.
- Redis grants a reader the owner's whole key prefix, so the reader's client checks the scope and
  owner of each entry before it answers from it, as
  [reading an entry](./service-caches.md#reading-an-entry) describes.
- Commands that reach keys a service cannot name, such as `KEYS`, `SCAN`, and `FLUSHALL`, are
  withheld from every service.
- Outside development, a service with a service cache configured refuses to start without its own
  Redis user.
- Connections to Redis use TLS on a private network.

When several services run together in one process, an in-memory cache that enforces the same rules
takes the place of Redis.

## What the cache holds

- **What the API returns, and no more.** An entry is the resource as the owner's API returns it to
  any caller with the read scope.
- **No server secrets.** Secrets the server keeps and the API never returns, such as authenticator
  secrets, API keys, and an account's security stamp, are never cached.
- **Vault Data stays encrypted.** Clients encrypt Vault Data before it reaches any server, and the
  cache holds it encrypted, exactly as the database does.
- **Keys are identifiers.** Every entry is keyed by identifiers, never by text such as an email
  address.

## Keeping entries correct

- **Never stale.** An entry is replaced by a tombstone before its change commits, and a change that
  cannot reach Redis is refused by default.
- **No eviction.** Redis `MUST` be configured never to evict keys, so a tombstone cannot disappear
  before it expires. An owner fills nothing when Redis is configured otherwise.

## Turning caching off in an incident

Feature flags turn caching off for every service, for one service, or for one resource. Turning it
off is always safe, since owners stop filling entries and readers stop using them while changes
still write tombstones.

A separate emergency flag stops refusing changes that cannot reach Redis, and turns caching off at
the same level. A change it lets through can leave a stale entry in Redis until the entry expires,
so once Redis is back, caching stays off for the longest entry lifetime before changes are refused
again.

## Known trade-offs

- A compromised reader can read the owner's entries directly, for any organization or person, within
  the resources it is allowed to read. It could already ask the owner's API for the same data, so
  nothing new is exposed. What changes is detection, since a read from Redis never reaches the
  owner's logs.
- An owner that lets changes proceed while Redis is unavailable accepts a stale copy of that data
  until the entry expires. This is why it `MUST NOT` do so for data that grants or removes access.
