# Architecture Blueprint: Multi-Tenant AI Agent & MCP Gateway on Google Cloud Apigee (Enhanced v2.0)

## 1. Executive Summary & Enhancement Changelog

This blueprint specifies a hardened, enterprise-grade, multi-tenant API gateway on **Google Cloud Apigee**. It is designed to govern external AGI/AI agent connections, front Google Cloud **Vertex AI** foundation models, and provide a unified, customer-isolated, stateful endpoint for the **Model Context Protocol (MCP)**.

### Architectural Enhancements (v2.0)
Based on production review, this enhanced revision integrates:
* **P0: Per-Tenant Service Account Impersonation (Google Cloud STS)**: Replaced the shared gateway service account with dynamic per-tenant IAM impersonation (`iamcredentials.googleapis.com`), enforcing tenant isolation at the native Google Cloud IAM layer.
* **P0: SSE-Compatible Token Metering**: Eliminated Apigee response-payload parsing under SSE streaming. Replaced with native **Vertex AI BigQuery Request/Response Logging** and a streaming interceptor pattern.
* **P1: Stateful MCP (Streamable HTTP + Memorystore Redis)**: Added **Google Cloud Memorystore (Redis)** and Cloud Run session affinity to preserve multi-step tool calls and agent reasoning state without dropped contexts.
* **P1: Google Cloud Model Armor Guardrails**: Injected **Model Armor** prompt sanitization and PII exfiltration defense directly between Apigee and model backends.
* **P1: Dual RPM + TPM (Token-Per-Minute) Quotas**: Added predictive prompt token estimation and Apigee `<Quota>` with `<MessageWeight>` to stop noisy-neighbor Vertex AI TPM exhaustion.
* **P2: Multi-Region High Availability & Automatic 429 Failover**: Configured Apigee `LoadBalancer` target pools across multi-region Vertex AI endpoints (`us-central1`, `us-east4`, `europe-west4`) for automatic failover during regional 429/5xx quota drops.
