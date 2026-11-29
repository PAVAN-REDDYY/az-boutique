# Online Boutique on Azure

A production-style migration of Google's [Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo) microservices demo to **Microsoft Azure (AKS, UK South)**, built phase by phase the way a contractor would deliver it to a client, with evidence at every step.

> **Status:** Phase 1 in progress. Nothing is deployed to Azure yet, by design: Phases 0 and 1 run entirely on a laptop.

## Why this project exists

This is to demonstarte micro-services application running on azure which is migrated from gcp.

## The scenario

A small retailer has an 11-service e-commerce app on Google Cloud and wants it on Azure. It should be **repeatable** (rebuilt from code), **secure**, **monitored**, **recoverable**, and **cheap enough to run in dev**, and another engineer should be able to operate it from the documentation alone.

## Progress

| Phase | Focus | Status |
|---|---|---|
| 0 | Requirements, architecture, threat model, cost | In progress (Well-Architected review pending) |
| 1 | Run it locally, dependency map, dev environment | In progress |
| 2 | Azure foundations and governance | Planned |
| 3 | Infrastructure as Code (Terraform) | Planned |
| 4 | CI and supply-chain security | Planned |
| 5 | GitOps and progressive delivery | Planned |
| 6 | Observability and SLOs | Planned |
| 7 | Security hardening | Planned |
| 8 | Load, chaos and disaster-recovery testing | Planned |
| 9 | Operations and FinOps | Planned |
| 10 | Handover and portfolio | Planned |
| 11 | Stretch: AWS EKS port | Planned |

## Documentation

| Doc | What it covers |
|---|---|
| [Brief](docs/00-brief.md) | Goal, scope and constraints |
| [Requirements](docs/01-requirements.md) | What the system must do, with measurable targets |
| [Architecture](docs/02-architecture.md) | C4 diagrams |
| [Threat model](docs/03-threat-model.md) | What could go wrong and how it's handled |
| [Cost estimate](docs/04-cost-estimate.md) | Planned spend and the budget cap |
| [Decisions (ADRs)](docs/adr/) | Why each significant choice was made |

## Repository layout

```
app/    Vendored upstream application (Apache-2.0), see app/UPSTREAM.md
docs/   Requirements, architecture, threat model, cost, decisions
```

More folders appear as the phases need them.

## Scope

**In:** the 11 core services, Azure platform, CI/CD, observability, security, testing, operations.
**Out (v1):** `shoppingassistantservice` (depends on Google AI services), rewriting business logic, multi-region active/active.

## Cost discipline

This is a demo with no real customers. Cloud resources are created for short sessions and destroyed afterwards, with a hard budget cap and alerts. See the [cost estimate](docs/04-cost-estimate.md).

## Credits and licence

The application code in `app/` is Google's Online Boutique, used under the Apache-2.0 licence. See [`app/UPSTREAM.md`](app/UPSTREAM.md) for the exact source version and any local changes. Everything else in this repository is my own work.
