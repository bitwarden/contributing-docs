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

- **Choose a topology:** a container per service, one container, or Kubernetes.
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
- **One installer + multi-process only:** every self-hosted install runs a container per service on
  Docker Compose, from one artifact; the smallest installs run the same topology on a small host,
  and Kubernetes is left to customers.
- **Multiple installers + single/multi-process:** each service can also run in one process with the
  others, and each topology packages the services with its own installer and its own version pins.
- **One installer + single/multi-process + latest versions:** each service can also run in one
  process with the others; each service publishes new versions continuously, with semantic versions,
  and declares which versions of the other services it was tested with; one installer resolves the
  latest set those declarations allow, and nothing is released as a whole.
- **One installer + single/multi-process + curated versions:** each service can also run in one
  process with the others; each release names the services and versions tested together, and ships
  one installer that turns that release and the customer's choices into what the chosen topology
  runs.

|                                                    | Status quo                 | One installer + multi-process only      | Multiple installers + single/multi-process | One installer + single/multi-process + latest versions | One installer + single/multi-process + curated versions  |
| -------------------------------------------------- | -------------------------- | --------------------------------------- | ------------------------------------------ | ------------------------------------------------------ | -------------------------------------------------------- |
| A service's build runs alone or in one process     | ❌                         | ❌                                      | ✅                                         | ✅                                                     | ✅                                                       |
| Services release independently                     | ❌                         | ❌                                      | ❌                                         | ✅                                                     | ✅ releases record their versions                        |
| Customers choose a topology                        | ✅                         | ❌                                      | ✅                                         | ✅                                                     | ✅                                                       |
| Customers choose products                          | ❌                         | ⚠️ by editing the artifact              | ⚠️ once per artifact                       | ✅                                                     | ✅                                                       |
| Customers choose a database and broker             | ⚠️ differs by artifact     | ✅                                      | ⚠️ differs by artifact                     | ✅                                                     | ✅                                                       |
| The installed set is named and was tested together | ⚠️ per artifact            | ⚠️ one artifact's pins                  | ⚠️ per artifact                            | ❌ each install a different set                        | ✅ a signed release                                      |
| One set of install questions                       | ❌                         | ✅                                      | ❌                                         | ✅                                                     | ✅                                                       |
| A small install's memory                           | ⚠️ one runtime per service | ❌ one runtime per service              | ✅ one runtime                             | ✅ one runtime                                         | ✅ one runtime                                           |
| New things to build                                | ✅ none                    | ⚠️ moving Lite and Kubernetes customers | ⚠️ a single-process host                   | ❌ a single-process host, a resolver                   | ❌ a single-process host, the manifest and the installer |

## Decision outcome

Chosen option: **One installer + single/multi-process + curated versions**, because it is the only
option in which a customer chooses their topology, products and backing services from one set of
questions, and installs a set of services that was tested together.

The rules:

1. **One build per service.** Each service is built once, as one image and as one library. Every
   topology arranges those same builds; none has a fork of a service, and a topology is a packaging
   concern that service authors don't see.
2. **Three topologies.** Bitwarden supports a container per service on Docker Compose, one container
   for the smallest installs, and Kubernetes from a Helm chart. Each needs different backing
   services:

   |                 | A container per service    | One container           | Kubernetes              |
   | --------------- | -------------------------- | ----------------------- | ----------------------- |
   | Database        | ✅ a supported database    | ✅ a supported database | ✅ a supported database |
   | Message broker  | ⚠️ a supported broker      | ✅ none: in process     | ⚠️ a supported broker   |
   | Network cache   | ⚠️ a shared cache          | ✅ none: in process     | ⚠️ a shared cache       |
   | Memory          | ⚠️ one runtime per service | ✅ one runtime          | ⚠️ one runtime per pod  |
   | Fault isolation | ✅ per service             | ❌ one process          | ✅ per pod              |
   | Scales out      | ❌ one host                | ❌ one host             | ✅                      |

