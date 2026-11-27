# 05 — Apigee Proxies, Service Account & OAuth2 Setup

> Installs `apigeecli`, grants runtime IAM permissions, deploys `ai-agent-gateway` and `oauth-token-service`, and creates the API Product, Developer, and App credentials.

## 1. Install `apigeecli` (Cloud Shell)

```bash
curl -s https://raw.githubusercontent.com/apigee/apigeecli/main/downloadLatest.sh | sh -s
export PATH="$PATH:$HOME/.apigeecli/bin"
apigeecli --version
```

## 2. Create & Grant Apigee Runtime Service Account

```bash
gcloud iam service-accounts create $APIGEE_RUNTIME_SA \
    --project=$PROJECT_ID \
    --display-name="Apigee Runtime SA" 2>/dev/null || true

gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:${APIGEE_RUNTIME_SA}@${PROJECT_ID}.iam.gserviceaccount.com" \
    --role="roles/aiplatform.user"

gcloud run services add-iam-policy-binding mcp-toolbox \
    --project=$PROJECT_ID \
    --region=$REGION \
    --member="serviceAccount:${APIGEE_RUNTIME_SA}@${PROJECT_ID}.iam.gserviceaccount.com" \
    --role="roles/run.invoker"

gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:${APIGEE_RUNTIME_SA}@${PROJECT_ID}.iam.gserviceaccount.com" \
    --role="roles/logging.logWriter"
```

## 3. Package & Deploy `ai-agent-gateway` Proxy

```bash
cd ~/llm-gateway

# Inject actual Cloud Run MCP URL
sed -i "s|https://mcp-toolbox-HASH-uc.a.run.app|${MCP_URL}|g" \
    apiproxy/targets/Target-MCP-Toolbox.xml

rm -f ai-agent-gateway.zip
zip -r ai-agent-gateway.zip apiproxy/

apigeecli apis create bundle \
    --name ai-agent-gateway \
    --proxy-zip ai-agent-gateway.zip \
    --org $APIGEE_ORG \
    --token $(gcloud auth print-access-token)

apigeecli apis deploy \
    --name ai-agent-gateway \
    --rev 1 \
    --env $APIGEE_ENV \
    --org $APIGEE_ORG \
    --sa "${APIGEE_RUNTIME_SA}@${PROJECT_ID}.iam.gserviceaccount.com" \
    --ovr \
    --token $(gcloud auth print-access-token)
```

## 4. Package & Deploy `oauth-token-service` Proxy

```bash
cd ~/llm-gateway/oauth-proxy
rm -f ../oauth-token-service.zip
zip -r ../oauth-token-service.zip apiproxy/
cd ~/llm-gateway

apigeecli apis create bundle \
    --name oauth-token-service \
    --proxy-zip oauth-token-service.zip \
    --org $APIGEE_ORG \
    --token $(gcloud auth print-access-token)

apigeecli apis deploy \
    --name oauth-token-service \
    --rev 1 \
    --env $APIGEE_ENV \
    --org $APIGEE_ORG \
    --ovr \
    --token $(gcloud auth print-access-token)
```

## 5. Create API Product, Developer & Developer App

```bash
apigeecli products create \
    --name "agent-gateway-poc" \
    --display-name "Agent Gateway POC" \
    --proxies "ai-agent-gateway" \
    --proxies "oauth-token-service" \
    --envs $APIGEE_ENV \
    --approval auto \
    --attrs "rpm_limit=60" \
    --org $APIGEE_ORG \
    --token $(gcloud auth print-access-token)

apigeecli developers create \
    --email "poc-admin@llm-gateway.dev" \
    --first "POC" \
    --last "Admin" \
    --user "poc-admin" \
    --org $APIGEE_ORG \
    --token $(gcloud auth print-access-token)

apigeecli apps create \
    --name "poc-agent-app" \
    --email "poc-admin@llm-gateway.dev" \
    --prods "agent-gateway-poc" \
    --org $APIGEE_ORG \
    --token $(gcloud auth print-access-token)
```

## 6. Retrieve OAuth2 Credentials

```bash
export CLIENT_ID=$(apigeecli apps get \
    --name poc-agent-app \
    --org $APIGEE_ORG \
    --token $(gcloud auth print-access-token) | jq -r '.credentials[0].consumerKey')

export CLIENT_SECRET=$(apigeecli apps get \
    --name poc-agent-app \
    --org $APIGEE_ORG \
    --token $(gcloud auth print-access-token) | jq -r '.credentials[0].consumerSecret')

echo "CLIENT_ID: $CLIENT_ID"
echo "CLIENT_SECRET: $CLIENT_SECRET"
```
