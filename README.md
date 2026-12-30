# Moisés Santos

**Senior Platform Engineer and DevSecOps Lead.** I build AWS and Kubernetes platforms, and the delivery, security and compliance practices around them.

12 years in cloud infrastructure, across fintech, gaming, travel and cybersecurity.

[LinkedIn](https://www.linkedin.com/in/mzsantoz/) · [Email](mailto:me@mzsantoz.com)

## Selected work

| Where | What I did | Result |
|---|---|---|
| **FanDuel** (via Mindera) | Led the cloud architecture to move 300+ Java microservices from EC2 to EKS, with Terraform and ArgoCD | 42% lower compute cost, 99.99% uptime |
| **Sigtech AI** (via Out.Cloud) | Architected a Kubernetes CI/CD platform with self-hosted GitHub Actions | Deploys cut from 45 to 4 minutes, 200+ a day |
| **TUI Group** (via COCUS AG) | Automated the mobile delivery lifecycle across AWS and Azure | $1.2M saved per year on infrastructure |
| **Feroot Security** | Own AWS infrastructure, DevOps, security and GRC | Led SOC 2 Type 2 and PCI DSS |

## What I work with

- **Cloud:** AWS (EKS, ECS, Lambda, Kinesis, API Gateway), GCP, Azure
- **Platform:** Kubernetes, Terraform, Terragrunt, ArgoCD, Istio, KEDA, Docker
- **Delivery:** GitHub Actions, Jenkins, Buildkite, Bitrise
- **Observability:** OpenTelemetry, Prometheus, Grafana, Loki, Datadog
- **Security and compliance:** SOC 2, PCI DSS, Vanta, SSO/SAML, Okta, Ory
- **Languages:** Go, Python, TypeScript, Bash

## Projects

**CarFlipper** (2025 to 2026, retired). An AI product that watched car marketplaces and alerted buyers to good deals. I designed, built and ran it.

```mermaid
flowchart LR
    Web["Web app<br/>Next.js"] --> API["API and search workers<br/>Go"]
    Bot["Telegram bot<br/>Node.js"] --> Crawler["Crawler<br/>Python, FastAPI"]
    API --> Crawler
    API --> Data[("MongoDB<br/>Redis")]
    Bot --> Data
    Crawler --> Data
    API --> LLM["LLMs<br/>Claude, OpenAI"]
    Bot --> LLM
    Bot -. metrics and logs .-> Obs["Prometheus<br/>Grafana, Loki"]
```

**[ec2-pgadmin](https://github.com/MzSantoz/ec2-pgadmin)** (2022). Terraform module that runs pgAdmin in containers on private EC2 instances behind a load balancer, with RDS and shared EFS storage.

## Outside work

I mentor junior developers from low-income backgrounds, free of charge, to build a portfolio and land their first job. I also train Muay Thai and like cars a bit too much.

Portuguese (native), English (fluent), Spanish (basic).
