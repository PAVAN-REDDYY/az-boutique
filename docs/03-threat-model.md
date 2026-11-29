# Threat model: checkout flow

**Last updated:** 2026-11-28 | **Method:** STRIDE on the Level 2 diagram | **Scope:** demo shop, fake data only

STRIDE letters: S spoofing, T tampering, R repudiation, I information disclosure, D denial of service, E elevation of privilege.

| ID | Where | Threat | What could happen | What we'll do | Phase | Status |
|----|-------|--------|-------------------|---------------|-------|--------|
| T-01 | Browser to frontend to checkout to payment | I | Card details cross the edge on plain port 80 and move between services unencrypted | TLS at the entry point; network rules around payment; fake test cards only | 5, 7 | Open |
| T-02 | Public frontend | D | The frontend is open to the whole internet on port 80, and the manifests have no rate limiting or firewall, so a flood of requests can slow or stop the shop | Web application firewall or ingress rate limits; autoscaling | 5, 8 | Open |
| T-03 | cartservice to Redis | I, T | Redis has no password in the default manifest, so any compromised pod in the cluster could read or change carts | Network rules allowing only cartservice to reach Redis; decide on a managed Redis with authentication (ADR) | 3, 7 | Open |
| T-04 | Any service to any service | E | The default manifests include no network policies, so one compromised service can call every other service, including payment | Default-deny network policies plus explicit allows | 7 | Open |
| T-05 | GitHub to Azure deployment path | S, E | If the pipeline's Azure credentials leak, an attacker could deploy or delete anything | Passwordless login (OIDC) instead of stored keys; least-privilege role; protected main branch | 2, 4 | Open |
| T-06 | Terraform state and secrets | I | Terraform state can contain secrets, and this repository is public | Remote state with restricted access; `.gitignore` for state and variable files; secret scanning; Key Vault | 2, 4, 7 | Open |
| T-07 | Every service | D | No `replicas` is set, so each service runs as one copy and a crash interrupts it (links to REQ-02, REQ-03) | At least two copies of key services; autoscaling; keep the existing health probes | 8 | Open |
| T-08 | Orders and payments | R | Orders are not stored and there is no refund step, so after a shipping failure the customer is charged with no record to prove or fix it | Accepted for this demo (REQ-06); log key events; recommend an order store in the handover notes | 6, 10 | Accepted |
| T-09 | Container images and dependencies | T | Some build images are pinned by digest, but others use floating tags such as `redis:alpine`, so a changed upstream image could slip in | Pin images; vulnerability scanning; image signing; dependency alerts | 4 | Open |
| T-10 | Cluster administrator access | S, E | Anyone with cluster admin rights can do anything, so weak identity could mean the whole platform is lost | Sign in with Entra ID and MFA; least-privilege roles; no shared admin accounts | 2, 3, 7 | Open |

## Accepted risks
- T-08 is accepted because this is a demo shop (see REQ-06).
- T-01 is accepted only for the demo, because fake test cards are used and no real data is processed.

## Review
Re-run this model in Phase 7, and again whenever the architecture changes.
