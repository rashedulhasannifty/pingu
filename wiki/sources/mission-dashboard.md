---
title: "Mission Dashboard"
type: source
created: 2026-04-08
updated: 2026-04-08
tags: [portfolio, devops, personal-brand, projects, infrastructure]
sources: []
raw_path: "raw/Mission Dashboard.md"
author: "Rashedul Hasan Sojib"
url: "https://rashedulhasan.me/"
---

# Mission Dashboard

Pingu's personal portfolio website, framed as a **DevOps mission control dashboard** rather than a traditional portfolio. Built with Next.js. Currently ongoing — some content is dummy/placeholder.

## The concept

Instead of the standard "About / Projects / Contact" portfolio, the entire site is themed as an **ops dashboard**:
- Projects are "deployments" with environment labels, health status, and latency
- Work history is presented as "incident reports" with root cause analysis
- Skills are "infrastructure layers"
- Stats are "observability metrics"
- Navigation uses ops terminology: Services, Reliability, Incidents, Runbooks, CI/CD, Security, Infra, Changelog, Status

This framing communicates DevOps thinking *through the portfolio itself* — the medium is the message.

## Identity presented

| Field | Value |
|-------|-------|
| Name | Rashedul Hasan Sojib |
| Role | Software Engineer / DevOps Enthusiast |
| Location | Bangladesh |
| Email | rashedulhasansojib@gmail.com |
| GitHub | rashedulhasansojib |
| LinkedIn | rashedul-hasan-sojib |
| Tagline | "I build software like it is meant to survive production." |

## Deployments (projects as services)

### [[ServiceAtlas]]
- **Environment**: Production | **Status**: Healthy | **Latency**: 184ms
- **Stack**: Next.js, Node.js, PostgreSQL, Docker
- Automates user onboarding and account provisioning workflows
- Serves operations-heavy teams; removed manual approval bottlenecks

### [[AlertBridge]]
- **Environment**: Open Source | **Status**: Monitoring | **Latency**: 235ms
- **Stack**: NestJS, Redis, Prometheus, Grafana
- Routes and enriches multi-channel incident alerts with context
- Lowered alert fatigue by grouping and prioritizing notifications

### [[DeployBeacon]]
- **Environment**: Lab | **Status**: Scaling | **Latency**: 310ms
- **Stack**: TypeScript, GitHub Actions, Terraform, Azure
- Release assistant that validates infra and deployment readiness
- Surfaced configuration drift before release windows

## Infrastructure layers (skills as stack)

| Layer | Technologies |
|-------|-------------|
| Application | React, Next.js, Node.js, TypeScript |
| CI/CD | GitHub Actions, GitLab CI, Jenkins |
| Container | Docker, Kubernetes |
| Cloud | AWS, Azure, GCP |
| IaC | Terraform, Ansible |
| Observability | Prometheus, Grafana, ELK |

## Incident reports (problem-solving showcase)

These are presented as real incident postmortems — an excellent way to demonstrate debugging and reliability skills.

### INC-003: CI Pipeline Environment Drift
- **Impact**: Build success rate 63% → 96%
- **Root cause**: Toolchain version mismatch across local and CI runners
- **Fix**: Containerized build environment + pinned dependencies
- **Prevention**: Environment parity checks before merge

### INC-006: Authentication Latency Spike
- **Impact**: Auth API p95 890ms → 270ms
- **Root cause**: Uncached permissions lookup called on every request
- **Fix**: Short-lived cache + query optimization with indexes
- **Prevention**: Latency budget alerts per endpoint

### INC-009: Webhook Retry Storm
- **Impact**: Duplicate alert volume 4.6x → 1.2x baseline
- **Root cause**: No idempotency key handling in webhook processor
- **Fix**: Idempotency keys + backoff-aware queuing
- **Prevention**: Chaos test for duplicate-delivery scenarios

## Observability metrics

| Metric | Value |
|--------|-------|
| Repos deployed | 25 |
| Cloud services used | 12 |
| Pipelines built | 18 |
| Bugs closed | 190 |
| Automations | 31 |
| Learning streak | 42 days |
| Years learning | 6 |

## Architecture blueprints

- **Delivery flow**: PR checks → staging validation → guarded production rollout
- **Observability baseline**: Service-level metrics, structured logs, tuned alert thresholds
- **Reliability practices**: IaC, incremental hardening cycles, documented runbooks

## Current learning focus

- Distributed tracing patterns
- Cost-aware cloud architecture
- CI signal quality and flaky test reduction
- Incident response and reliability case studies

## Site navigation (full page list)

`/` Mission, `/services`, `/reliability`, `/incidents`, `/runbooks`, `/contact`, `/metrics`, `/ci-cd`, `/security`, `/infra`, `/changelog`, `/status`, `/admin`

## Notes

- Some content is **dummy/placeholder** — site is actively being built
- Built with **Next.js** (consistent with Pingu's [[Tech stack]])
- The ops-themed framing is a differentiator — most portfolios don't demonstrate DevOps *thinking* through the portfolio design itself

## Related pages

- [[About Pingu]]
- [[Tech stack]]
- [[ServiceAtlas]]
- [[AlertBridge]]
- [[DeployBeacon]]
