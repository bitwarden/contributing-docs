---
sidebar_position: 1
---

# Request-local caching

Notation follows the [Caching index](./index.md#notation).

While a service handles one request, it remembers the answer to every read it sends to another
service through that service's client. The same read made again in that request is answered from
memory. Any write forgets everything remembered. It needs no code and is on for every request.

## Example

The Vault Service handles one request that checks the caller's membership in an organization three
times, saves a change, then checks again.

| Step | What the Vault Service does                         | Sent to the owner? | Remembered afterward |
| ---- | --------------------------------------------------- | ------------------ | -------------------- |
| 1    | Reads the membership                                | Yes                | The membership       |
| 2    | Reads it again, from another check                  | No                 | The membership       |
| 3    | Reads it again, at the same moment as another check | No, both share one | The membership       |
| 4    | Sends a write to another service                    | Yes                | Nothing              |
| 5    | Reads the membership again                          | Yes                | The membership       |

## Rules

- Only reads (`GET` and `HEAD`) sent to Bitwarden services through their clients are remembered.
  Calls to anything else, such as a payment provider, never are.
- A read is the same read only when it has the same address, including its query, fields, and
  paging, the same context, and the same caller.
- Successful answers and `404 Not Found` are remembered. Errors, `429 Too Many Requests`, and
  timeouts are not.
- A request has one memory, shared by all of the service's clients. A write sent to any service, or
  saved to the service's own database, forgets every answer it holds, before the write is sent and
  again once it is answered. A write to one service can change what others answer, so forgetting
  everything is the rule that is always right, and a request always sees its own writes.
- A read answered from a [service cache](./service-caches.md) is remembered the same way.
- The memory is bounded, at 256 answers or 4 MiB per request. Past that, reads are sent as normal.

## Opting out

An answer lives for one request and is forgotten as soon as the request writes anything. The only
code it could mislead is code that waits, within one request, for another service's answer to
change.

- Code that polls another service `MUST` read without the memory, for that call or for the whole
  endpoint.
- Message handlers and jobs remember nothing by default. One that asks the same question more than
  once for one item of work `MAY` turn the memory on around that item.

Developers `SHOULD` ask for what they need where they need it, instead of passing answers between
methods to save a call.
