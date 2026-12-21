---
adr: "0044"
status: Proposed
date: 2026-12-07
tags: [server, server-sdk]
---

# 0044 - Self-hosted topologies on named, signed releases

<AdrTable frontMatter={frontMatter}></AdrTable>

## Context and problem statement

A self-hosted customer runs the Bitwarden platform on infrastructure they operate. Bitwarden Lite is
a self-hosted deployment too: the smallest one. Today Bitwarden supports three ways to self-host,
each with its own artifact, its own way of running and upgrading, its own version pins and its own
list of databases:

| Deployment     | What the customer gets                                                                | Who runs and upgrades it                                       | Versions                                                                                                          | Databases                                     |
| -------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| Standard       | `bitwarden.sh`, a script; its setup image writes a Docker Compose file from templates | The script: `install`, `start`, then `updateself` and `update` | Core, web and Key Connector, written into the script and `version.json` by each release                           | SQL Server                                    |
| Bitwarden Lite | A `docker-compose.yml` and `settings.env`, copied from examples, running one image    | The customer, with Docker Compose: `pull`, then `up`           | The image tag; each release writes the examples' default                                                          | SQL Server, PostgreSQL, MySQL/MariaDB, SQLite |
| Kubernetes     | The `self-host` Helm chart, from `bitwarden/helm-charts`                              | The customer, with Helm: `helm upgrade`                        | Core and web defaults in the chart, written by that repository's own workflow; each chart version carries one set | SQL Server, bundled or not; PostgreSQL        |

Sources: `bitwarden/self-host` and `bitwarden/helm-charts`, `main` as of 2026-12-10, and the help
center's Bitwarden Lite instructions.

The three artifacts are maintained separately, so they drift: workflows in two repositories write
the same release's versions into each one, and nothing checks that they agree. In every topology the
customer decides when to upgrade. And all three package one product family's monolith.

Bitwarden is moving to a [service-oriented architecture](./0035-service-oriented-architecture.md)
(SOA) and to more than one product. A self-hosted customer will need to:

- **Choose a topology:** a container per service, a single process, or Kubernetes.
- **Choose products:** run only Password Manager, say, without every other product's services.
- **Choose backing services:** use a supported database and, where the topology needs one, a
  supported message broker and cache, bundled or their own.
- **Get a working set:** know that the services they install, at the versions they install, work
  together.

This ADR decides how Bitwarden packages, versions and installs the platform for self-hosted
customers.

## Considered options

- **Status quo:** each deployment keeps its own artifact, as today: it packages the services its own
  way, pins its own versions and has its own installer.
- **Compose only:** every self-hosted install runs a container per service on Docker Compose, from
  one artifact; the smallest installs run the same topology on a small host, and Kubernetes is left
  to customers.
- **Installer per topology:** each service can also run in a single process with the others, and
  each topology packages the services with its own installer and its own version pins.
- **Latest versions:** each service can also run in a single process with the others; each service
  publishes new versions continuously, with semantic versions, and declares which versions of the
  other services it was tested with; one installer resolves the latest set those declarations allow,
  and nothing is released as a whole.
- **Curated releases:** each service can also run in a single process with the others; each release
  names the services and versions tested together, and ships one installer that turns that release
  and the customer's choices into what the chosen topology runs.

|                                                     | Status quo                 | Compose only                            | Installer per topology   | Latest versions                      | Curated releases                                         |
| --------------------------------------------------- | -------------------------- | --------------------------------------- | ------------------------ | ------------------------------------ | -------------------------------------------------------- |
| A service's build runs alone or in a single process | ❌                         | ❌                                      | ✅                       | ✅                                   | ✅                                                       |
| Services release independently                      | ❌                         | ❌                                      | ❌                       | ✅                                   | ✅ releases record their versions                        |
| Customers choose a topology                         | ✅                         | ❌                                      | ✅                       | ✅                                   | ✅                                                       |
| Customers choose products                           | ❌                         | ⚠️ by editing the artifact              | ⚠️ once per artifact     | ✅                                   | ✅                                                       |
| Customers choose a database and broker              | ⚠️ differs by artifact     | ✅                                      | ⚠️ differs by artifact   | ✅                                   | ✅                                                       |
| The installed set is named and was tested together  | ⚠️ per artifact            | ⚠️ one artifact's pins                  | ⚠️ per artifact          | ❌ each install a different set      | ✅ a signed release                                      |
| One set of install questions                        | ❌                         | ✅                                      | ❌                       | ✅                                   | ✅                                                       |
| A small install's memory                            | ⚠️ one runtime per service | ❌ one runtime per service              | ✅ one runtime           | ✅ one runtime                       | ✅ one runtime                                           |
| New things to build                                 | ✅ none                    | ⚠️ moving Lite and Kubernetes customers | ⚠️ a single-process host | ❌ a single-process host, a resolver | ❌ a single-process host, the manifest and the installer |

## Decision outcome

Chosen option: **Curated releases**, because it is the only option in which a customer chooses their
topology, products and backing services from one set of questions, and installs a set of services
that was tested together.

In short: every service is built once, and those builds are arranged into one of three topologies.
Self-hosted customers are supported only on named releases, each a set of service versions tested
together. One unified installer, signed and versioned with each release, installs any choice of
products in any of the three topologies.

### How services are built and arranged

1. **One build per service.** Each service is built once, as one image and as one library. Every
   topology arranges those same builds; none has a fork of a service, and a topology is a packaging
   concern that service authors don't see.
