# 04 – Cost Estimate (Phase 0)

**Date:** 29 Nov 2026
**Region:** UK South
**Prices:** Microsoft Azure Retail Prices list, pay-as-you-go, GBP, Linux. Rough planning figures, not a quote.
**Azure account sign-up date:** 20/11/2026  →  £200 credit expires: 30 days after sign-up

## 1. What this project is (and is not)
- A **demo / portfolio project**. There are **no real customers**, no SLA, no real money flowing through the shop.
- Servers are **not left running**. Most work is done locally; real Azure is used only for short **test sessions** of about 1–2 hours.
- At the end there is one **"release rehearsal"**: a fake production go-live where I use the shop from outside, as a customer would, to prove it works. Then everything is destroyed.
- After every session the **disposable cluster is destroyed** (Terraform destroy, with deleting the resource group as the backup).
- Because nobody depends on it, the AKS **Free tier** and single replicas are acceptable here. In a real engagement for a paying client these would change (see threat T-07 and the handover notes).

## 2. How cost works (the rule I am planning around)
Cloud bills for resources that **exist**, not for the time I am actively using them. cost = rate × time the resource exists. So the plan is: create late, destroy early, and never leave anything behind.

Two resource groups:
| Group | Contents | Lifetime |
|---|---|---|
| `rg-boutique-shared` | Container registry, Terraform state storage | Kept for the project (about 30 days) |
| `rg-boutique-dev` | AKS cluster, nodes, disks, IPs, load balancer, logs | Created per session, destroyed after |

## 3. Prices used (UK South, GBP)
| Item | Price | Notes |
|---|---|---|
| VM Standard_D2s_v5 (2 vCPU, 8 GB), Linux | £0.0835 / hour | "expected" node |
| VM Standard_B2s (2 vCPU, 4 GB), Linux | £0.0355 / hour | "lean" node, burstable, may throttle under load |
| OS disk, Standard SSD E10 (one per node) | £7.94 / month ≈ £0.011 / hour | billed while it exists |
| Container registry, Basic | £0.1253 / day | includes 10 GB storage |
| Log Analytics ingestion | ≈ £2.17 / GB | assumed no free allowance (conservative) |
| Public IP, Standard | ≈ £0.004 / hour each | taken from other regions' price rows, UK South row not retrieved: **verify** |
| Load balancer (Standard) | ≈ £0.025 / hour all-in | **my assumption, not retrieved: verify in calculator** |
| AKS control plane (Free tier) | £0 | nodes and the rest still billed |
| Redis in-cluster container | £0 extra | runs on the same nodes |
| Terraform state storage | ≈ £0.10 total | assumption |

Cluster running cost per hour = nodes × (VM + disk) + 2 IPs + load balancer:
- Lean (2 × B2s): **≈ £0.13 / hour**
- Expected (2 × D2s_v5): **≈ £0.22 / hour**
- Worst (3 × D2s_v5): **≈ £0.32 / hour**

## 4. Three scenarios
| | Lean | Expected | Worst case |
|---|---|---|---|
| Plan | 6 sessions × 1 h + 2 h rehearsal | 12 sessions × 2 h + 4 h rehearsal | 20 sessions × 2 h + 24 h rehearsal, **plus one cluster forgotten for 7 days** |
| Cluster-hours | 8 | 28 | 232 |
| Nodes | 2 × B2s | 2 × D2s_v5 | 3 × D2s_v5 |
| Cluster cost | £1.01 | £6.21 | £73.34 |
| Registry (30 days) | £3.76 | £3.76 | £3.76 |
| State storage | £0.10 | £0.10 | £0.10 |
| Logs (GB ingested) | 1 GB → £2.17 | 5 GB → £10.83 | 20 GB → £43.31 |
| **Subtotal** | £7.03 | £20.89 | £120.51 |
| **+25% safety margin** | **≈ £9** | **≈ £26** | **≈ £151** |

Reading it: my realistic plan costs about **£26 of the £200 credit**. Even the bad case stays under £200. The two things that move the number most are **forgetting to destroy** (an expected-size cluster left running costs about £5 a day, about £37 a week) and **log volume**.

## 5. Decisions that follow
- **REQ-07 spending cap: £75** (about 3× expected). Anything beyond that means something is wrong.
- **Budget alerts (set up in Phase 2):** 50% (£37.50), 80% (£60), 100% (£75), emailed to me. Alerts warn me; they do not stop spending.
- **Log rule:** only turn on log collection in the observability phase and during the rehearsal, not for every session.
- **REQ-04 recovery time:** keep the provisional 60 minutes: if the cluster is lost I rebuild everything from code.
- **Always:** check the Azure Cost Management page at the end of every session.

## 6. Open items
1. Confirm UK South public IP and load balancer prices in the Azure Pricing Calculator.
2. Node size is an assumption. In Phase 1/2 check real usage and adjust the estimate.
3. **Redis:** Azure Cache for Redis (Basic/Standard/Premium) retires on 30 Sep 2028 and creating new caches is blocked for new customers since 1 Apr 2026. Phase 3 ADR chooses between Redis in the cluster (free, same as upstream) and Azure Managed Redis (more production-like, extra cost, not priced yet).
