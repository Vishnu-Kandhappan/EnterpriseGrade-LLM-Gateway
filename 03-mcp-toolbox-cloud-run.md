# 03 — Google MCP Toolbox on Cloud Run

> Deploys the official Google MCP Toolbox for Databases container to Cloud Run, backed by Secret Manager (`tools-config`) and Private IP access to Cloud SQL.

## 1. Create Toolbox Service Account & Grant Permissions

```bash
gcloud iam service-accounts create $TOOLBOX_SA \
    --project=$PROJECT_ID \
    --display-name="MCP Toolbox Identity"

gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:${TOOLBOX_SA}@${PROJECT_ID}.iam.gserviceaccount.com" \
    --role="roles/cloudsql.client"

gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:${TOOLBOX_SA}@${PROJECT_ID}.iam.gserviceaccount.com" \
    --role="roles/secretmanager.secretAccessor"

# Optional: enables built-in Cloud SQL connector metrics without log warnings
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:${TOOLBOX_SA}@${PROJECT_ID}.iam.gserviceaccount.com" \
    --role="roles/monitoring.metricWriter"
```

## 2. Generate `tools.yaml` & Store in Secret Manager

```bash
# Unquoted TOOLSEOF expands $PROJECT_ID, $REGION, $CLOUDSQL_INSTANCE, $DB_NAME, $DB_USER, $DB_PASS
cat > tools.yaml << TOOLSEOF
sources:
  my-pg-db:
    kind: cloud-sql-postgres
    project: ${PROJECT_ID}
    region: ${REGION}
    instance: ${CLOUDSQL_INSTANCE}
    database: ${DB_NAME}
    user: ${DB_USER}
    password: ${DB_PASS}
    ipType: private

tools:
  search-customers:
    kind: postgres-sql
    source: my-pg-db
    description: Search for customers by name or email. Returns customer ID, name, email, and tier.
    statement: |
      SELECT id, name, email, tier, created_at
      FROM customers
      WHERE name ILIKE '%' || \$1 || '%' OR email ILIKE '%' || \$1 || '%'
    parameters:
      - name: search_term
        type: string
        description: Name or email to search for

  get-customer-orders:
    kind: postgres-sql
    source: my-pg-db
    description: Get all orders for a specific customer by their customer ID.
    statement: |
      SELECT o.id, o.product, o.amount, o.status, o.created_at
      FROM orders o
      WHERE o.customer_id = \$1
      ORDER BY o.created_at DESC
    parameters:
      - name: customer_id
        type: integer
        description: The customer ID to look up orders for

  get-revenue-summary:
    kind: postgres-sql
    source: my-pg-db
    description: Get total revenue summary grouped by customer tier.
    statement: |
      SELECT c.tier, COUNT(DISTINCT c.id) as customer_count,
             COUNT(o.id) as order_count,
             COALESCE(SUM(o.amount), 0) as total_revenue
      FROM customers c
      LEFT JOIN orders o ON c.id = o.customer_id AND o.status = 'completed'
      GROUP BY c.tier
      ORDER BY total_revenue DESC
    parameters: []
TOOLSEOF

# Verify no unexpanded ${...} remain
grep '${' tools.yaml || echo "OK - all variables expanded"

# Create secret (or add version if it already exists)
gcloud secrets create tools-config --project=$PROJECT_ID --data-file=tools.yaml 2>/dev/null || \
    gcloud secrets versions add tools-config --project=$PROJECT_ID --data-file=tools.yaml

rm tools.yaml
```

## 3. Deploy MCP Toolbox to Cloud Run

```bash
gcloud run deploy mcp-toolbox \
    --project=$PROJECT_ID \
    --region=$REGION \
    --image=$TOOLBOX_IMAGE \
    --platform=managed \
    --port=8080 \
    --memory=256Mi \
    --cpu=1 \
    --min-instances=0 \
    --max-instances=3 \
    --no-allow-unauthenticated \
    --service-account="${TOOLBOX_SA}@${PROJECT_ID}.iam.gserviceaccount.com" \
    --set-secrets="/app/tools.yaml=tools-config:latest" \
    --args="--config=/app/tools.yaml","--address=0.0.0.0","--port=8080" \
    --vpc-egress=private-ranges-only \
    --network=$VPC_NAME \
    --subnet=$CORE_SUBNET

export MCP_URL=$(gcloud run services describe mcp-toolbox \
    --project=$PROJECT_ID \
    --region=$REGION \
    --format="value(status.url)")
echo "MCP Toolbox URL: $MCP_URL"
```

## 4. Verify MCP Toolbox via JSON-RPC 2.0

```bash
# List tools
curl -s -X POST \
    -H "Authorization: Bearer $(gcloud auth print-identity-token)" \
    -H "Content-Type: application/json" \
    -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' \
    "${MCP_URL}/mcp" | jq .

# Call search-customers
curl -s -X POST \
    -H "Authorization: Bearer $(gcloud auth print-identity-token)" \
    -H "Content-Type: application/json" \
    -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search-customers","arguments":{"search_term":"acme"}}}' \
    "${MCP_URL}/mcp" | jq .
```
