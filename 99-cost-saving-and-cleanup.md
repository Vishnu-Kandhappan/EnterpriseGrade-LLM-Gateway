# 99 — Cost Saving (Stop / Resume) & Full Project Cleanup

> Use **Section 1 & 2** to pause billing overnight or over weekends without losing data. Use **Section 3** to permanently delete all POC resources when finished.

---

## 1. Stop Project (Pause Billing)

```bash
export PROJECT_ID="llm-gateway-515405"
export REGION="us-central1"
export CLOUDSQL_INSTANCE="poc-agent-db"

# 1. Stop Cloud SQL compute (keeps all tables, data & private IP intact)
gcloud sql instances patch $CLOUDSQL_INSTANCE \
    --activation-policy=NEVER \
    --project=$PROJECT_ID

# 2. (Optional — for multi-day/weekend pause) Delete ONLY the ALB forwarding rule
#    Saves ~$18/mo while preserving URL map, SSL cert, PSC NEG, backend & static IP
gcloud compute forwarding-rules delete apigee-frontend \
    --region=$REGION \
    --project=$PROJECT_ID \
    --quiet

# Note: Do NOT run `gcloud run services update` after stopping Cloud SQL.
#       mcp-toolbox is already at --min-instances=0 and scales to $0 automatically.
```

---

## 2. Resume Project (Start & Verify)

```bash
export PROJECT_ID="llm-gateway-515405"
export REGION="us-central1"
export VPC_NAME="llm-gateway-vpc"
export CLOUDSQL_INSTANCE="poc-agent-db"

# 1. Start Cloud SQL and verify RUNNABLE state
gcloud sql instances patch $CLOUDSQL_INSTANCE \
    --activation-policy=ALWAYS \
    --project=$PROJECT_ID

gcloud sql instances describe $CLOUDSQL_INSTANCE \
    --project=$PROJECT_ID \
    --format="value(state,settings.activationPolicy)"

# 2. (Only if you deleted apigee-frontend during Stop) Recreate the ALB forwarding rule
gcloud compute forwarding-rules create apigee-frontend \
    --project=$PROJECT_ID \
    --region=$REGION \
    --load-balancing-scheme=EXTERNAL_MANAGED \
    --network-tier=STANDARD \
    --network=$VPC_NAME \
    --address=apigee-gateway-ip \
    --target-https-proxy=apigee-https-proxy \
    --target-https-proxy-region=$REGION \
    --ports=443

# 3. Wake up Cloud Run (mcp-toolbox) and verify MCP tools
export MCP_URL=$(gcloud run services describe mcp-toolbox \
    --project=$PROJECT_ID \
    --region=$REGION \
    --format="value(status.url)")

curl -s -X POST \
    -H "Authorization: Bearer $(gcloud auth print-identity-token)" \
    -H "Content-Type: application/json" \
    -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' \
    "${MCP_URL}/mcp" | jq .

# 4. Restore Gateway endpoint variable
export GATEWAY_IP=$(gcloud compute addresses describe apigee-gateway-ip \
    --project=$PROJECT_ID \
    --region=$REGION \
    --format="value(address)")
export APIGEE_HOSTNAME="${GATEWAY_IP}.nip.io"
echo "Gateway ready at: https://${APIGEE_HOSTNAME}"
```

---

## 3. Full Project Cleanup (Permanently Delete POC Resources)

Run these commands in order when the POC is completely finished:

```bash
export PROJECT_ID="llm-gateway-515405"
export REGION="us-central1"
export VPC_NAME="llm-gateway-vpc"
export CORE_SUBNET="llm-gateway-vpc-core-subnet"
export CLOUDSQL_INSTANCE="poc-agent-db"

# 1. Delete Cloud Run service
gcloud run services delete mcp-toolbox \
    --region=$REGION \
    --project=$PROJECT_ID \
    --quiet

# 2. Delete Cloud SQL instance
gcloud sql instances delete $CLOUDSQL_INSTANCE \
    --project=$PROJECT_ID \
    --quiet

# 3. Delete Load Balancer components (reverse creation order)
gcloud compute forwarding-rules delete apigee-frontend \
    --region=$REGION \
    --project=$PROJECT_ID \
    --quiet

gcloud compute target-https-proxies delete apigee-https-proxy \
    --region=$REGION \
    --project=$PROJECT_ID \
    --quiet

gcloud compute url-maps delete apigee-url-map \
    --region=$REGION \
    --project=$PROJECT_ID \
    --quiet

gcloud compute backend-services delete apigee-backend \
    --region=$REGION \
    --project=$PROJECT_ID \
    --quiet

gcloud compute network-endpoint-groups delete apigee-psc-neg \
    --region=$REGION \
    --project=$PROJECT_ID \
    --quiet

gcloud compute addresses delete apigee-gateway-ip \
    --region=$REGION \
    --project=$PROJECT_ID \
    --quiet

gcloud compute ssl-certificates delete apigee-poc-cert \
    --region=$REGION \
    --project=$PROJECT_ID \
    --quiet

# 4. Delete Secret Manager secret
gcloud secrets delete tools-config \
    --project=$PROJECT_ID \
    --quiet

# 5. (Optional) Delete Service Accounts
gcloud iam service-accounts delete "toolbox-identity@${PROJECT_ID}.iam.gserviceaccount.com" \
    --project=$PROJECT_ID \
    --quiet

gcloud iam service-accounts delete "apigee-runtime-sa@${PROJECT_ID}.iam.gserviceaccount.com" \
    --project=$PROJECT_ID \
    --quiet

# 6. (Optional) Delete VPC & Subnets (only if not shared with Apigee or other services)
gcloud compute networks subnets delete ${VPC_NAME}-proxy-subnet --region=$REGION --project=$PROJECT_ID --quiet
gcloud compute networks subnets delete $CORE_SUBNET --region=$REGION --project=$PROJECT_ID --quiet
gcloud compute addresses delete redis-reserved-range --global --project=$PROJECT_ID --quiet
gcloud compute networks delete $VPC_NAME --project=$PROJECT_ID --quiet
```
