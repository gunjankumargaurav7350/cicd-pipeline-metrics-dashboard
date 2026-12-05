# CI/CD Pipeline Metrics Dashboard

Lightweight static HTML dashboard generator aggregating GitHub Actions and Azure DevOps pipeline run history into deployment success rate, failure counts, and average duration KPIs.

![Architecture & Pipeline Flow](./docs/architecture-pipeline-flow.svg)

## Run Locally
```powershell
node tests/test-dashboard.js
node scripts/build-dashboard.js tests/sample-runs.json dist
```

- [High-Level Design (HLD)](./docs/HLD.md)
- [Low-Level Design (LLD)](./docs/LLD.md)
