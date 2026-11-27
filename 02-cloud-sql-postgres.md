# 02 — Cloud SQL PostgreSQL (Low-Cost POC Database)

> Provisions a `db-f1-micro` PostgreSQL 15 instance on Private IP inside `llm-gateway-vpc`, seeds sample tables, and locks down public access.

## 1. Create Cloud SQL Instance, Database & User

```bash
gcloud sql instances create $CLOUDSQL_INSTANCE \
    --project=$PROJECT_ID \
    --region=$REGION \
    --database-version=POSTGRES_15 \
    --tier=db-f1-micro \
    --storage-size=10GB \
    --storage-type=SSD \
    --network=$VPC_NAME \
    --no-assign-ip \
    --availability-type=ZONAL

gcloud sql databases create $DB_NAME \
    --instance=$CLOUDSQL_INSTANCE \
    --project=$PROJECT_ID

gcloud sql users create $DB_USER \
    --instance=$CLOUDSQL_INSTANCE \
    --password="$DB_PASS" \
    --project=$PROJECT_ID
```

## 2. Temporarily Enable Public IP for Seeding from Cloud Shell

```bash
gcloud sql instances patch $CLOUDSQL_INSTANCE \
    --project=$PROJECT_ID \
    --assign-ip

gcloud sql instances patch $CLOUDSQL_INSTANCE \
    --project=$PROJECT_ID \
    --authorized-networks=$(curl -s ifconfig.me)/32

gcloud sql connect $CLOUDSQL_INSTANCE --user=$DB_USER --database=$DB_NAME
```

## 3. Seed Sample Tables & Data (Run Inside `psql`)

```sql
CREATE TABLE customers (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    tier VARCHAR(20) DEFAULT 'free',
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    customer_id INT REFERENCES customers(id),
    product VARCHAR(100),
    amount DECIMAL(10,2),
    status VARCHAR(20) DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT NOW()
);

INSERT INTO customers (name, email, tier) VALUES
    ('Acme Corp', 'admin@acme.com', 'enterprise'),
    ('Globex Inc', 'ops@globex.com', 'pro'),
    ('Initech LLC', 'it@initech.com', 'free');

INSERT INTO orders (customer_id, product, amount, status) VALUES
    (1, 'AI Agent License', 2500.00, 'completed'),
    (1, 'MCP Toolkit', 500.00, 'pending'),
    (2, 'API Gateway Pro', 1200.00, 'completed'),
    (3, 'Starter Plan', 0.00, 'completed');
```

Exit `psql` with `\q`.

## 4. Remove Public IP (Lock Down to Private IP Only)

```bash
gcloud sql instances patch $CLOUDSQL_INSTANCE \
    --project=$PROJECT_ID \
    --no-assign-ip \
    --clear-authorized-networks
```

## 5. Verify Instance Status

```bash
gcloud sql instances describe $CLOUDSQL_INSTANCE \
    --project=$PROJECT_ID \
    --format="value(state,ipAddresses[0].ipAddress,ipAddresses[0].type)"
```
