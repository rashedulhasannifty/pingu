---
title: AlertBridge
type: entity
created: 2026-04-08
updated: 2026-04-08
tags: [project, devops, open-source, incident-management, observability]
sources: ["[[mission-dashboard]]"]
---

# AlertBridge

Open-source incident alert routing and enrichment system. Featured on [[mission-dashboard|Mission Dashboard]] portfolio.

## Overview

| Field | Value |
|-------|-------|
| Environment | Open Source |
| Status | Monitoring |
| Latency | 235ms |
| Stack | NestJS, Redis, Prometheus, Grafana |

## What it does

Routes and enriches multi-channel incident alerts with context. Solves the "alert fatigue" problem for teams managing multiple service owners and noisy alert streams by grouping and prioritizing notifications.

## Technical notes

- **NestJS** backend — notable because the [[mission-dashboard|Mission Dashboard]] portfolio itself is also built with Next.js/NestJS, showing Pingu's comfort with the Node.js ecosystem on both frontend and backend
- **Redis** for fast alert processing/queuing
- **Prometheus + Grafana** for observability — the same stack listed in Pingu's infrastructure layers
- Open source — demonstrates willingness to build in public

## Relevance to DevOps career

This project directly demonstrates core DevOps competencies:
- Incident management workflow design
- Alert tuning and noise reduction
- Observability tooling (Prometheus/Grafana)
- Understanding of on-call pain points

## Related pages

- [[mission-dashboard|Mission Dashboard]]
- [[ServiceAtlas]]
- [[DeployBeacon]]
- [[Tech stack]]
