---
layout: ../../layouts/CaseStudy.astro
title: "Fintech platform engineering at InCred Money"
description: "KYC modules, gRPC microservices, regulated approval flows, and a customer-facing investments platform."
company: "InCred Money"
period: "2024 – 2025"
---

## Context

InCred Money operates in a regulated environment where onboarding, approvals, and transaction
flows have to be both fast and auditable. The platform was growing from a set of product-specific
services into a broader investment platform, which put pressure on service boundaries, deployment
automation, and access control.

I worked across the backend, from customer-facing KYC flows to the infrastructure that supported
regulated operations.

## What I built

### End-to-end KYC modules

I owned the architecture and delivery of KYC modules spanning the frontend, backend, and data
layer. The work included form flows, document handling, validation, state transitions, and the
integration points required to move a customer through onboarding. The design had to handle
partial completion, retries, and review states without losing track of where a customer was.

### gRPC microservices migration

I led the migration of backend infrastructure to a gRPC-based microservices architecture. That
included defining service contracts, moving existing behavior behind them, and standing up CI/CD
and deployment on Kubernetes with ArgoCD and Jenkins. The main challenge was doing this
incrementally: the old system had to keep serving traffic while new services took over
responsibilities.

### Access control and governance

Regulated financial operations need more than a permission check. I directed a technical overhaul
of access control and governance infrastructure, including a two-step review system for
operational approvals. The design made approvals explicit, auditable, and harder to bypass
accidentally, while still fitting into existing operational workflows.

### Investment platform

I architected and delivered a customer-facing investment platform for digital gold and unlisted
equities. The work extended existing transaction engines into new products rather than building a
separate stack, which kept consistency in balances, orders, and reporting. It also opened a new
revenue stream for the business.

## Design decisions

- **Incremental migration over a rewrite.** Service contracts and deployment automation let us
  move behavior piece by piece without a flag day.
- **Auditability as a first-class requirement.** Approval state, actor identity, and decision
  history were part of the data model, not an afterthought.
- **Reuse the transaction core.** New investment products extended existing engines where possible,
  reducing the number of places where money movement could go wrong.
- **Operational tooling matters.** A control is only useful if the people running the process can
  use it under real deadlines.

## Outcome

The platform shipped new KYC and investment capabilities, moved core backend services onto a
gRPC-based architecture, and strengthened the controls around regulated approvals. The work
required coordination across product, compliance, and operations, and a careful balance between
delivery speed and auditability.

> This case study is intentionally high-level. It omits customer data, internal system names, and
> exact business metrics. A more detailed walkthrough is available privately on request.
