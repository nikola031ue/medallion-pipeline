# AWS Medallion Pipeline

A data pipeline implemented on AWS using the Medallion architecture (Bronze → Silver → Gold).
It collects data from Hacker News and X (Twitter) and visualizes it through Apache Superset.

## Architecture

```
┌────────────────────────────────────────────────────────────────────────────┐
│                              AWS VPC (10.0.0.0/16)                         │
│                                                                            │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                  │
│  │    BRONZE    │    │    SILVER    │    │     GOLD     │                  │
│  │              │    │              │    │              │                  │
│  │ HN Fetcher   │──▶ │ HN Normalizer│──▶│  Metrics     │                  │
│  │ (Lambda)     │    │ (Lambda)     │    │  Calculator  │                  │
│  │              │    │              │    │  (Lambda)    │                  │
│  │ EventBridge  │    │ Twitter      │    │              │                  │
│  │ (00:00 UTC)  │    │ Normalizer   │    │  S3→Postgres │                  │
│  └──────────────┘    │ (Lambda)     │    │  (Lambda)    │                  │
│                      │              │    │              │                  │
│  ┌───────────┐       │ DataQuality  │    │  EventBridge │                  │
│  │ S3 Bucket │       │ (Lambda)     │    │  (03:00 UTC) │                  │
│  │           │       │              │    └──────────────┘                  │
│  │ bronze/   │       │ EventBridge  │                                      │
│  │ silver/   │       │ (02:00 UTC)  │    ┌──────────────┐                  │
│  │ gold/     │       └──────────────┘    │    EC2       │                  │
│  └───────────┘                           │  t3.micro    │                  │
│                                          │  PostgreSQL  │                  │
│  ┌─────────────────────────────────┐     │  Superset    │                  │
│  │         NOTIFICATIONS           │     │  :8088       │                  │
│  │  CloudWatch → SNS → Lambda      │     └──────────────┘                  │
│  │  → Discord Webhook              │                                       │
│  └─────────────────────────────────┘                                       │
└────────────────────────────────────────────────────────────────────────────┘

Daily schedule:
  00:00 UTC - Bronze: Hacker News fetch
  02:00 UTC - Silver: Normalization (HN + Twitter in parallel) + Data Quality
  03:00 UTC - Gold: Metrics + Sync to PostgreSQL
```

## Technologies

| Layer | Service | Description |
|-------|---------|-------------|
| IaC | AWS CDK (Python) | Infrastructure as code |
| Storage | Amazon S3 | Data lake (bronze/silver/gold) |
| Compute | AWS Lambda (Docker) | ETL functions |
| Orchestration | AWS Step Functions | Pipeline orchestration |
| Scheduling | Amazon EventBridge | Daily triggers |
| Visualization | Apache Superset | Dashboards |
| Database | PostgreSQL 15 | Gold layer storage |
| Notifications | SNS + Lambda + Discord | Alerting system |
| Networking | VPC + NAT Gateway | Isolation and internet access |

## Prerequisites

- AWS CLI configured (`aws configure`)
- AWS CDK installed (`npm install -g aws-cdk`)
- Docker Desktop running
- Python 3.11+ with virtualenv

## Deployment

```bash
# 1. Clone the repository
git clone <repo-url>
cd "AWS medallion pipeline"

# 2. Activate the virtualenv
cd cdk
python -m venv .venv
.venv\Scripts\activate   # Windows
source .venv/bin/activate # Linux/Mac

# 3. Install dependencies
pip install -r requirements.txt

# 4. Bootstrap CDK (first time only)
cdk bootstrap --context account=<AWS_ACCOUNT_ID> --context region=eu-central-1

# 5. Deploy all stacks
cdk deploy --all \
  --context account=<AWS_ACCOUNT_ID> \
  --context region=eu-central-1 \
  --context "discord_webhook_url=<DISCORD_WEBHOOK_URL>"
```

### Stack order

```
NetworkStack → DataLakeStack → BronzeStack → SilverStack → VizStack → GoldStack → NotifStack
```

## Running the pipeline

### Manual run

```bash
# Bronze (Hacker News fetch)
aws lambda invoke \
  --function-name <bronze-lambda-name> \
  --invocation-type Event \
  --region eu-central-1 out.json

# Silver normalization
aws stepfunctions start-execution \
  --state-machine-arn arn:aws:states:eu-central-1:<ACCOUNT>:stateMachine:silver-normalization \
  --region eu-central-1

# Gold pipeline (metrics + sync to PostgreSQL)
aws stepfunctions start-execution \
  --state-machine-arn arn:aws:states:eu-central-1:<ACCOUNT>:stateMachine:gold-pipeline \
  --region eu-central-1
```

### Checking status

```bash
# Step Functions execution status
aws stepfunctions list-executions \
  --state-machine-arn arn:aws:states:eu-central-1:<ACCOUNT>:stateMachine:gold-pipeline \
  --query "executions[0].{status:status,start:startDate}" \
  --region eu-central-1

# S3 structure
aws s3 ls s3://<BUCKET_NAME>/ --recursive --region eu-central-1
```

## Superset Dashboard

1. Open `http://<EC2_PUBLIC_IP>:8088`
2. Log in: `admin` / `admin`
3. Dashboards → **Medallion Pipeline**

### Available metrics

| Dashboard | Table | Description |
|-----------|-------|-------------|
| Posts by type | `fact_posts_by_type` | Daily number of HN posts by type |
| Users by platform | `daily_users_metric` | Total and new users (HN + X) |
| Top HN karma | `top_hn_users_max_karma` | Top 10 HN users by karma |
| Top X followers | `top_x_users_by_followers` | Top 10 X users by followers |
| Top stories | `top_hn_stories_by_score` | Top 10 HN stories by score |
| Top jobs | `top_hn_jobs_by_score` | Top 10 HN job posts by score |
| Data Quality | `data_quality_kpi` | Data quality per table |

## EC2 access (without SSH)

```bash
aws ssm start-session --target <INSTANCE_ID> --region eu-central-1
```

## CDK Stacks

| Stack | Description |
|-------|-------------|
| `NetworkStack` | VPC, Security Groups, NAT Gateway |
| `DataLakeStack` | S3 bucket with RETAIN policy |
| `BronzeStack` | HN fetch Lambda, EventBridge 00:00 |
| `SilverStack` | Normalizer Lambdas, Step Functions, EventBridge 02:00 |
| `GoldStack` | Metrics Lambda + S3→PostgreSQL sync, Step Functions, EventBridge 03:00 |
| `VizStack` | EC2 with PostgreSQL + Superset |
| `NotifStack` | CloudWatch alarms, SNS, Discord Lambda |
