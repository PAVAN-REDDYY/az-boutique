# Requirements

**Project:** az-boutique | **Last updated:** 2026-11-28 | **Status:** Draft v1

These are the promises this platform must keep. Each has a number I can test.
Targets marked *provisional* will be re-checked once I have measured real results.

| ID     | Promise               | Target                        | How I will check                         | Phase |
---------------------------------------------------------------------------------------------------------------------
| REQ-01 | Product pages are fast | 95% of page loads under 1 second | Load test with the shipped load generator | 8 |
| REQ-02 | Checkout stays up | 99.9% availability per month | Uptime check, alert and dashboard | 6, 8 |
| REQ-03 | A crashed service recovers | Back automatically within minutes | Kill a service on purpose and time it | 8 |
| REQ-04 | The whole environment can be rebuilt from code | Provisional: within 60 minutes | A timed rebuild from an empty subscription | 3, 8 |
| REQ-05 | Carts may be lost on restart | Accepted for this demo | Documented decision | 3 |
| REQ-06 | Orders are not stored | Accepted limitation (demo shop) | Documented in the brief | 0 |
| REQ-07 | Dev cost is capped | £50 per month; sessions destroyed afterwards | Azure budget alerts | 0, 2 |

## Note
- **REQ-04** is provisional. I will measure the first real rebuild in Phase 3 and revise the number, recording why.
- **REQ-07**: I will set X after pricing the dev environment in the Azure Pricing Calculator (Phase 0 cost estimate).

## Known limitations of the source application
Found by reading the code, and accepted because this is a demo shop:
- Orders are not saved anywhere. Checkout returns a result and sends an email, but no database stores the order.
- The default Redis for carts uses temporary storage, so carts disappear when it restarts.
- Each service runs a single copy by default, so one crash interrupts that step until it restarts.
- Checkout charges the card before shipping and has no refund step, so a shipping failure after payment is not undone.
