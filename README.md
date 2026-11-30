# LenzOne

**An AKS operations management platform.** LenzOne discovers existing AKS clusters and onboards them into a CMDB,
gives operators access through Azure Lighthouse, and runs cluster changes through approval-gated plan, run, and
verify steps, keeping the audit evidence for each step.

I design and build it hands-on: application code, Azure infrastructure as code, and the CI/CD pipeline.

> The product source is private. This repository is a short public overview for portfolio review.
> A live walkthrough is available on request.

## Overview

| | |
|---|---|
| Role | Architect and hands-on developer |
| Period | October 2026 – present |
| Scale | 960+ commits, 60+ backend service domains |
| Backend | Python, FastAPI, PostgreSQL |
| Frontend | Nuxt 3, Vue 3, Vuetify |
| Infrastructure | Terraform on Azure (Container Apps, PostgreSQL Flexible Server, Key Vault, Container Registry, Application Gateway WAF) |
| CI/CD | Azure Pipelines with SBOM generation, image scanning and signing, and approval-gated releases |
| Status | DEV running on Azure; staging and production defined in Terraform |

## Architecture

```mermaid
flowchart LR
  user([Operators]) -->|HTTPS| agw[Application Gateway WAF]
  subgraph vnet[Azure VNet - private endpoints]
    agw --> fe[Frontend<br/>Container App]
    fe --> be[Backend API<br/>Container App]
    be --> pg[(PostgreSQL)]
    be --> kv[Key Vault]
  end
  be -.-> mon[Azure Monitor]
```

## Highlights

- **AKS operations:** cluster discovery and CMDB onboarding, delegated operator access with Azure Lighthouse, and
  approval-gated cluster changes with plan, run, and verify steps.
- **Change governance:** intake → approval → execution → verification, with separation of duties and audit records.
- **Private by default:** data services behind private endpoints; secrets read from Key Vault with managed identities.
- **Secure delivery:** every build produces an SBOM and a vulnerability scan; production releases deploy only an
  approved, signed build.

## Contact

InHwan Jung — Cloud Solution Architect (Azure, AKS, Platform Engineering), Seoul

© 2026 InHwan Jung. All rights reserved.
