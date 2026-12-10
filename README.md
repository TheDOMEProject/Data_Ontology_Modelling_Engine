# DOME: Data Ontology Modelling Engine

**One shared model of your organisation's data that people and AI can read, change and trust. Open source, self-hostable, built on tools you already know.**

> **Status: early design stage. There is no working code yet.**
> What exists today is a researched design, a draft specification and a roadmap. We are looking for people to help shape all three, and to write the first code with us.

## Why DOME?

The best idea in platforms like Palantir Foundry is the **ontology**. Tables stop being rows and become real-world things (customers, shipments, cases, machines) that people and AI can look up, link together and act on, with permissions that follow the data.

That idea is locked behind a price tag and a vendor, yet almost everything around it already exists as open source: Apache Iceberg, PostgreSQL, Temporal, Keycloak, Open Policy Agent, Apache Superset and many more. What is missing is the layer in the middle.

DOME is that layer, developed in the open:

1. **A small, rigorous core** that defines object types, link types, validated Actions and permissions.
2. **An open specification** ([draft here](spec/ontology-spec-v0.1.md)) so other tools can implement and interoperate with it.
3. **Proven open-source parts** underneath, not rewritten from scratch.
4. **Neutral governance** as the long-term goal, so no single company can close it.

## What DOME is, and what it is not

| DOME is | DOME is not |
| --- | --- |
| An ontology, Actions and permissions layer | A new database, query engine or pipeline tool |
| A specification plus a reference implementation | A single closed product |
| Self-hostable on one modest server, scalable later | Cloud-only |
| Built to be understood and extended by a small team | A clone of every Foundry feature |

## Architecture (planned)

```mermaid
flowchart TB
  subgraph Users["People and AI agents"]
    U1["Apps and analytics"]
    U2["Notebooks"]
    U3["AI agents via MCP"]
  end

  subgraph DOME["DOME core (new code)"]
    O["Ontology registry<br/>object types and links"]
    A["Actions engine<br/>validated writes and audit"]
    P["Permission model<br/>markings and policies"]
    API["Ontology API and SDKs"]
  end

  subgraph Open["Proven open-source building blocks"]
    D["Data: Iceberg, PostgreSQL, DuckDB, Spark, Trino"]
    W["Workflows: Temporal, Dagster"]
    S["Security: Keycloak, OPA"]
    G["Catalog and lineage: OpenMetadata, OpenLineage"]
  end

  U1 --> API
  U2 --> API
  U3 --> API
  API --> O
  API --> A
  A --> P
  O --> D
  A --> W
  P --> S
  O --> G
```

The core is the only part we expect to write from scratch. See the [roadmap](#roadmap) for the order.

## Two install profiles (goal)

- **Lite:** one server, Docker Compose, small local AI models, no paid services. For small teams, NGOs, researchers and public bodies.
- **Enterprise:** adds Spark, Trino, Kafka, OpenSearch and multi-zone high availability. Same ontology and API as Lite, so nothing is rewritten when an organisation grows.

## Roadmap

| Phase | Goal | Done when |
| --- | --- | --- |
| 1. Foundation | Spec v0.1, ontology registry, object index and API | One pilot organisation runs one real workflow |
| 2. Operational MVP | Actions with write-back, a first app builder, a permission model | Three organisations in production without our help |
| 3. AI and scale | Ontology-grounded AI agents, MCP server, pipeline builder, public security audit | Ten organisations and outside maintainers |
| 4. Enterprise | Air-gapped installs, shareable packages, long-term support releases | Support available from at least one company or foundation |

Dates are deliberately left out. We would rather tell you honestly what is done than promise when.

## How to help

You do not need to be an expert. Pick what suits you:

- **Read the [draft spec](spec/ontology-spec-v0.1.md)** and tell us what is unclear, wrong or missing. Open an issue or a discussion.
- **Try to model your own domain** (a hospital ward, a food bank, a warehouse) in the spec's format and tell us where it broke.
- **Pick up an issue.** Anything labelled [`good first issue`](../../labels/good%20first%20issue) is written for newcomers. Issues labelled `needs expert` are open design problems.
- **Share experience.** If you have run Iceberg, Temporal or OPA in production, we want to hear where this design will hurt.
- **Spread the word** in your community, kindly and honestly.

Start with [CONTRIBUTING.md](CONTRIBUTING.md). Everyone taking part agrees to our [Code of Conduct](CODE_OF_CONDUCT.md).

## Licence

Apache License 2.0. See [LICENSE](LICENSE).

## Naming and trademarks

DOME stands for Data Ontology Modelling Engine. It is **not** the DERI Ontology Management Environment, an older ontology editor of the same name. .
