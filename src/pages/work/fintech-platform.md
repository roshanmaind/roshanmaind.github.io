---
layout: ../../layouts/CaseStudy.astro
title: "Fintech platform engineering at InCred Money"
description: "KYC modules, gRPC microservices, regulated approval flows, and a customer-facing investments platform."
company: "InCred Money"
period: "2024 – 2025"
---

<div class="case-meta">
  <div><span>Company</span><strong>InCred Money</strong></div>
  <div><span>Period</span><strong>2024 – 2025</strong></div>
  <div><span>Focus</span><strong>Regulated platform engineering</strong></div>
</div>

## Context

InCred Money operates in a regulated environment where onboarding, approvals, and transaction
flows have to be both fast and auditable. The platform was growing from a set of product-specific
services into a broader investment platform, which put pressure on service boundaries, deployment
automation, and access control.

I worked across the backend, from customer-facing KYC flows to the infrastructure that supported
regulated operations.

<figure class="diagram">
  <svg viewBox="0 0 820 340" role="img" aria-label="Fintech platform flow: client to KYC modules to gRPC services to transaction engines, with approval service, audit log, and deployment platform.">
    <defs>
      <marker id="arrow-fintech" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 0 L 10 5 L 0 10 z" fill="var(--accent)"></path>
      </marker>
    </defs>
    <rect x="172" y="22" width="568" height="228" rx="18" fill="none" stroke="var(--accent)" stroke-width="1" stroke-dasharray="5 5" opacity="0.4"></rect>
    <text x="190" y="42" fill="var(--muted)" font-family="ui-sans-serif, system-ui, sans-serif" font-size="10" font-weight="650" letter-spacing="0.08em">REGULATED WORKFLOWS</text>
    <g fill="var(--surface-solid)" stroke="var(--border)" stroke-width="1.2">
      <rect x="20" y="62" width="132" height="62" rx="13"></rect>
      <rect x="192" y="62" width="150" height="62" rx="13"></rect>
      <rect x="382" y="62" width="150" height="62" rx="13"></rect>
      <rect x="572" y="62" width="150" height="62" rx="13"></rect>
      <rect x="382" y="170" width="150" height="62" rx="13"></rect>
      <rect x="572" y="170" width="150" height="62" rx="13"></rect>
      <rect x="192" y="280" width="530" height="38" rx="12" fill="var(--surface-muted)"></rect>
    </g>
    <g fill="var(--text)" font-family="ui-sans-serif, system-ui, sans-serif" font-size="13" font-weight="650" text-anchor="middle">
      <text x="86" y="89">Client</text>
      <text x="267" y="89">KYC modules</text>
      <text x="457" y="89">gRPC services</text>
      <text x="647" y="89">Transaction engines</text>
      <text x="457" y="197">Approval service</text>
      <text x="647" y="197">Audit log</text>
      <text x="457" y="304">Kubernetes · ArgoCD · Jenkins</text>
    </g>
    <g fill="var(--muted)" font-family="ui-sans-serif, system-ui, sans-serif" font-size="9" text-anchor="middle">
      <text x="86" y="105">onboarding</text>
      <text x="267" y="105">forms · docs · state</text>
      <text x="457" y="105">service contracts</text>
      <text x="647" y="105">balances · orders</text>
      <text x="457" y="213">two-step review</text>
      <text x="647" y="213">actor · decision · time</text>
    </g>
    <g fill="none" stroke="var(--accent)" stroke-width="1.4" marker-end="url(#arrow-fintech)">
      <path d="M152 93 H184"></path>
      <path d="M342 93 H374"></path>
      <path d="M532 93 H564"></path>
      <path d="M457 124 V162"></path>
      <path d="M532 201 H564"></path>
      <path d="M457 280 V240"></path>
    </g>
  </svg>
  <figcaption>
    KYC and investment flows share gRPC service contracts, an explicit approval service, and an
    auditable decision trail.
  </figcaption>
</figure>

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
equities. The work extended existing transaction engines into new investment products rather than
building a separate stack, which kept consistency in balances, orders, and reporting.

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
