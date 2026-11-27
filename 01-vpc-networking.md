# 01 — VPC Networking & Subnets

> Creates the single Core VPC (`llm-gateway-vpc`), Regional Load Balancer proxy-only subnet, core workload subnet (Private Google Access), and Service Networking peering for Cloud SQL.

## 1. Create Custom VPC

```bash
gcloud compute networks create $VPC_NAME \
    --project=$PROJECT_ID \
    --subnet-mode=custom
```

## 2. Create Proxy-Only Subnet (Required for Regional External ALB)

```bash
gcloud compute networks subnets create ${VPC_NAME}-proxy-subnet \
    --project=$PROJECT_ID \
    --network=$VPC_NAME \
    --region=$REGION \
    --range=10.10.0.0/24 \
    --purpose=REGIONAL_MANAGED_PROXY \
    --role=ACTIVE
```

## 3. Create Core Workload Subnet (Apigee PSC NEG + Cloud Run + Vertex Access)

```bash
gcloud compute networks subnets create $CORE_SUBNET \
    --project=$PROJECT_ID \
    --network=$VPC_NAME \
    --region=$REGION \
    --range=10.10.1.0/24 \
    --enable-private-ip-google-access
```

## 4. Allocate & Peer Service Networking Range (Cloud SQL / Redis)

```bash
gcloud compute addresses create redis-reserved-range \
    --project=$PROJECT_ID \
    --global \
    --purpose=VPC_PEERING \
    --prefix-length=24 \
    --network=$VPC_NAME

gcloud services vpc-peerings connect \
    --service=servicenetworking.googleapis.com \
    --ranges=redis-reserved-range \
    --network=$VPC_NAME \
    --project=$PROJECT_ID
```

## 5. Verify Network Setup

```bash
gcloud compute networks subnets list \
    --project=$PROJECT_ID \
    --network=$VPC_NAME \
    --format="table(name,region,ipCidrRange,purpose,privateIpGoogleAccess)"
```
