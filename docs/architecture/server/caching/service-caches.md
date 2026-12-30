---
sidebar_position: 2
---

# How service caches work

Notation follows the [Caching index](./index.md#notation).

A service cache holds resources that one service owns and other services read. The owner fills an
entry when it answers a read, and replaces the entry with a tombstone just before a change to its
data commits. Readers check each entry before they answer from it, and call the owner whenever a
check fails.

## Key concepts

| Term          | Meaning                                                                                       |
| ------------- | --------------------------------------------------------------------------------------------- |
| **Owner**     | The service that owns the data. The only service that writes its entries.                     |
| **Reader**    | The owner's client, running inside another service. It reads entries and never writes one.    |
| **Entry**     | A resource as the owner's API returns it, with the version and owner of the row it came from. |
| **Version**   | A number on the row that increases with every change.                                         |
| **Tombstone** | What replaces an entry when its row changes. It holds no data and expires on its own.         |

Each entry's key starts with the owner's name, such as `{service}:membership:{id}`, and is built
only from identifiers, never from text such as an email address.

## Reading an entry

Before answering from an entry, a reader checks that:

- the operation is cacheable, from the owner's published contract;
- its own credential holds the operation's read scope;
- the entry is not a tombstone, and is in a format the reader understands;
- the entry's owner, such as an organization, is the one the call names; and
- the entry holds every field the call asks for.

If any check fails, the entry is missing, or Redis is slow or unreachable, the reader calls the
owner as if there were no cache. The answer is the same either way, only slower.

## Read-one caching

A read of one resource, by its identifier or another unique key, `MAY` be cached. The owner writes
the entry as it answers a read. A change does not write the new version. It writes a tombstone for
the old one, and the next read fills the entry from the database, so the read is the only code that
writes an entry.

A slow request that read the row before a change cannot put the old data back:

```mermaid
sequenceDiagram
  participant A as Request A (slow read)
  participant B as Request B (change)
  participant R as Redis
  A->>A: reads the row at version 7, then stalls
  B->>R: tombstone: version 7 is dead
  B->>B: commits version 8
  A->>R: write version 7
  R-->>A: refused, version 7 is dead
  Note over R: the next read fills version 8
```

> _Perspective: For developers, why a slow read cannot overwrite a change in a service cache.
> Component level, inside one owner. Omits the reader, which only ever sees the tombstone or
> version 8._

- The tombstone is written before the change commits, so the change cannot commit without the cache
  being told. A change that fails to commit leaves only the tombstone, and readers call the owner
  until it expires.
- A fill that arrives long after its database read is dropped, so a tombstone always outlives any
  fill it has to refuse.
- A read that finds no row by a key within its owner, such as a person's membership in one
  organization, caches that answer too. A row that later arrives at that key replaces the entry with
  a tombstone.
- Related rows that a resource includes, such as a group's members, invalidate its entry when they
  change.
- An entry lives for ten minutes by default. That lifetime is a backstop, and invalidation is what
  keeps entries fresh.

## Read-many caching

A list `MAY` be cached only when it has this shape:

- It is the caller's own rows, at an API path of its own, and takes no filter, no sort, and no
  context but the caller.
- Its rows come from one table, chosen by a fixed condition and returned in a fixed order on that
  table's own columns, ending in a unique column.
- It holds at most a declared number of rows.
- Each resource is built from its row alone.

The owner keeps the caller's whole list as one entry, and readers take the page they want from it.
Because the list depends only on one table and the caller, the only thing that can change the answer
is a change to a row of that table. Any change to a row replaces the entries of the person the row
named before the change and after it with a tombstone, whatever columns changed and whether the row
moved into or out of the list. The tombstone lasts about a minute, and readers call the owner until
it expires.

The owner always reads one row more than the declared maximum, so a caller with more rows than that
is never cached and is always answered from the database.

A reader never sorts an entry again. A reader's sort order for text can differ from the database's,
which is why a cached list cannot take a sort.

## When Redis is unavailable

Reads go to the owner. A change to cached data is refused with `503 Service Unavailable` before it
commits, since the owner cannot write the tombstone. An owner `MAY` declare that changes proceed for
data where a stale copy does no harm, and `MUST NOT` do so for data that grants or removes access.

## Declaring a cached read

A developer declares a read cacheable in the owner's query: how a row becomes the resource, which
key it is read by, and any related rows it includes. Registering the query turns caching on for its
resource, and the owner's published contract tells readers which operations are cached. Calling
services write nothing.

The server SDK checks each declaration when the service starts and refuses to start on one it cannot
keep correct:

- an operation whose authorization a reader could not repeat, such as a role or permission check, an
  endpoint filter, or a hand-written rule; and
- a list that takes a filter or sort, or whose condition or order reads another table.

A database cascade through a foreign key into a cached table `MUST` be declared with the read. An
undeclared one stops the service in development and tests, and logs a warning elsewhere.

An attribute that depends on who is asking is declared as such. It is never cached, and a read that
asks for it goes to the owner.

## Why not FusionCache

[ADR 0028](../../adr/0028-adopt-fusion-cache.md) adopts FusionCache, and private caches use it.
Service caches call Redis directly instead, since FusionCache lacks the one feature they depend on:
a conditional write. Read-one and read-many caching rely on Redis refusing a fill that is older than
what it holds, or that a tombstone marks dead, checked and written in one step. FusionCache's writes
to Redis always overwrite.

FusionCache can skip a write after reading what Redis holds, but the check and the write are then
two steps. A change that lands between them is overwritten, and the stale copy stays until it
expires. Much of what service caches hold decides access, so that copy would be access that should
already be gone.

Little of FusionCache would remain in use:

- Its in-memory layer, fail-safe, eager refresh, and backplane each serve or write data without the
  version check, so a service cache would turn them all off.
- It stores its own envelope in Redis, so every reader would run FusionCache or parse its format,
  with the owner, scope, and format checks still layered on top.
- What remains, protection when many requests miss one entry and hit and miss metrics, is simpler to
  build beside the cache than to reach through FusionCache.
