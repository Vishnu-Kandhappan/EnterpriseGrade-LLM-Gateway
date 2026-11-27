# 00 — Environment Variables & Enable GCP APIs

> Run this in Cloud Shell before any other step. Keep these environment variables exported in your active shell session.

## 1. Set Environment Variables

```bash
# ===== PROJECT CONFIG =====
export PROJECT_ID="llm-gateway-515405"
export REGION="us-central1"

# ===== APIGEE (already provisioned) =====
export APIGEE_ORG="$PROJECT_ID"
export APIGEE_ENV="eval"
export APIGEE_ENV_GROUP="eval-group"
export APIGEE_INSTANCE="eval-instance"
export APIGEE_RUNTIME_SA="apigee-runtime-sa"

# ===== NETWORKING =====
export VPC_NAME="llm-gateway-vpc"
export CORE_SUBNET="llm-gateway-vpc-core-subnet"

# ===== MCP TOOLBOX & CLOUD SQL =====
export TOOLBOX_SA="toolbox-identity"
export TOOLBOX_IMAGE="us-central1-docker.pkg.dev/database-toolbox/toolbox/toolbox:latest"
export CLOUDSQL_INSTANCE="poc-agent-db"
export DB_NAME="agent_tools"
export DB_USER="toolbox_user"
export DB_PASS="ChangeMe-Str0ng!"  # Replace with your chosen password
```

## 2. Enable Required Google Cloud APIs

```bash
gcloud config set project $PROJECT_ID

gcloud services enable \
    sqladmin.googleapis.com \
    aiplatform.googleapis.com \
    run.googleapis.com \
    secretmanager.googleapis.com \
    iamcredentials.googleapis.com \
    compute.googleapis.com \
    certificatemanager.googleapis.com \
    servicenetworking.googleapis.com
```

## 3. Verify Enabled APIs

```bash
gcloud services list --enabled \
    --filter="NAME:(apigee OR sqladmin OR aiplatform OR run OR secretmanager OR compute)" \
    --format="table(NAME)"
```