2. **Support for a single-process topology.** Every service can also run in one process with the
   others, in one container, behind one web server that passes each request to the service it is
   for. Each service runs as it does on its own. Messages between services stay in the process and
   the services share one in-process cache, so a single-process install needs no broker and no cache
   server.
3. **Three topologies.** Bitwarden supports a container per service on Docker Compose, a single
   process for the smallest installs, and Kubernetes from a Helm chart. Each needs different backing
   services:

   |                 | A container per service    | Single process          | Kubernetes              |
   | --------------- | -------------------------- | ----------------------- | ----------------------- |
   | Database        | ✅ a supported database    | ✅ a supported database | ✅ a supported database |
   | Message broker  | ⚠️ a supported broker      | ✅ none: in process     | ⚠️ a supported broker   |
   | Network cache   | ⚠️ a shared cache          | ✅ none: in process     | ⚠️ a shared cache       |
   | Memory          | ⚠️ one runtime per service | ✅ one runtime          | ⚠️ one runtime per pod  |
   | Fault isolation | ✅ per service             | ❌ one process          | ✅ per pod              |
   | Scales out      | ❌ one host                | ❌ one host             | ✅                      |

### How versions are managed

4. **Named, tested releases.** Services publish new versions to `ghcr.io/bitwarden` continuously,
   with semantic versions. Bitwarden periodically names a release: one set of every service, at one
   version each, that passed the end-to-end tests together. Self-hosted customers are supported on
   released sets only.
   - **What a release names:** its manifest names every product, the services each needs, each
     service's version and image digest, the Helm chart's version, the databases, brokers and caches
     it supports, the topologies it supports, and the registry its images were pinned in. The
     manifest is built into the release's installer image.
   - **How a release is verified:** the installer image is signed with Cosign keyless signing, as
     every Bitwarden image in `ghcr.io` is. Its signature covers the manifest and, through the
     digests the manifest pins, every image it installs.
   - **Where its images come from:** the registry the manifest names, or a mirror of it, where the
     same digests pin the same images.
   - **Patch releases:** a fix to a released set is a new release, with its own manifest and
     installer, that changes only patch versions of services and passes the same tests.
   - **Releases never change:** a published installer image, and the manifest in it, is never edited
     or replaced.

### How a customer installs

5. **A unified installer.** One installer serves every product and every topology, in place of
   today's script, Compose examples and Helm chart settings.
   - **What it does:** it reads the administrator's choices of products, topology and backing
     services, works out the services those products need, and refuses a combination the release
     doesn't support before anything runs. Then it writes a Docker Compose file, or a Helm values
     file for Kubernetes, with every image pinned to the digest the manifest names.
   - **A version for each release:** each release publishes its version of the installer as an image
     in `ghcr.io/bitwarden`, tagged with the release's version. An administrator chooses a release
     by choosing which version of the installer to run with Docker.
   - **Upgrading:** each version of the installer installs only its own release. Upgrading is
     running a newer release's installer.
6. **Backing services from a supported list.** The customer chooses each backing service the
   topology needs from the release's supported list, bundled with the install or their own.

### Positive consequences

- A service is written, built and fixed once for every self-hosted topology and for cloud.
- A customer runs only the products they choose, on a database and broker they choose from a
  supported list.
- What a customer runs is a named, tested, signed release.
- The single-process topology needs no broker and no cache server, and about a quarter of the memory
  of a container per service.

### Negative consequences

- The single-process topology is a host the SDK has to carry, and a failure in one service takes
  every service in it down.
- In the single-process topology every service's secrets are in one process, so a flaw in one
  service exposes all of them.
- In the single-process topology every service shares one .NET version and one set of package
  versions.
- Topologies, products, databases and brokers multiply, so not every combination can be tested end
  to end every release.
- The installer and the manifest are new things to build and maintain, replacing three artifacts.

### Plan

#### Direction

- **Topologies:** publish the supported topologies, and what each needs, in the self-hosting
  documentation.
- **Single process:** add a single-process host to `Bitwarden.Server.Sdk.Service`, an in-process
  transport to `Bitwarden.Server.Sdk.MessageBroker`, and one in-process cache the services share.
- **Products:** each product names the service that is its front door, and each service declares the
  services it depends on, generated from its code and checked in CI. The installer follows those
  dependencies from the chosen products to the services to install.
- **Backing services:** each service is to declare the database, broker and cache it needs, checked
  against its code, so the installer writes only those, with their images pinned by digest.
- **Releases:** a release is named by year, month and patch, such as `2026.12.1`. Its installer
  image is published and signed beside the other self-hosted images, which Build and Release
  Engineering owns, and an administrator verifies it with the
  [Cosign command in `bitwarden/self-host`](https://github.com/bitwarden/self-host#readme).
- **ADR 0035:** amend its Versioning consequence so it no longer says self-hosted customers take the
  latest version of every service. The latest of every service is what cloud runs; self-hosted
  customers are supported on named releases.
- **The installer:** build the installer, which replaces `bitwarden.sh`, Bitwarden Lite's Compose
  file and the Helm chart's own settings.
- **Tests:** run the end-to-end tests against every topology for every release.

#### Still open

- Which databases, brokers and caches each topology supports, bundled and customer-supplied, and
  which combinations are tested end to end every release.
- How often a release is named, and which releases receive patch releases and for how long.
- The version skew a service supports with the others in a release during an upgrade.
