# ADR-0003: Accept that orders are not stored

- **Status:** Accepted
- **Date:** 2026-11-29
- **Phase:** 0

## Context
Reading the source application, I found that checkout builds the order, sends a
confirmation email and returns the result. I found no database code in the
checkout, payment, shipping or email services, and nothing that saves an order.
The only stored state is the shopping cart in Redis, which by default uses
temporary storage. My requirement REQ-06 records this.

## Options considered
- **A. Accept and document it.** Cheapest, keeps the application unchanged, and
  fits a demo shop.
- **B. Add an order database.** Gives real order history, but changes the
  application, adds cost and work, and my brief puts application changes out of scope.
- **C. Recommend an order store in the handover notes.** Costs almost nothing now
  and tells a future client what a real launch would need.

## Decision
Choose **A now**, together with **C** in the handover notes.

## Consequences
- There are no orders to back up or restore, so recovery drills focus on rebuilding
  the platform, not on restoring data.
- Evidence that checkout works will come from test runs and logs, not from a database.
- Threat T-08 (no record of orders, no refund step) stays marked "Accepted".
- Before this application is used with real customers, persistent order storage and
  refund handling must be added.
- Revisit this decision if the project scope grows.
