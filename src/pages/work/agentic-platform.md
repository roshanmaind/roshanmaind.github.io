---
layout: ../../layouts/CaseStudy.astro
title: "Agentic AI infrastructure at BitGo"
description: "Building the execution, review, and evaluation layers for an org-wide agentic development platform."
company: "BitGo"
period: "2025 – present"
---

<div class="case-meta">
  <div><span>Company</span><strong>BitGo</strong></div>
  <div><span>Period</span><strong>2025 – present</strong></div>
  <div><span>Focus</span><strong>Agentic infrastructure</strong></div>
</div>

## Context

AI coding agents were moving from individual experiments into everyday engineering work. That
created a different set of problems: agents needed isolated execution environments, a consistent
way to receive tasks and tools, guardrails around what they could change, and a feedback loop that
measured whether they were actually helping.

I worked on the platform layer that made those workflows safe and repeatable across the
engineering organization.

<figure class="diagram">
  <svg viewBox="0 0 820 330" role="img" aria-label="Agentic platform flow: issue to harness to sandbox to pull request, with model runtime, code review, and evaluation feedback.">
    <defs>
      <marker id="arrow-agentic-case" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 0 L 10 5 L 0 10 z" fill="var(--accent)"></path>
      </marker>
    </defs>
    <rect x="360" y="20" width="210" height="230" rx="18" fill="none" stroke="var(--accent)" stroke-width="1" stroke-dasharray="5 5" opacity="0.45"></rect>
    <text x="465" y="312" fill="var(--muted)" font-family="ui-sans-serif, system-ui, sans-serif" font-size="10" text-anchor="middle">sandboxed execution</text>
    <g fill="var(--surface-solid)" stroke="var(--border)" stroke-width="1.2">
      <rect x="20" y="45" width="140" height="62" rx="13"></rect>
      <rect x="200" y="45" width="140" height="62" rx="13"></rect>
      <rect x="380" y="45" width="140" height="62" rx="13"></rect>
      <rect x="560" y="45" width="140" height="62" rx="13"></rect>
      <rect x="380" y="165" width="140" height="62" rx="13"></rect>
      <rect x="560" y="165" width="140" height="62" rx="13"></rect>
      <rect x="200" y="165" width="140" height="62" rx="13"></rect>
    </g>
    <g fill="var(--text)" font-family="ui-sans-serif, system-ui, sans-serif" font-size="13" font-weight="650" text-anchor="middle">
      <text x="90" y="72">Issue</text>
      <text x="270" y="72">Harness</text>
      <text x="450" y="72">Sandbox</text>
      <text x="630" y="72">Pull request</text>
      <text x="450" y="192">Model runtime</text>
      <text x="630" y="192">Code review</text>
      <text x="270" y="192">Evaluation</text>
    </g>
    <g fill="var(--muted)" font-family="ui-sans-serif, system-ui, sans-serif" font-size="9" text-anchor="middle">
      <text x="90" y="88">ticket context</text>
      <text x="270" y="88">tools · done</text>
      <text x="450" y="88">isolated workspace</text>
      <text x="630" y="88">scoped change</text>
      <text x="450" y="208">provider abstraction</text>
      <text x="630" y="208">per-repo rubrics</text>
      <text x="270" y="208">cost · accuracy · latency</text>
    </g>
    <g fill="none" stroke="var(--accent)" stroke-width="1.4" marker-end="url(#arrow-agentic-case)">
      <path d="M160 76 H192"></path>
      <path d="M340 76 H372"></path>
      <path d="M520 76 H552"></path>
      <path d="M450 107 V157"></path>
      <path d="M520 196 H552"></path>
      <path d="M630 227 V262 H270 V235"></path>
    </g>
    <path d="M270 165 V115" fill="none" stroke="var(--accent)" stroke-width="1.2" stroke-dasharray="4 4" marker-end="url(#arrow-agentic-case)" opacity="0.6"></path>
    <text x="285" y="145" fill="var(--muted)" font-family="ui-sans-serif, system-ui, sans-serif" font-size="9">feedback</text>
  </svg>
  <figcaption>
    Task context flows through a harness into an isolated session; review and evaluation feed back
    into the harness and runtime.
  </figcaption>
</figure>

## What I built

### Sandboxed execution

The core of the platform is a Kubernetes-based execution environment for agent sessions. Each
session gets an isolated workspace, a controlled set of tools, and a lifecycle that cleans up
after itself. The goal was to let agents operate with enough freedom to be useful without giving
them unrestricted access to production systems or developer credentials.

### Task-swappable harnesses

Different engineering tasks need different context, tools, and review rules. Rather than building
one monolithic agent, we used a harness layer that defines how a task is presented, which tools
are available, and what “done” means. That made it possible to support several production
workflows on shared execution infrastructure.

### Developer agents

One workflow converts issue-tracker tickets into pull requests. The agent reads the issue,
inspects the repository, makes a scoped change, runs the relevant checks, and opens a PR with a
summary of what it did. The hard parts were not the model calls; they were repository context,
change scoping, test selection, and knowing when to stop and ask for help.

### Automated code review

I built a review system that grades pull requests against per-repository rubrics for security,
accuracy, and quality. The rubrics evolve from production incidents and review feedback, so the
system improves as the organization learns. The output is structured enough to be useful in CI and
specific enough that reviewers can act on it.

### Evaluation

Agent quality is multi-dimensional. A cheaper model that is wrong more often is not a win, and a
more accurate model that takes too long may not fit the workflow. I built an evaluation framework
that compares agents on cost, accuracy, and latency over representative datasets, so changes could
be judged on evidence rather than anecdotes.

### Model-agnostic runtime

The original runtime was tightly coupled to one vendor’s agent tooling. I led the migration to a
model-agnostic architecture with a provider abstraction, configurable harness behavior, and
token-efficiency improvements such as structured edits and parallel tool calls. That reduced
lock-in and made it possible to route different tasks to different models.

### Knowledge graph

I worked on an entity-linked knowledge graph that ingests engineering data and exposes it through
retrieval. The point was to give agents and developers grounded context — repositories, services,
ownership, incidents, and relationships — instead of relying on whatever happened to be in a
prompt.

## Design decisions

- **Isolation over convenience.** Agents run in sandboxes even when a faster path would be to let
  them operate directly on a host. The blast radius matters more than the setup cost.
- **Harnesses, not one super-agent.** Task-specific harnesses are easier to evaluate, secure, and
  change than a single prompt that tries to handle everything.
- **Evaluation before optimization.** Cost and latency work only makes sense after there is a
  reliable accuracy signal.
- **Model-agnostic by default.** Provider-specific features are useful, but the core runtime
  should not depend on one vendor’s roadmap.

## Outcome

The platform moved agent workflows from ad-hoc experiments into repeatable engineering tooling:
isolated execution, automated review, structured evaluation, and a runtime that can adapt as models
change. The work required close collaboration with platform, security, and developer-experience
teams, and a lot of iteration on the boundary between automation and human review.
