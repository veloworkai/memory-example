---
id: deploy-pipeline
title: "Deploy pipeline"
tags: [infra, releases]
updated: 2026-10-01
---
GitHub Actions builds images on merge to `main`, pushes them to ECR, and the `release` workflow in [[repo-infra]] rolls ECS services one at a time. Migrations run as a one-off task before the API rolls. Steps for humans: [[runbook-deploy]].

## Timeline
- 2026-10-01: Release workflow now gated on a version tag (Yossi M, #infra).
