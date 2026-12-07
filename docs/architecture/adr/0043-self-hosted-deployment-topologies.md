---
adr: "0043"
status: Proposed
date: 2026-12-07
tags: [server, server-sdk]
---

# 0043 - Self-hosted deployment topologies

<AdrTable frontMatter={frontMatter}></AdrTable>

## Context and problem statement

A self-hosted customer runs the Bitwarden platform on infrastructure they operate. Bitwarden Lite is
a self-hosted deployment too: the smallest one. Today Bitwarden supports three ways to self-host,
each with its own artifact, its own version pins and its own list of databases:

| Deployment     | Artifact                                                                       | Versions                                              | Databases                                     |
| -------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------- | --------------------------------------------- |
| Standard       | `bitwarden.sh`, whose setup image writes a Docker Compose file from a template | core, web and Key Connector, pinned in `version.json` | SQL Server                                    |
| Bitwarden Lite | `bitwarden-lite/docker-compose.yml` and `settings.env`, running one image      | the image's tag                                       | SQL Server, PostgreSQL, MySQL/MariaDB, SQLite |
| Kubernetes     | The `self-host` Helm chart                                                     | the chart's own version, and the images' `appVersion` | SQL Server, bundled or not; PostgreSQL        |

Sources: `bitwarden/self-host` and `bitwarden/helm-charts`, `main` as of 2026-12-07.

The three artifacts are maintained separately, so they drift. And all three package one product
family's monolith.

Bitwarden is moving to a [service-oriented architecture](./0035-service-oriented-architecture.md)
(SOA) and to more than one product. A self-hosted customer will need to:

- **Choose a topology:** a container per service, one container, or Kubernetes.
- **Choose products:** run only Password Manager, say, without every other product's services.
- **Choose backing services:** use a supported database and, where the topology needs one, a
  supported message broker and cache, bundled or their own.
- **Get a working set:** know that the services they install, at the versions they install, work
  together.

This ADR decides how Bitwarden supports that spectrum: how topologies relate to the services, which
topologies are supported, what a customer installs, and how they install it.

## Considered options

### Decision 1: how a topology relates to the services

- **A build per topology:** each topology packages the services its own way, as each of today's
  three artifacts does.
- **One build per service:** each service is built once, as one image and as one library. Every
  topology arranges those same builds; none has a fork of a service.

|                                                | A build per topology           | One build per service |
| ---------------------------------------------- | ------------------------------ | --------------------- |
| A service's code is the same in every topology | ⚠️ only where packaging allows | ✅                    |
| A fix ships to every topology at once          | ❌ once per artifact           | ✅                    |
| A topology can be added without service work   | ❌                             | ✅ packaging only     |
| Each topology tested end to end                | ✅                             | ✅                    |

### Decision 2: which topologies are supported

- **A container per service:** each service in its own process and container, on Docker Compose.
- **One container:** every service in one process, in one container, for the smallest installs.
- **Kubernetes:** each service in its own pods, from a Helm chart.

Each topology needs different backing services:

|                 | A container per service    | One container           | Kubernetes              |
| --------------- | -------------------------- | ----------------------- | ----------------------- |
| Database        | ✅ a supported database    | ✅ a supported database | ✅ a supported database |
| Message broker  | ⚠️ a supported broker      | ✅ none: in process     | ⚠️ a supported broker   |
| Network cache   | ⚠️ a shared cache          | ✅ none: in process     | ⚠️ a shared cache       |
| Memory          | ⚠️ one runtime per service | ✅ one runtime          | ⚠️ one runtime per pod  |
| Fault isolation | ✅ per service             | ❌ one process          | ✅ per pod              |
| Scales out      | ❌ one host                | ❌ one host             | ✅                      |

### Decision 3: what a customer installs

- **Pins per artifact:** each artifact pins its own versions, as today.
- **The latest of everything:** each service's latest version, with nothing recording which set was
  tested together.
- **A release manifest:** each release publishes one signed manifest naming every product, the
  services each needs, each service's version and image digest, the databases, brokers and caches it
  supports, and the topologies it supports.

