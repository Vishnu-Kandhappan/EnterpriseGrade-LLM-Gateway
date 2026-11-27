# 04 — Regional External Application Load Balancer & PSC NEG

> Exposes the Apigee `eval` runtime via a low-cost Regional External ALB (`STANDARD` network tier) connected over Private Service Connect (PSC).

## 1. Retrieve Apigee Instance Service Attachment

```bash
export APIGEE_SERVICE_ATTACHMENT=$(curl -s \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    "https://apigee.googleapis.com/v1/organizations/${APIGEE_ORG}/instances/${APIGEE_INSTANCE}" \
    | jq -r '.serviceAttachment')
echo "Service Attachment: $APIGEE_SERVICE_ATTACHMENT"
```

## 2. Create PSC Network Endpoint Group & Backend Service

```bash
gcloud compute network-endpoint-groups create apigee-psc-neg \
    --project=$PROJECT_ID \
    --region=$REGION \
    --network=$VPC_NAME \
    --subnet=$CORE_SUBNET \
    --network-endpoint-type=private-service-connect \
    --psc-target-service=$APIGEE_SERVICE_ATTACHMENT

gcloud compute backend-services create apigee-backend \
    --project=$PROJECT_ID \
    --load-balancing-scheme=EXTERNAL_MANAGED \
    --protocol=HTTPS \
    --region=$REGION

gcloud compute backend-services add-backend apigee-backend \
    --project=$PROJECT_ID \
    --region=$REGION \
    --network-endpoint-group=apigee-psc-neg \
    --network-endpoint-group-region=$REGION
```

## 3. Reserve Static IP & Create SSL Certificate

```bash
gcloud compute addresses create apigee-gateway-ip \
    --project=$PROJECT_ID \
    --region=$REGION \
    --network-tier=STANDARD

export GATEWAY_IP=$(gcloud compute addresses describe apigee-gateway-ip \
    --project=$PROJECT_ID \
    --region=$REGION \
    --format="value(address)")
echo "Gateway External IP: $GATEWAY_IP"

# Self-signed cert for POC (replace with Google-managed cert for production)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /tmp/apigee-key.pem \
    -out /tmp/apigee-cert.pem \
    -subj "/CN=api.llm-gateway.dev"

gcloud compute ssl-certificates create apigee-poc-cert \
    --project=$PROJECT_ID \
    --region=$REGION \
    --certificate=/tmp/apigee-cert.pem \
    --private-key=/tmp/apigee-key.pem
```

## 4. Create URL Map, Target HTTPS Proxy & Forwarding Rule

```bash
gcloud compute url-maps create apigee-url-map \
    --project=$PROJECT_ID \
    --region=$REGION \
    --default-service=apigee-backend

gcloud compute target-https-proxies create apigee-https-proxy \
    --project=$PROJECT_ID \
    --region=$REGION \
    --url-map=apigee-url-map \
    --ssl-certificates=apigee-poc-cert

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
```

## 5. Update Apigee Environment Group Hostname

```bash
curl -s -X PATCH \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    -H "Content-Type: application/json" \
    "https://apigee.googleapis.com/v1/organizations/${APIGEE_ORG}/envgroups/${APIGEE_ENV_GROUP}" \
    -d "{\"hostnames\": [\"${GATEWAY_IP}.nip.io\", \"api.llm-gateway.dev\"]}"

export APIGEE_HOSTNAME="${GATEWAY_IP}.nip.io"
echo "Gateway Endpoint: https://${APIGEE_HOSTNAME}"
```
