---
adr: "0041"
status: Proposed
date: 2026-11-05
tags: [server, server-sdk, sdk, tests]
---

# 0041 - Require every service to provide seeding components

<AdrTable frontMatter={frontMatter}></AdrTable>

## Notation

This ADR uses [RFC 2119](https://www.rfc-editor.org/info/rfc2119/) keywords (`MUST`, `MUST NOT`,
`SHOULD`, `SHOULD NOT`, `MAY`) deliberately. Anything marked `MUST` or `MUST NOT` is not negotiable
at team level; a team that needs an exception brings the case to the architecture group.

## Context and problem statement

[ADR-0040](./0040-seed-test-data-as-the-client.md) records why the Seeder is internal tooling that
acts as the client, and what it must keep doing. Today the Seeder writes directly to the monolith's
database, with no services running ([Seeder](../../getting-started/server/seeder.md)). Under the
[service-oriented architecture](./0035-service-oriented-architecture.md), rule 2 makes each
resource's owning service the only process that reads or writes its store. The Seeder can't keep
writing to stores it doesn't own.

A proof of concept that moved part of the server into services showed what happens when nothing
replaces those writes:

- Its seeder worked through the services' APIs. It kept the Seeder API's scene contract and 16 of
  the Seeder's 36 scenes, with no CLI, no presets and no scale seeding.
- The product APIs sent mail, recorded events and gave client organizations their provider's billing
  email, side effects the Seeder never has.
- To reach the Seeder's states, four services gained 13 operations that only the Seeder's identity
  may call. These are seeding components, built one at a time with no shared contract.
- A security review found one of them reachable from the network, guarded only by the environment
  name.
- Scale data for timing the move came from the monolith's Seeder CLI and was then migrated. That
  path ends when the monolith retires.

Performance and load testing of the services can't start until something can create
production-shaped volume in them: thousands of users, hundreds of groups and thousands of
collections, configured the way the scale presets configure them today. Nothing in the services can
create it.

Seeding is also needed outside automated tests, by bulk processes. One exists today: the build that
creates seeded database images and loads them into an Azure Container Registry. Others are yet to be
defined. Today the Seeder fills one database, so an organization's data stays consistent in it. With
an independent database per service, nothing keeps that data consistent across services unless the
Seeder does.

## Considered options

- **Seed only through product APIs:** the Seeder calls the APIs the clients call.
- **One Seeder writes every service's store:** the Seeder keeps writing directly to each service's
  database.
- **Seed the monolith, then migrate:** create data with today's Seeder and move it into the
  services.
- **Every service provides seeding components:** each owning service provides components that seed
  its resources as a web API, and one Seeder coordinates them.

### Seed only through product APIs

**Pros**

- No test-only code in any service.
- Test data passes every product validation rule.

**Cons**

- Can't create the states ADR-0040 rule 1 lists.
- Sends mail, records events and makes billing changes as side effects the caller can't turn off.
- Slow at volume, because every row goes through a product request.
- The proof of concept tried it and still needed seeder-only operations.

### One Seeder writes every service's store

**Pros**

- Keeps today's bulk writes.
- No seeding code in any service.

**Cons**

- Breaks ADR-0035 rule 2.
- Couples the Seeder to every service's schema, so any service's schema change can break seeding.

### Seed the monolith, then migrate

**Pros**

- Reuses today's Seeder, presets and scale unchanged.

**Cons**

- Stops working when the monolith retires.
- Seeds only the monolith's schema, so a resource that exists only in a service can't be seeded.

### Every service provides seeding components

**Pros**

- Keeps ADR-0035 rule 2: only the owner writes its store.
- Each owner keeps its seeding current with its own schema.
- Can reach the same states as today's Seeder, and its bulk operations are meant to reach today's
  volumes.

**Cons**

- Every service carries test-only code that must stay out of its production builds.
- Seeding through the web APIs needs the services running.

## Decision outcome

Chosen option: **Every service provides seeding components**, because it is the only option that
keeps ADR-0035's data ownership and can still reach the states and volumes testing needs.

### Positive consequences

- Scale seeding and production-like data survive the move to services.
- Each owner keeps its seeding current with its own schema.
- Performance and load testing of the services becomes possible.
- Test suites keep the scene contract and change only their target.

### Negative consequences

- Every service carries test-only code that must stay out of its production builds.
- Seeding across services isn't atomic, so a failed run can leave partial data behind.
- Seeding needs the services running, for test runs and bulk processes alike.
- Bulk throughput across service boundaries is unproven.
- The Seeder produces consistency across independent databases. No database enforces it across
  services.

### Plan

1. The Seeder `MUST` remain internal tooling, as [ADR-0040](./0040-seed-test-data-as-the-client.md)
   rule 1 requires.
1. Every service that owns resources `MUST` provide seeding components for them.
   - A seeding component `MUST` be a web API that the service defines and owns. Every consumer calls
     that API with the service running, including bulk processes such as the seeded database image
     build.
   - A bulk process `MUST NOT` write a service's store except through that service's seeding
     components, as [ADR-0035](./0035-service-oriented-architecture.md) rule 2 requires.
1. A seeding component:
   - `MUST` accept Protected Data and store it as received (P01).
   - `MAY` skip validation rules that would stop production-like data from being created.
   - `MUST NOT` skip rules that protect zero knowledge or key integrity.
   - `MUST` use a provider's test or sandbox environment for any mail it sends or billing call it
     makes.
   - `MUST NOT` be present in a production build or image. A seeding component lives in an assembly
     or host that production deployments do not include, so no runtime check decides whether it is
     reachable. This is how ADR-0040 rule 1 applies to code that lives inside a service.
   - `MUST` refuse any request it cannot verify came from the Seeder.
   - `SHOULD` follow the [Service-to-Service API Standards](../server/apis/index.md)
     ([ADR-0036](./0036-service-to-service-api-standards.md)) for its web API, including their
     [bulk operations](../server/apis/bulk-operations/index.md).
1. The Seeder `MUST` seed every service's independent database and `MUST` leave an organization's
   data consistent across them after a successful run, as it is in the monolith's database today.
   - Every reference that one service holds to another service's resource `MUST` resolve to a
     resource in the owning service.
1. The Seeder `MUST` do its cryptography only through the seeder-specific SDK APIs that
   [ADR-0040](./0040-seed-test-data-as-the-client.md) rule 4 defines.
1. The Seeder `MUST` keep its library and both entry points:
   - a CLI with presets and scale seeding across every service's database, at least at parity with
     today's scale presets;
   - an API with plays, scenes, queries and cleanup, keeping today's scene contract so test suites
     change only their target.
1. Every seeding component `MUST` be able to remove what a play created, and the Seeder `MUST`
   remove it from every service.
