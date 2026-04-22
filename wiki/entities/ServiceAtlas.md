---
title: ServiceAtlas
type: entity
created: 2026-04-08
updated: 2026-04-08
tags: [project, devops, production, onboarding, automation]
sources: ["[[mission-dashboard]]"]
---

# ServiceAtlas

Production service that automates user onboarding and account provisioning workflows. Featured on [[mission-dashboard|Mission Dashboard]] portfolio.

## Overview

| Field | Value |
|-------|-------|
| Environment | Production |
| Status | Healthy |
| Latency | 184ms |
| Stack | Next.js, Node.js, PostgreSQL, Docker |

## What it does

Automates the manual approval and setup pipelines that operations-heavy teams deal with for frequent account setup requests. Removes human bottlenecks from provisioning workflows.

## Technical notes

- Uses the same core stack as [[Muktipath]] (Next.js + Node.js + PostgreSQL)
- Dockerized — consistent with the container layer in Pingu's [[Tech stack]]
- Production-grade: healthy status, sub-200ms latency

## Related pages

- [[mission-dashboard|Mission Dashboard]]
- [[AlertBridge]]
- [[DeployBeacon]]
- [[Tech stack]]