3. **One container, one process.** In the one-container topology every service runs in one process,
   each with its own DI container, behind one web server that passes each request to the service it
   is for. Each service is built and runs as it does on its own. Messages go between services in
   process, each kept in the sending service's outbox until every receiver has handled it, so no
   broker is shipped. The network cache is one in-process store every service shares, so an owning
   service's invalidation reaches every reader.
4. **Named, tested releases.** Services publish new versions to `ghcr.io/bitwarden` continuously,
   with semantic versions. Bitwarden periodically names a release: one set of every service, at one
   version each, that passed the end-to-end tests together. Self-hosted customers are supported on
   released sets only.
   - **A release manifest:** each release's manifest is built into that release's installer image,
     so what was tested together and the tool that installs it are one artifact. The installer image
     is signed with Cosign keyless signing, as every Bitwarden image in `ghcr.io` is, so its
     signature covers the manifest and, through the digests the manifest pins, every image it
     installs. It names every product, the services each needs, each service's version and image
     digest, the Helm chart's version, the databases, brokers and caches the release supports, and
     the topologies it supports. It names the registry its images were pinned in; an administrator
     may install from a mirror of it, where the same digests pin the same images. A copy published
     on its own can follow if Helm users, scanners or update checks need one.
   - **A patch release:** a fix to a released set is a new release, with its own manifest and
     installer, that changes only patch versions of services and passes the same tests.
   - **Releases never change:** a published installer image, and the manifest in it, is never edited
     or replaced.
5. **One installer per release.** Each release publishes its installer as an image in
   `ghcr.io/bitwarden`, tagged with the release's version; the release with the highest version is
   also tagged `latest`, and an install records the release's version, never `latest`. An
   administrator chooses a release by choosing which installer image to run with Docker; the
   installer asks no version question. It reads the manifest it carries and the administrator's
   choices of products, then topology, then backing services, works out the services those products
   need, and refuses a combination the release doesn't support before anything runs. Then it writes
   what the chosen topology runs, every image pinned to the digest the manifest names:

   | Topology                | The installer writes                                                                                                      | Which runs it  |
   | ----------------------- | ------------------------------------------------------------------------------------------------------------------------- | -------------- |
   | A container per service | A Docker Compose file, with a container for each chosen service and any bundled backing service, and their settings files | Docker Compose |
   | One container           | A Docker Compose file, with the one container and any bundled database, and its settings file                             | Docker Compose |
   | Kubernetes              | A Helm values file for Bitwarden's Helm chart, which comes from `charts.bitwarden.com`                                    | Helm           |

   An installer installs only its own release. Upgrading is running a newer release's installer,
   which moves the install to that release. Every release ships an installer, even when the
   installer's code hasn't changed, because a later release may write these files differently.

6. **Backing services from a supported list.** The customer chooses each backing service the
   topology needs from the release's supported list, bundled with the install or their own.

### How each topology is installed

In every topology the administrator runs the chosen release's installer image from
`ghcr.io/bitwarden`, which reads the manifest built into it. What it writes, and what runs that,
differ.

#### A container per service

```mermaid
flowchart LR
    Admin[Customer's administrator]
    subgraph registry ["ghcr.io/bitwarden"]
        InstallerImage[("A release's installer image, with its manifest")]
        Images[(An image per service)]
    end
    Others[("Publishers' registries: database, broker and cache images")]
    subgraph host [Customer's host]
        Installer[Installer]
        Compose[Docker Compose file and settings files]
        Services[A container per chosen service]
        Backing[Database, broker and cache: bundled, or the customer's own]
    end
    Admin -- "1. Runs it with Docker, choosing products, database and broker" --> Installer
    InstallerImage -- "2. Pulled by Docker at the chosen release's tag" --> Installer
    Installer -- "3. Writes, each image pinned by digest" --> Compose
    Compose -- "4. Docker Compose starts" --> Services
    Images -- "5. Pulled by digest" --> Services
    Others -. "6. Pulled when bundled" .-> Backing
    Services --> Backing
```

> _Perspective: for engineers and reviewers, what a container-per-service install pulls, from where,
> and what the installer writes. Container level. Omits the web vault and the edge proxy, which are
> images like any service's._

#### One container

