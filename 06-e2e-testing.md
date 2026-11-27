# 06 — End-to-End Integration Testing

> Validates OAuth2 token issuance, Vertex AI Gemini routing, MCP Toolbox database queries, and RPM quota enforcement through the Apigee Gateway.

## 1. Fetch OAuth2 Access Token

```bash
export TOKEN=$(curl -s -k -X POST \
    "https://${APIGEE_HOSTNAME}/oauth/token" \
    -H "Content-Type: application/x-www-form-urlencoded" \
    -u "${CLIENT_ID}:${CLIENT_SECRET}" \
    -d "grant_type=client_credentials" \
    | jq -r '.access_token')

echo "Access Token: $TOKEN"
```

## 2. Test Vertex AI Gemini Chat

```bash
curl -sk -X POST \
    "https://${APIGEE_HOSTNAME}/v1/projects/${PROJECT_ID}/locations/${REGION}/publishers/google/models/gemini-2.0-flash:generateContent" \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{
        "contents": [{"parts": [{"text": "What is an API Gateway? Answer in one sentence."}]}]
    }' | jq .
```

## 3. Test MCP Toolbox (JSON-RPC 2.0 via Apigee)

```bash
# List available tools
curl -sk -X POST "https://${APIGEE_HOSTNAME}/mcp" \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' | jq .

# Execute search-customers
curl -sk -X POST "https://${APIGEE_HOSTNAME}/mcp" \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search-customers","arguments":{"search_term":"acme"}}}' | jq .

# Execute get-revenue-summary
curl -sk -X POST "https://${APIGEE_HOSTNAME}/mcp" \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get-revenue-summary","arguments":{}}}' | jq .
```

## 4. Test RPM Rate Limiting (60 RPM Limit)

```bash
for i in $(seq 1 65); do
    CODE=$(curl -sk -o /dev/null -w "%{http_code}" \
        -X POST "https://${APIGEE_HOSTNAME}/mcp" \
        -H "Authorization: Bearer $TOKEN" \
        -H "Content-Type: application/json" \
        -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}')
    echo "Request $i: HTTP $CODE"
done
```

## 5. Check Cloud Logging Telemetry

```bash
gcloud logging read \
    "logName=\"projects/${PROJECT_ID}/logs/agent-gateway-telemetry\"" \
    --project=$PROJECT_ID \
    --limit=5 \
    --format=json | jq '.[].jsonPayload'
```
