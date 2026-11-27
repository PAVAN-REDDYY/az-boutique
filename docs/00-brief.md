# Project Brief: Online Boutique, migrated from Google Cloud to Azure, demonstrating a micro-services application with cloud proper cloud migration

**Author:** Pavan Reddy | **Date:** 2025-08-27 | **Status:** Draft v1

## 1. Why this project exists
A small online retailer runs an 11-service shop ("Online Boutique") on Google
Cloud. The business wants it on Microsoft Azure: rebuildable from code,
monitored, and recoverable after a failure.

This is project is to demonstarting my architect and devops skills on how to build a secure, scalable application ruuning on azure which is migrated from google cloud. Here, I am playing every role
( solutions architect, DevOps engineer) to demo on how a real engagement
is run and to build public evidence of my skills, as groundwork for a UK
cloud and DevOps consultancy.

## 2. Source application
Online Boutique is an open-source demo shop from Google (Apache-2.0 licence).
It has 11 services written in Go, C#, Node.js, Python and Java that talk over
gRPC, plus Redis for shopping carts. It is built for Google Cloud, and the
infrastructure code in the original repository targets Google only.

## 3. Success looks like
1. The whole platform can be created from an empty Azure subscription using code,
   and removed again with code.
2. A shopper can complete checkout end to end on Azure.
3. A deliberate failure raises an alert that I can see.
4. Another engineer can deploy it using only my documents.

Exact targets (rebuild time, alert delay) will be set in the requirements step.

## 4. Scope
**In scope:** Azure foundations and cost controls, infrastructure as code,
automated build and deployment, monitoring, security hardening, resilience
testing, documentation.

**Out of scope:** changing the shop's business logic; the optional AI shopping
assistant (it depends on Google AI and database products); running in several
regions at once; real customers, real payments or real personal data.

## 5. Constraints
- **Time:** solo project so it would take a bit time and doing this in a free time.
- **Tools:** Windows with WSL 2 (Ubuntu), Git, GitHub.
- **Data and location:** UK region, demo data only.

## 6. Main risks
| Risk | What I will do |
|---|---|
| | Do offline work first; batch cloud work into short sessions |
| | Unexpected bill | Budget alerts first; tear down after each session |
| Google-specific parts are harder to replace than expected | Known weakness in the app: it charges the card before shipping and has no refund step 

## 7. How the work is organised
Twelve phases, each ending with evidence. Tasks are tracked on a GitHub Projects
board, decisions are recorded as short notes, and I write a daily log in my own words.
