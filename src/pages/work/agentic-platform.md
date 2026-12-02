---
layout: ../../layouts/CaseStudy.astro
title: "Agentic AI infrastructure at BitGo"
description: "Building the execution, review, and evaluation layers for an org-wide agentic development platform."
company: "BitGo"
period: "2025 – present"
---

## Context

AI coding agents were moving from individual experiments into everyday engineering work. That
created a different set of problems: agents needed isolated execution environments, a consistent
way to receive tasks and tools, guardrails around what they could change, and a feedback loop that
measured whether they were actually helping.

I worked on the platform layer that made those workflows safe and repeatable across the
engineering organization.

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

> This case study is intentionally high-level. It omits internal system names, repository counts,
> incident volumes, and exact performance metrics. A more detailed walkthrough is available
> privately on request.
