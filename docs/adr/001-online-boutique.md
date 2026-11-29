# ADR-0001: Use Online Boutique as the source application

- **Status:** Accepted
- **Date:** 2026-11-29
- **Phase:** 0

## Context
I need a realistic multi-service application to build a production-style Azure
platform around. It must use several languages, have services that call each
other, hold a little state, be actively maintained, and not be locked to one cloud.

## Options considered
1. **Google's Online Boutique (microservices-demo).** Ten services plus a load
   generator in Go, C#, Node.js, Python and Java, talking over gRPC, with Redis for
   carts. Ships Kubernetes manifests, Kustomize and Helm. Actively maintained
   when I checked. Downside: its infrastructure code and tooling are Google-specific
   and must be replaced.
2. **Microsoft's AKS Store Demo.** Already built for Azure and smaller. Downside:
   less to prove, because it needs no migration.
3. **Write my own application.** Most control. Downside: time goes into app code
   instead of platform skills.

## Decision
Use Online Boutique. Migrating it from Google Cloud to Azure is itself the
evidence of skill I want to show.

## Consequences
- I must replace the Google-specific parts: cluster, Redis service, registry, build
  and monitoring.
- The upstream Apache-2.0 licence and attribution stay in place.
- The optional shopping assistant is out of scope, because it depends on Google AI
  and database products.
