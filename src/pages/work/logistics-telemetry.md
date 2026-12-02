---
layout: ../../layouts/CaseStudy.astro
title: "Logistics and telemetry systems"
description: "Warehouse automation at Hopstack and live UAV telemetry and flight control at PDRL."
company: "Hopstack · PDRL"
period: "2018 – 2024"
---

<div class="case-meta">
  <div><span>Companies</span><strong>Hopstack · PDRL</strong></div>
  <div><span>Period</span><strong>2018 – 2024</strong></div>
  <div><span>Focus</span><strong>Physical systems</strong></div>
</div>

## Context

This period covered two very different operational environments: warehouse software that had to
model real physical workflows, and drone systems where software decisions had immediate
consequences in the field.

Both required the same discipline: understand the physical process, make state explicit, and
design for failure.

<figure class="diagram">
  <svg viewBox="0 0 820 390" role="img" aria-label="Two system lanes: warehouse operations through simulation and workflow engine to marketplace integrations, and UAV flight controller through telemetry cloud to operator console and video streaming.">
    <defs>
      <marker id="arrow-logistics" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 0 L 10 5 L 0 10 z" fill="var(--accent)"></path>
      </marker>
    </defs>
    <text x="20" y="38" fill="var(--muted)" font-family="ui-sans-serif, system-ui, sans-serif" font-size="10" font-weight="700" letter-spacing="0.1em">WAREHOUSE</text>
    <text x="20" y="242" fill="var(--muted)" font-family="ui-sans-serif, system-ui, sans-serif" font-size="10" font-weight="700" letter-spacing="0.1em">UAV</text>
    <g fill="var(--surface-solid)" stroke="var(--border)" stroke-width="1.2">
      <rect x="110" y="55" width="150" height="58" rx="13"></rect>
      <rect x="300" y="55" width="150" height="58" rx="13"></rect>
      <rect x="490" y="55" width="150" height="58" rx="13"></rect>
      <rect x="680" y="55" width="120" height="58" rx="13"></rect>
      <rect x="300" y="150" width="340" height="52" rx="13"></rect>
      <rect x="110" y="270" width="150" height="58" rx="13"></rect>
      <rect x="300" y="270" width="150" height="58" rx="13"></rect>
      <rect x="490" y="270" width="150" height="58" rx="13"></rect>
      <rect x="680" y="270" width="120" height="58" rx="13"></rect>
    </g>
    <g fill="var(--text)" font-family="ui-sans-serif, system-ui, sans-serif" font-size="12" font-weight="650" text-anchor="middle">
      <text x="185" y="80">Warehouse ops</text>
      <text x="375" y="80">Simulation</text>
      <text x="565" y="80">Workflow engine</text>
      <text x="740" y="80">Marketplace APIs</text>
      <text x="470" y="181">Self-serve analytics</text>
      <text x="185" y="295">Flight controller</text>
      <text x="375" y="295">Telemetry cloud</text>
      <text x="565" y="295">Operator console</text>
      <text x="740" y="295">Video streaming</text>
    </g>
    <g fill="var(--muted)" font-family="ui-sans-serif, system-ui, sans-serif" font-size="9" text-anchor="middle">
      <text x="185" y="96">orders · inventory</text>
      <text x="375" y="96">tune before apply</text>
      <text x="565" y="96">event-driven</text>
      <text x="740" y="96">carrier integrations</text>
      <text x="470" y="197">Redshift · Cube.js</text>
      <text x="185" y="311">C++ · RTOS · PID</text>
      <text x="375" y="311">real-time telemetry</text>
      <text x="565" y="311">live flight control</text>
      <text x="740" y="311">low-latency video</text>
    </g>
    <g fill="none" stroke="var(--accent)" stroke-width="1.4" marker-end="url(#arrow-logistics)">
      <path d="M260 84 H292"></path>
      <path d="M450 84 H482"></path>
      <path d="M640 84 H672"></path>
      <path d="M375 113 V142"></path>
      <path d="M260 299 H292"></path>
      <path d="M450 299 H482"></path>
      <path d="M640 299 H672"></path>
      <path d="M565 328 V360 H185 V336"></path>
    </g>
    <path d="M640 176 H265" fill="none" stroke="var(--accent)" stroke-width="1.2" stroke-dasharray="4 4" marker-end="url(#arrow-logistics)" opacity="0.55"></path>
    <text x="452" y="169" fill="var(--muted)" font-family="ui-sans-serif, system-ui, sans-serif" font-size="9" text-anchor="middle">tuning feedback</text>
    <text x="375" y="375" fill="var(--muted)" font-family="ui-sans-serif, system-ui, sans-serif" font-size="9" text-anchor="middle">operator commands</text>
  </svg>
  <figcaption>
    Warehouse software models operations before changing them; UAV software keeps a live control
    loop between the aircraft, the cloud, and the operator.
  </figcaption>
</figure>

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