```mermaid
flowchart LR
    Admin[Customer's administrator]
    subgraph registry ["ghcr.io/bitwarden"]
        InstallerImage[("A release's installer image, with its manifest")]
        Image[(The one-container image)]
    end
    Others[("Publishers' registries: database images")]
    subgraph host [Customer's host]
        Installer[Installer]
        Compose[Docker Compose file and settings file]
        One["One container: every chosen service in one process"]
        Database[Database: bundled, or the customer's own]
    end
    Admin -- "1. Runs it with Docker, choosing products and database" --> Installer
    InstallerImage -- "2. Pulled by Docker at the chosen release's tag" --> Installer
    Installer -- "3. Writes, the image pinned by digest" --> Compose
    Compose -- "4. Docker Compose starts" --> One
    Image -- "5. Pulled by digest" --> One
    Others -. "6. Pulled when bundled" .-> Database
    One --> Database
```

> _Perspective: for engineers and reviewers, what a one-container install pulls, from where, and
> what the installer writes. Container level. The one-container image is built from the same service
> libraries as every service's own image._

#### Kubernetes

```mermaid
flowchart LR
    Admin[Customer's administrator]
    subgraph registry ["ghcr.io/bitwarden"]
        InstallerImage[("A release's installer image, with its manifest")]
        Images[(An image per service)]
    end
    Chart[("charts.bitwarden.com: Bitwarden's Helm chart")]
    Others[("Publishers' registries: database, broker and cache images")]
    subgraph workstation [Administrator's workstation]
        Installer[Installer]
        Values[Helm values file]
    end
    subgraph cluster [Customer's cluster]
        Pods[Pods for each chosen service]
        Backing[Database, broker and cache: bundled, or the customer's own]
    end
    Admin -- "1. Runs it with Docker, choosing products, database and broker" --> Installer
    InstallerImage -- "2. Pulled by Docker at the chosen release's tag" --> Installer
    Installer -- "3. Writes, each image pinned by digest" --> Values
    Values -- "4. Helm installs the chart with it" --> Pods
    Chart -- "5. Pulled at the version the manifest names" --> Pods
    Images -- "6. Pulled by digest" --> Pods
    Others -. "7. Pulled when bundled" .-> Backing
    Pods --> Backing
```

> _Perspective: for engineers and reviewers, what a Kubernetes install pulls, from where, and what
> the installer writes. Container level._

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
- The installer and the manifest are new things to build and maintain, replacing three artifacts.

### Plan

- **Topologies:** publish the supported topologies, and what each needs, in the self-hosting
  documentation.
- **One container:** add a single-process host to `Bitwarden.Server.Sdk.Service`, an in-process
  transport to `Bitwarden.Server.Sdk.MessageBroker`, and one in-process cache the services share.
- **Products:** each product names the service that is its front door, and each service declares the
  services it depends on, generated from its code and checked in CI. The installer follows those
  dependencies from the chosen products to the services to install.
- **Backing services:** each service is to declare the database, broker and cache it needs, checked
  against its code, so the installer writes only those; the backing services' images are to be
  pinned by digest as the release's own are. Which ones each topology supports, bundled and
  customer-supplied, and which combinations are tested end to end every release, are still to be
  set.
- **Releases:** a release is named by year, month and patch, such as `2026.12.1`, and its installer
  image is published and signed beside the other self-hosted images, which Build and Release
  Engineering owns. An administrator verifies it before running it as for any Bitwarden image, with
  the [Cosign command in `bitwarden/self-host`](https://github.com/bitwarden/self-host#readme). How
  often a release is named, which releases receive patch releases and for how long, and the version
  skew a service supports during an upgrade are still to be set.
- **ADR 0035:** amend its Versioning consequence so it no longer says self-hosted customers take the
  latest version of every service. The latest of every service is what cloud runs; self-hosted
  customers are supported on named releases.
- **The installer:** build the installer, which replaces `bitwarden.sh`, Bitwarden Lite's Compose
  file and the Helm chart's own settings, and design how a customer moves from today's artifacts to
  it.
- **Tests:** run the end-to-end tests against every topology for every release.
