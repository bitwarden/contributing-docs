---
sidebar_position: 4
---

# Self-hosted installs

**Audience:** Engineers working on the self-hosted installer or the services it installs.

This page shows how a self-hosted install works in each topology that
[ADR 0044](../adr/0044-self-hosted-deployment-topologies.md) supports. In every topology the
administrator runs the chosen release's installer image from `ghcr.io/bitwarden`, which reads the
manifest built into it. What it writes, and what runs that, differ.

| Topology                | The installer writes                                                                                                      | Which runs it  |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------- | -------------- |
| A container per service | A Docker Compose file, with a container for each chosen service and any bundled backing service, and their settings files | Docker Compose |
| One container           | A Docker Compose file, with the one container and any bundled database, and its settings file                             | Docker Compose |
| Kubernetes              | A Helm values file for Bitwarden's Helm chart, which comes from `charts.bitwarden.com`                                    | Helm           |

## A container per service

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

## One container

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

## Kubernetes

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
