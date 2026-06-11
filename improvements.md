# Improvement Proposals

## Improvement 1 — Add HTTPS with SSL/TLS

**Current state:** The web server only serves traffic over HTTP on port 80. All data is transmitted unencrypted.

**Problem:** Any traffic between the user and the server can be intercepted. Modern browsers warn users about non-HTTPS sites.

**Solution:**
- Add port 443 to the security group
- Install certbot and configure a self-signed certificate or use AWS Certificate Manager
- Redirect all HTTP traffic to HTTPS

**Impact:** Improved security and user trust. Required for any production application.

---

## Improvement 2 — Add High Availability with ALB and Auto Scaling

**Current state:** Single EC2 instance in a single availability zone. If the instance fails the application goes down.

**Problem:** No redundancy. Any instance failure or AZ outage causes 100% downtime.

**Solution:**
- Deploy a second EC2 instance in us-east-1b
- Place an Application Load Balancer in front of both instances
- Configure Auto Scaling to add instances during traffic spikes

**Impact:** High availability and fault tolerance. Application stays online even if one instance fails.

---

## Improvement 3 — Implement Monitoring and Alerting

**Current state:** No monitoring configured. There is no visibility into instance health, CPU usage or failed SSH attempts.

**Problem:** Issues go undetected until users report them. No audit trail of who accessed the server.

**Solution:**
- Enable CloudWatch metrics for CPU, memory and disk usage
- Create CloudWatch alarms for high CPU and instance status checks
- Enable VPC Flow Logs to monitor network traffic
- Set up SNS notifications to receive alerts by email

**Impact:** Proactive detection of issues before they affect users. Full audit trail for security and compliance.