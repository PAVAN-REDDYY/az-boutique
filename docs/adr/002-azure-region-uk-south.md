# ADR-0002: Use UK South as the primary Azure region

- **Status:** Accepted
- **Date:** 2026-11-29
- **Phase:** 0

## Context
The platform must run in Azure. I am based in the UK and the intended users and
any future clients are in the UK, so I want data to stay in the UK and latency to
be low. The reliability target (REQ-02) will eventually need redundancy inside a
region, and a recovery region may be useful later.

## Options considered
1. **UK South (London).** Has three availability zones, so services can be spread
   across separate datacentres. Its paired region is UK West.
2. **UK West (Cardiff).** Also in the UK, but Microsoft's region list shows no
   availability zones, so it offers less built-in redundancy.
3. **A region outside the UK (for example North Europe or West Europe).** Might
   offer wider service choice, but data would leave the UK and UK users would see
   higher latency.

## Decision
Use **UK South** (`uksouth`) as the single primary region. Consider UK West only as
a recovery region later, if the cost is justified.

## Consequences
- Terraform will set the location to `uksouth`.
- I must check that each service I plan to use is available in UK South, and check
  its price in the Azure Pricing Calculator (prices differ by region).
- The cluster can be spread across zones later when I work on reliability.
- Running in several regions at once is out of scope for version 1.

## Source
Microsoft Learn, "List of Azure regions" (learn.microsoft.com/en-us/azure/reliability/regions-list), checked 2026-11-29.