|                                                 | Pins per artifact | The latest of everything | A release manifest |
| ----------------------------------------------- | ----------------- | ------------------------ | ------------------ |
| The installed set was tested together           | ⚠️ per artifact   | ❌                       | ✅                 |
| Services version independently                  | ❌                | ✅                       | ✅                 |
| Every topology installs the same set            | ❌                | ✅                       | ✅                 |
| What a customer runs can be named in one string | ❌                | ❌                       | ✅ the release     |
| Its integrity can be checked before installing  | ❌                | ❌                       | ✅ signed          |

### Decision 4: how a customer installs it

- **A tool per topology:** each artifact keeps its own installer and settings, as today.
- **One installer:** one tool reads a release manifest and the customer's choices of products,
  topology and backing services, works out the services those products need, checks the choices
  against what the manifest supports, and writes what the chosen topology runs: Compose files, the
  one container's settings, or Helm values.

|                                                    | A tool per topology | One installer       |
| -------------------------------------------------- | ------------------- | ------------------- |
| One set of questions and settings                  | ❌                  | ✅                  |
| Choosing products works the same in every topology | ❌                  | ✅                  |
| An unsupported choice is refused before install    | ⚠️ per tool         | ✅                  |
| Moving between topologies                          | ❌ reinstall        | ✅ rewrite          |
| Upgrading                                          | ⚠️ per tool         | ✅ a newer manifest |

## Decision outcome

### Decision 1: how a topology relates to the services

Chosen option: **One build per service**, because a service's code, fixes and tests are then the
same in every topology, and a topology is a packaging concern that service authors don't see.

### Decision 2: which topologies are supported

Chosen option: **all three**, because they serve different customers: a container per service for
most installs, one container for the smallest, and Kubernetes for those who run everything there.

In the one-container topology, every service runs in one process with one DI container, each
service's registrations held apart from every other's, as libraries of one host. Messages go between
services in process, each kept in the sending service's outbox until every receiver has handled it,
so no broker is shipped. The network cache is one in-process store every service shares, so an
owning service's invalidation reaches every reader.

### Decision 3: what a customer installs

Chosen option: **A release manifest**, because it names, in one string, a set of services tested
together, while services keep versioning independently. A release is
[ADR 0035](./0035-service-oriented-architecture.md)'s "latest version of everything", recorded and
tested.

### Decision 4: how a customer installs it

Chosen option: **One installer**, because the customer answers one set of questions whatever the
topology, and the installer refuses a combination the release doesn't support before anything runs.

### Positive consequences

- A service is written, built and fixed once for every self-hosted topology and for cloud.
- A customer runs only the products they choose, on a database and broker they choose from a
  supported list.
- What a customer runs is a named, tested, signed release.
- The one-container topology needs no broker and no cache server, and about a quarter of the memory
  of a container per service.

### Negative consequences

- The one-container topology is a host the SDK has to carry, and a failure in one service takes
  every service in it down.
- In the one-container topology every service's secrets are in one process, so a flaw in one service
  exposes all of them.
- In the one-container topology every service shares one .NET version and one set of package
  versions.
- Topologies, products, databases and brokers multiply, so not every combination can be tested end
  to end every release.
- The installer and the manifest are new products to build and maintain, replacing three.

### Plan

- **Topologies:** publish the supported topologies, and what each needs, in the self-hosting
  documentation.
- **One container:** add library hosting to `Bitwarden.Server.Sdk.Service`, with a CI check that
  fails when a service registers something the host can't hold apart, and an in-process transport to
  `Bitwarden.Server.Sdk.MessageBroker`.
- **Products:** decide in an ADR how a product declares the services it needs, and how the installer
  works out the services a choice of products requires.
- **Backing services:** decide in an ADR which databases, brokers and caches each topology supports,
  bundled and customer-supplied, and which combinations are tested end to end every release and
  which are built and smoke-tested only.
- **Releases:** decide in an ADR the release manifest's format, how it is signed and published, and
  the version skew a service supports with the others in a release during an upgrade.
- **The installer:** decide in an ADR the installer, which replaces `bitwarden.sh`, Bitwarden Lite's
  Compose file and the Helm chart's own settings, and how a customer moves from today's artifacts to
  it.
- **Tests:** run the end-to-end tests against every topology for every release.
