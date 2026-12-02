---
layout: ../../layouts/CaseStudy.astro
title: "Logistics and telemetry systems"
description: "Warehouse automation at Hopstack and live UAV telemetry and flight control at PDRL."
company: "Hopstack · PDRL"
period: "2018 – 2024"
---

## Context

This period covered two very different operational environments: warehouse software that had to
model real physical workflows, and drone systems where software decisions had immediate
consequences in the field.

Both required the same discipline: understand the physical process, make state explicit, and
design for failure.

## Hopstack: warehouse automation

### Serverless workflows and analytics

I architected serverless workflows and self-serve analytics on AWS for tenant businesses and their
end clients. The system combined event-driven processing with a data layer that supported
operational reporting and customer-facing dashboards. The main challenge was keeping tenant
boundaries clear while sharing a common platform.

### Warehouse operations simulation

I built a simulation tool that let warehouse managers tune algorithmic workflows before changing
production behavior. Instead of adjusting parameters directly in a live warehouse, managers could
model a configuration, compare outcomes, and then apply it. The tool made operational tradeoffs
visible to the people who understood the floor.

### Marketplace and carrier integrations

I delivered marketplace and shipping-carrier integrations on the central SaaS platform. Each
integration had its own data model, failure modes, and operational expectations. The work involved
normalizing those differences behind a consistent internal interface.

### Data and EDI pipelines

I led engineering on analytics and EDI integration pipelines, connecting operational data to the
reporting and partner systems that depended on it.

## PDRL: UAV telemetry and flight control

### Cloud platform

As the first engineering hire, I helped launch the company’s cloud SaaS platform for real-time
drone telemetry and analytics. The platform ingested telemetry from aircraft, exposed live state to
operators, and stored flight data for later analysis.

### Live flight control and video

I built live UAV over-the-internet flight control and video streaming pipelines. The system had to
handle variable network conditions, preserve operator awareness, and fail in a predictable way
when connectivity degraded.

### Embedded flight controller

I engineered C++ flight-controller software on STM32 microcontrollers, including PID loops and an
RTOS. This was low-level work where timing, memory, and sensor behavior mattered, and where a
software defect could affect an aircraft in flight.

### Regulatory compliance

I built Node.js and PostgreSQL services for DGCA NPNT compliance, connecting operational workflows
to the reporting and authorization requirements that governed flight operations.

## Design decisions

- **Simulate before changing production.** Warehouse parameters are easier to reason about when
  managers can compare scenarios instead of learning from live disruption.
- **Normalize at the boundary.** Marketplace and carrier integrations differ; the internal model
  should not.
- **Make failure explicit.** Live telemetry and flight control need clear degraded modes, not
  silent retries.
- **Respect the physical system.** Embedded and operational software has constraints that pure
  web services do not.

## Outcome

Across both companies, the work connected software to physical operations: warehouse workflows,
partner integrations, live aircraft telemetry, and embedded control. The common thread was
building systems that operators could trust under real-world conditions.

> This case study is intentionally high-level. It omits customer data, internal system names, and
> exact operational metrics. A more detailed walkthrough is available privately on request.
