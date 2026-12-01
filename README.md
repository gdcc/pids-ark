# Dataverse ARK Persistent Identifier Provider

A standalone Java Service Provider Interface plugin enabling native **Archival Resource Key** persistent identifier support in **Harvard Dataverse 6.x+** without modifying core application code.

Originally engineered by [OBRA Incorporated](https://obra.openscience.ph) ([OpenScience.ph](https://openscience.ph)) and maintained under the Global Dataverse Community Consortium (GDCC).

---

## Overview

Starting with version 6.x, Harvard Dataverse introduced a modular Service Provider Interface (`dataverse.spi.pidproviders.directory`) for persistent identifiers. This plugin implements Dataverse's `PidProvider` and `PidProviderFactory` interfaces to provide **initial, local-minting ARK support** without modifying core application code.

### Scope & How Resolution Works
* **Local Minting (Similar to `PermaLink`)**: This provider mints locally unique ARKs inside Dataverse's database (`ark:<NAAN>/<shoulder><identifier>`) and does **not** call an external per-object registration or metadata-push API (such as EZID or dARK).
* **Out-of-Band Prefix Resolution**: Global resolution relies on registering your 5-digit institutional **NAAN** (via [ARKs.org](https://arks.org)) and configuring a one-time prefix redirect rule at your resolver (such as [N2T.net](https://n2t.net) longest-prefix matching) pointing your NAAN/shoulder to your Dataverse URL.
* **Preventing Collisions Across Systems**: Because this plugin checks uniqueness only within your local Dataverse database, each Dataverse installation or external system sharing a NAAN **must** be assigned its own dedicated, non-overlapping shoulder (e.g., `x1`, `x2`, `x3`).

### Key Features
* **Zero Core Modifications**: Installs as an external JAR into Dataverse's SPI directory.
* **Prefix-Based Global Resolution**: Pre-configured for N2T.net and ARKs.org longest-prefix matching.
* **Modern-Form ARK Compliance**: Emits modern-form ARKs (`https://n2t.net/ark:...`) with seamless backward-compatible resolution for legacy classic-form (`ark:/...`) identifiers.
* **Flexible Namespace Partitioning**: Supports arbitrary organizational shoulders (e.g. `x1`, `x2`, `x3`).
* **MicroProfile & JVM Config**: Fully configurable via standard Dataverse container environment variables and Payara system properties.
* **Zero Marginal Cost**: Eliminates recurring per-deposit commercial registration fees for academic institutions.

---

## Quick Start

### 1. Build the JAR
Compile the plugin using Apache Maven:
```bash
mvn clean package
```
The compiled artifact will be generated at `target/dataverse-ark-1.0.0.jar`.

### 2. Configure Docker Compose
Mount the compiled JAR into your Dataverse container's SPI directory:

```yaml
services:
  dataverse:
    image: gdcc/dataverse:latest
    environment:
      # --- ARK PERSISTENT IDENTIFIER SPI CONFIGURATION ---
      - 'dataverse_spi_pidproviders_directory=/dv/spi-providers'
      - 'dataverse_pid_providers=ark'
      - 'dataverse_pid_default__provider=ark'
      - 'dataverse_pid_ark_type=ark'
      - 'dataverse_pid_ark_label=Institutional ARK Repository'
      - 'dataverse_pid_ark_authority=YOUR_NAAN_HERE'
      - 'dataverse_pid_ark_shoulder=YOUR_SHOULDER_HERE'
      - 'dataverse_pid_ark_base__url=https://n2t.net/ark:'
      - 'dataverse_pid_ark_separator=/'
    volumes:
      - ./spi-providers:/dv/spi-providers
```

### 3. Start or Restart Dataverse
When Dataverse boots, Payara's SPI loader automatically detects and registers the provider:
```text
INFO: Initializing ArkPidProvider: id=ark, authority=YOUR_NAAN, shoulder=YOUR_SHOULDER, baseUrl=https://n2t.net/ark:
```

---

## Configuration Reference

The provider reads parameters defined via container environment variables or Payara JVM system properties:

| Environment Variable | System Property | Description | Default Value |
| :--- | :--- | :--- | :--- |
| `dataverse_pid_providers` | `dataverse.pid.providers` | Active PID provider IDs (comma-separated) | `ark` |
| `dataverse_pid_default__provider` | `dataverse.pid.default-provider` | Default provider for new datasets | `ark` |
| `dataverse_pid_ark_type` | `dataverse.pid.ark.type` | SPI provider type selector | `ark` |
| `dataverse_pid_ark_label` | `dataverse.pid.ark.label` | Human-readable label displayed in UI | `ARK` |
| `dataverse_pid_ark_authority` | `dataverse.pid.ark.authority` | Your 5-digit institutional NAAN | *(Required)* |
| `dataverse_pid_ark_shoulder` | `dataverse.pid.ark.shoulder` | Reserved opaque shoulder prefix (e.g., `x3`) | `""` *(Optional)* |
| `dataverse_pid_ark_base__url` | `dataverse.pid.ark.base-url` | Global resolver prefix URL | `https://n2t.net/ark:` |
| `dataverse_pid_ark_separator` | `dataverse.pid.ark.separator` | Delimiter between NAAN and identifier | `/` |

---

## Modern-Form vs. Classic-Form ARKs

Per the [ARK Alliance July 2025 documentation standard update](https://arks.org/news/2025-07-28-documentation-change-from-classic-to-modern-arks/), this provider defaults to emitting **Modern-Form ARKs** (`ark:14373/...` resolving via `https://n2t.net/ark:...`) without the slash after `ark:`. 

To guarantee permanent interoperability, the provider also supports dual-resolution for legacy **Classic-Form ARKs** (`ark:/14373/...` resolving via `https://n2t.net/ark:/...`). Both forms are treated as equivalent in perpetuity.

---

## Institutional Background

This provider was engineered as part of the **OpenScience.ph** sovereign research repository infrastructure, supporting persistent, zero-marginal-cost scientific discoverability for Philippine higher education institutions and regional academic commons.

---

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
