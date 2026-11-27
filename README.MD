# Governance control Architecture Blueprint: Multi-Tenant AI Agent & MCP Gateway on Google Cloud Apigee

## 1. Executive Summary & Enhancement Changelog

This blueprint specifies a hardened, enterprise-grade, multi-tenant API gateway on **Google Cloud Apigee**. It is designed to govern external AGI/AI agent connections, front Google Cloud **Vertex AI** model endpoints, and securely expose enterprise MCP tool servers. The implementation applies tenant isolation, centralized policy enforcement, streaming-safe observability, stateful MCP sessions, token-aware quotas, and multi-region resilience.

### GCP Apigee AI Gateway Architecture

![GCP Apigee AI Gateway Architecture](GCP%20Apigee%20AI%20Gateway%20Architecture.png)

### Architectural Enhancements (v2.0)

Based on production review, this enhanced revision integrates:

* **P0: Per-Tenant Service Account Impersonation (Google Cloud STS)**: Replaced the shared gateway service account with dynamic per-tenant IAM impersonation (`iamcredentials.googleapis.com`), enforcing least-privilege access to tenant resources.
* **P0: SSE-Compatible Token Metering**: Eliminated Apigee response-payload parsing under SSE streaming. Replaced with native **Vertex AI BigQuery Request/Response Logging** and a streaming interceptor for observable usage.
* **P1: Stateful MCP (Streamable HTTP + Memorystore Redis)**: Added **Google Cloud Memorystore (Redis)** and Cloud Run session affinity to preserve multi-step tool calls and agent reasoning state with bounded TTLs.
* **P1: Google Cloud Model Armor Guardrails**: Injected **Model Armor** prompt sanitization and PII exfiltration defense directly between Apigee and model backends.
* **P1: Dual RPM + TPM (Token-Per-Minute) Quotas**: Added predictive prompt token estimation and Apigee `<Quota>` with `<MessageWeight>` to stop noisy-neighbor Vertex AI TPM exhaustion.
* **P2: Multi-Region High Availability & Automatic 429 Failover**: Configured Apigee `LoadBalancer` target pools across multi-region Vertex AI endpoints (`us-central1`, `us-east4`, `europe-west4`) for automatic retry and 429 failover.

## 2. Implementation Guide

The implementation is organized into focused guides in the repository root.

| Component | Implementation guide |
|---|---|
| Environment variables and required Google Cloud APIs | [00-env-and-apis.md](00-env-and-apis.md) |
| VPC, subnets, firewall rules, private networking, and Cloud NAT | [01-vpc-networking.md](01-vpc-networking.md) |
| Cloud SQL for PostgreSQL database, schema, users, and secrets | [02-cloud-sql-postgres.md](02-cloud-sql-postgres.md) |
| MCP Toolbox, Cloud Run, Redis, and stateful MCP deployment | [03-mcp-toolbox-cloud-run.md](03-mcp-toolbox-cloud-run.md) |
| Regional Application Load Balancer and Private Service Connect | [04-regional-alb-psc.md](04-regional-alb-psc.md) |
| Apigee proxies, policies, deployments, routing, quotas, and IAM | [05-apigee-proxies-deploy.md](05-apigee-proxies-deploy.md) |
| End-to-end validation, testing, security checks, and troubleshooting | [06-e2e-testing.md](06-e2e-testing.md) |
| Cost controls, resource cleanup, and teardown | [99-cost-saving-and-cleanup.md](99-cost-saving-and-cleanup.md) |
