# Architecture

**Last updated:** 2026-11-28 | **Phase:** 0 | **Source:** service wiring read from the upstream `kubernetes-manifests/` files

## Level 1: Context
Who uses the system and what surrounds it.

```mermaid
flowchart LR
    shopper(["Shopper<br/>web browser"])
    operator(["Operator<br/>me"])
    github["GitHub<br/>code, pipelines, board"]
    subgraph azure["Microsoft Azure - UK South"]
        boutique["Online Boutique<br/>microservices shop on Kubernetes"]
    end

    shopper -- "browses and orders" --> boutique
    operator -- "commits code" --> github
    github -- "builds and deploys" --> boutique
    operator -- "monitors and operates" --> boutique
```

## Level 2: Containers
The services inside the shop and who calls whom.

```mermaid
flowchart LR
    shopper(["Shopper's browser"])
    loadgen["loadgenerator<br/>Python<br/>fake test traffic"]

    subgraph cluster["Kubernetes cluster"]
        frontend["frontend<br/>Go"]
        checkout["checkoutservice<br/>Go"]
        catalog["productcatalogservice<br/>Go"]
        shipping["shippingservice<br/>Go"]
        cart["cartservice<br/>C#"]
        currency["currencyservice<br/>Node.js"]
        payment["paymentservice<br/>Node.js"]
        email["emailservice<br/>Python"]
        recommend["recommendationservice<br/>Python"]
        ads["adservice<br/>Java"]
        redis[("redis-cart<br/>Redis")]
        assistant["shoppingassistantservice<br/>optional, out of scope"]
    end

    shopper -- "HTTP via LoadBalancer" --> frontend
    loadgen -.-> frontend

    frontend --> catalog
    frontend --> currency
    frontend --> cart
    frontend --> recommend
    frontend --> shipping
    frontend --> checkout
    frontend --> ads
    frontend -. "HTTP" .-> assistant

    checkout --> catalog
    checkout --> shipping
    checkout --> payment
    checkout --> email
    checkout --> currency
    checkout --> cart

    recommend --> catalog
    cart -- "Redis protocol" --> redis

    classDef external fill:#eef,stroke:#446;
    classDef store fill:#ffe,stroke:#a80;
    classDef optional stroke-dasharray: 5 5,fill:#f4f4f4,color:#666;
    class shopper,loadgen external;
    class redis store;
    class assistant optional;
```

**How to read it:** an arrow means "calls". Solid arrows between services are gRPC
(contracts in `protos/demo.proto`). Dashed means test traffic or optional.
The cylinder is a data store.

## Notes
- The default deployment is 10 services, a load generator and Redis. The shopping assistant is optional and out of scope.
- Only `frontend` is exposed to the internet. Everything else is internal.
- `checkoutservice` is the conductor: it calls six other services.
- This shows the application. Moving from Google to Azure changes the platform underneath, not these arrows. The Azure platform diagram comes in Phase 3.
