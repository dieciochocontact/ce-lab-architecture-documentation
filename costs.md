# Cost Analysis

## Current Monthly Costs

| Component | Type | Configuration | Monthly Cost |
|-----------|------|--------------|--------------|
| EC2 | t3.micro | On-Demand, 730 hrs/month, Linux | $8.47 |
| EBS | gp3 | 8 GB storage | $0.64 |
| Data Transfer | Outbound | First 1 GB free | ~$0.00 |
| Security Group | N/A | N/A | Free |
| **Total** | | | **~$9.11/month** |

## Cost Breakdown

### EC2 t3.micro
Running 24/7 on On-Demand pricing in us-east-1. This is the main compute cost.

### EBS Storage
8 GB gp3 volume attached to the instance. Charged even when instance is stopped.

### Data Transfer
Minimal traffic from the lab web server. First 1 GB outbound per month is free.

## Optimization Opportunities

### 1. Stop instance when not in use
Stopping the EC2 instance eliminates compute charges. Only EBS storage cost remains at $0.64/month.

### 2. Use Reserved Instances
For production workloads running 24/7 a 1-year reserved instance saves up to 40% compared to On-Demand.

### 3. Use Spot Instances
For non-critical or fault-tolerant workloads Spot Instances can save up to 90% compared to On-Demand.

### 4. Right-size the instance
Monitor CPU and memory usage. If utilization is consistently low consider downgrading to t3.nano.

### 5. Add S3 and CloudFront
Serve static assets from S3 and CloudFront to reduce EC2 bandwidth costs and improve performance.