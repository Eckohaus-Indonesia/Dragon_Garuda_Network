# Deployment & Operations Guide – Dragon & Garuda Network

This document provides deployment strategies and operational procedures for the Dragon & Garuda Network across different stages.

---

## 1. Deployment Architecture Overview

### Multi-Region Deployment Strategy

```
                    ┌─────────────────┐
                    │  GitHub Origin  │
                    │  (Prototype)    │
                    └────────┬────────┘
                             │
                    ┌────────┴────────┐
                    │                 │
         ┌──────────▼─────────┐  ┌───▼──────────────┐
         │   Aliyun CDN       │  │  Telkom/CDN      │
         │   (China)          │  │  (Indonesia)     │
         └──────────┬─────────┘  └───┬──────────────┘
                    │                 │
         ┌──────────▼─────────┐  ┌───▼──────────────┐
         │  Chinese Users     │  │  Indonesian Users│
         │  (Indonesian Parks)│  │  (Wanda Parks)   │
         └────────────────────┘  └──────────────────┘
```

---

## 2. Deployment Stages

### Stage 1: Prototype (Current)
**Infrastructure:**
- **Origin**: GitHub Pages (free, static hosting)
- **CDN**: 
  - China: Aliyun CDN (development tier)
  - Indonesia: CDNetworks or Cloudflare
- **APIs**: Mock JSON responses (static files)
- **Payments**: Sandbox environments (no real transactions)

**Deployment Process:**
1. Push to GitHub repository
2. GitHub Pages auto-deploys static content
3. CDN pulls from GitHub Pages origin
4. Manual cache invalidation if needed

**Cost:** ~$40-70/month  
**Timeline:** 1-2 weeks setup

---

### Stage 2: Pilot
**Infrastructure:**
- **Origin**: GitHub Pages + 1 VM (Jakarta/Singapore)
- **CDN**: Same as Prototype
- **APIs**: 
  - Mock APIs (GitHub Pages)
  - OTA API integration (VM-hosted proxy)
- **Database**: PostgreSQL or MySQL (VM or managed service)
- **Payments**: Sandbox with test credentials

**Deployment Process:**
1. GitHub Actions workflow builds and tests
2. Deploy static content to GitHub Pages
3. Deploy API proxy to VM via SSH/SFTP
4. Update CDN cache invalidation rules
5. Run smoke tests

**Cost:** ~$100-150/month  
**Timeline:** 4-6 weeks setup

**New Components:**
- VM: DigitalOcean/Linode Droplet ($20-40/month)
- Database: Managed PostgreSQL ($15-30/month)
- CDN: Increased bandwidth ($30-50/month)

---

### Stage 3: Scale-up
**Infrastructure:**
- **Origin**: 
  - China: Aliyun OSS (Object Storage Service)
  - Indonesia: Jakarta data center or AWS Singapore
- **CDN**: 
  - China: Aliyun + Tencent CDN
  - Indonesia: Telkom + CDNetworks + Cloudflare (failover)
- **APIs**: Containerized services (Docker/Kubernetes)
- **Database**: Managed databases in each region
- **Cache**: Redis for session/API caching
- **Payments**: Live payment integrations

**Deployment Process:**
1. CI/CD pipeline (GitHub Actions or Jenkins)
2. Build Docker containers
3. Push to container registry
4. Deploy to Kubernetes clusters (China + Indonesia)
5. Database migrations (automated)
6. CDN cache warming
7. Gradual traffic shift (canary deployment)
8. Automated testing and monitoring

**Cost:** ~$300-500+/month  
**Timeline:** 3-6 months setup

**New Components:**
- Container registry: $10-20/month
- Kubernetes clusters: $150-300/month
- Managed Redis: $30-50/month
- Load balancers: $40-80/month
- Monitoring/logging: $30-50/month

---

### Stage 4: Mature Operations
**Infrastructure:**
- **Multi-region, multi-CDN** with automatic failover
- **Auto-scaling** Kubernetes clusters
- **Global load balancing** with health checks
- **Redundant databases** with replication
- **Advanced monitoring** and observability
- **Partner dashboards** and analytics

**Deployment Process:**
1. Full CI/CD pipeline with automated testing
2. Blue-green or canary deployments
3. Automated rollback on failure
4. Database migrations with zero downtime
5. CDN multi-layer caching
6. Real-time monitoring and alerting

**Cost:** $500-1,000+/month  
**Timeline:** 6-12 months setup

---

## 3. CI/CD Pipeline

### GitHub Actions Workflow (Recommended)

```yaml
name: Deploy to Production

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linter
        run: npm run lint
      
      - name: Run tests
        run: npm test
      
      - name: Check coverage
        run: npm run coverage
  
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Docker image
        run: docker build -t dragon-garuda-api:${{ github.sha }} .
      
      - name: Push to registry
        run: |
          echo ${{ secrets.REGISTRY_PASSWORD }} | docker login -u ${{ secrets.REGISTRY_USER }} --password-stdin
          docker push dragon-garuda-api:${{ github.sha }}
  
  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - name: Deploy to staging
        run: |
          kubectl set image deployment/api api=dragon-garuda-api:${{ github.sha }} -n staging
          kubectl rollout status deployment/api -n staging
      
      - name: Run smoke tests
        run: npm run test:smoke -- --env=staging
  
  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to production (canary)
        run: |
          # Deploy to 10% of traffic
          kubectl set image deployment/api-canary api=dragon-garuda-api:${{ github.sha }} -n production
          kubectl rollout status deployment/api-canary -n production
      
      - name: Monitor canary metrics
        run: sleep 300 # Monitor for 5 minutes
      
      - name: Full rollout
        run: |
          kubectl set image deployment/api api=dragon-garuda-api:${{ github.sha }} -n production
          kubectl rollout status deployment/api -n production
```

---

## 4. Infrastructure as Code

### Terraform Example (Cloud Infrastructure)

```hcl
# Example: Provision infrastructure for Scale-up stage

terraform {
  required_providers {
    alicloud = {
      source  = "aliyun/alicloud"
      version = "~> 1.200"
    }
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# China region (Aliyun)
provider "alicloud" {
  alias  = "china"
  region = "cn-shanghai"
}

# Indonesia region (AWS Singapore as proxy)
provider "aws" {
  alias  = "indonesia"
  region = "ap-southeast-1"
}

# Kubernetes cluster (China)
resource "alicloud_cs_managed_kubernetes" "china_cluster" {
  provider = alicloud.china
  name     = "dragon-garuda-cn"
  
  # Configuration details...
}

# Kubernetes cluster (Indonesia)
resource "aws_eks_cluster" "indonesia_cluster" {
  provider = aws.indonesia
  name     = "dragon-garuda-id"
  
  # Configuration details...
}

# PostgreSQL (China)
resource "alicloud_db_instance" "china_db" {
  provider     = alicloud.china
  engine       = "PostgreSQL"
  engine_version = "14.0"
  
  # Configuration details...
}

# PostgreSQL (Indonesia)
resource "aws_db_instance" "indonesia_db" {
  provider = aws.indonesia
  engine   = "postgres"
  engine_version = "14"
  
  # Configuration details...
}
```

---

## 5. Deployment Checklist

### Pre-Deployment
- [ ] Code merged to main branch
- [ ] All tests passing (unit, integration, E2E)
- [ ] Security scans completed
- [ ] Code coverage meets threshold
- [ ] Database migrations tested
- [ ] Configuration validated
- [ ] Secrets rotated (if needed)
- [ ] Deployment plan reviewed
- [ ] Rollback plan prepared
- [ ] Stakeholders notified

### During Deployment
- [ ] Maintenance window scheduled (if needed)
- [ ] Backup current database
- [ ] Deploy to staging first
- [ ] Run smoke tests on staging
- [ ] Monitor staging metrics
- [ ] Deploy to production (canary or blue-green)
- [ ] Monitor production metrics
- [ ] Validate critical flows
- [ ] Check error rates
- [ ] Verify CDN cache

### Post-Deployment
- [ ] Smoke tests pass in production
- [ ] Error rates normal
- [ ] Response times acceptable
- [ ] CDN cache hit ratio good
- [ ] Database performance normal
- [ ] No critical alerts
- [ ] User-facing features working
- [ ] Payment flows validated (if applicable)
- [ ] Update documentation
- [ ] Notify stakeholders of completion

---

## 6. Rollback Procedures

### Automated Rollback Triggers
- Error rate > 5% for 5 minutes
- Response time > 2 seconds for 95th percentile
- Health check failures > 50%
- Critical alert triggered

### Manual Rollback Steps

**Kubernetes Deployment:**
```bash
# Rollback to previous version
kubectl rollout undo deployment/api -n production

# Check rollback status
kubectl rollout status deployment/api -n production

# Verify previous version
kubectl get pods -n production -o jsonpath='{.items[*].spec.containers[*].image}'
```

**Database Migration Rollback:**
```bash
# Revert last migration
npm run migrate:down

# Verify database state
npm run migrate:status
```

**CDN Cache Invalidation:**
```bash
# Invalidate CDN cache to serve old content
# Aliyun CDN
aliyun cdn RefreshObjectCaches --ObjectPath /api/v1/*

# Cloudflare
curl -X POST "https://api.cloudflare.com/client/v4/zones/{zone_id}/purge_cache" \
  -H "Authorization: Bearer {api_token}" \
  -d '{"purge_everything":true}'
```

---

## 7. Monitoring & Observability

### Key Metrics to Monitor

**Application Metrics:**
- Request rate (requests/second)
- Response time (p50, p95, p99)
- Error rate (4xx, 5xx)
- Active connections
- Queue depth

**Infrastructure Metrics:**
- CPU utilization
- Memory usage
- Disk I/O
- Network bandwidth
- Database connections

**Business Metrics:**
- Bookings created
- Payment success rate
- Revenue per region
- User acquisition
- Conversion rate

### Monitoring Stack

**Prototype/Pilot:**
- **Uptime monitoring**: UptimeRobot or Pingdom
- **Error tracking**: Sentry or Rollbar
- **Logs**: CloudWatch or Papertrail
- **Basic metrics**: CDN provider dashboards

**Scale-up/Production:**
- **APM**: DataDog, New Relic, or Application Insights
- **Infrastructure**: Prometheus + Grafana
- **Logs**: ELK stack (Elasticsearch, Logstash, Kibana) or Splunk
- **Traces**: Jaeger or Zipkin
- **Alerts**: PagerDuty or Opsgenie

### Sample Alert Rules

```yaml
# Example: Prometheus alert rules
groups:
  - name: api_alerts
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value }} (threshold: 5%)"
      
      - alert: SlowResponseTime
        expr: histogram_quantile(0.95, http_request_duration_seconds) > 2
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Slow response time detected"
          description: "95th percentile is {{ $value }}s (threshold: 2s)"
      
      - alert: DatabaseConnectionPoolExhausted
        expr: db_connection_pool_active / db_connection_pool_max > 0.9
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Database connection pool nearly exhausted"
```

---

## 8. Backup & Disaster Recovery

### Backup Strategy

**Databases:**
- **Frequency**: Daily automated backups
- **Retention**: 30 days for daily, 12 months for monthly
- **Location**: Cross-region backup storage
- **Testing**: Monthly restore drills

**Application Data:**
- **Configuration**: Version-controlled in Git
- **Secrets**: Backed up in encrypted vault
- **CDN configs**: Documented and version-controlled

### Disaster Recovery Plan

**Recovery Time Objective (RTO):** < 4 hours  
**Recovery Point Objective (RPO):** < 1 hour

**Disaster Scenarios:**

1. **Region Outage (China or Indonesia)**
   - Redirect traffic to standby region via DNS
   - Activate backup CDN provider
   - Scale up capacity in available region
   - ETA: 30 minutes

2. **Database Failure**
   - Promote read replica to master
   - Update application configuration
   - Verify data integrity
   - ETA: 15 minutes

3. **Complete System Failure**
   - Restore from latest backup
   - Deploy to new infrastructure
   - Migrate traffic via DNS
   - ETA: 2-4 hours

---

## 9. Security Operations

### Secret Management
- **Development**: .env files (not committed)
- **Staging/Production**: HashiCorp Vault or AWS Secrets Manager
- **Rotation**: Quarterly for API keys, monthly for database passwords

### Access Control
- **Principle of least privilege**
- **MFA required** for production access
- **Audit logging** for all administrative actions
- **Regular access reviews** (quarterly)

### Vulnerability Management
- **Dependency scanning**: Weekly automated scans
- **Container scanning**: On every build
- **Penetration testing**: Quarterly
- **Security patches**: Applied within 7 days of release

**See also:** [Security Guidelines](security.md)

---

## 10. Runbook – Common Operations

### Restart API Service
```bash
# Kubernetes
kubectl rollout restart deployment/api -n production

# Docker
docker-compose restart api

# Systemd
sudo systemctl restart dragon-garuda-api
```

### Scale Up/Down
```bash
# Kubernetes - Scale to 5 replicas
kubectl scale deployment/api --replicas=5 -n production

# Auto-scaling
kubectl autoscale deployment/api --min=3 --max=10 --cpu-percent=80 -n production
```

### View Logs
```bash
# Kubernetes - Last 100 lines
kubectl logs -n production deployment/api --tail=100

# Follow logs in real-time
kubectl logs -n production deployment/api -f

# Filter logs by error
kubectl logs -n production deployment/api | grep ERROR
```

### Database Maintenance
```bash
# Create backup
pg_dump -h localhost -U postgres dragon_garuda > backup.sql

# Restore backup
psql -h localhost -U postgres dragon_garuda < backup.sql

# Run migrations
npm run migrate:up
```

### CDN Cache Operations
```bash
# Warm cache (pre-load popular content)
curl https://cdn.dragongaruda.network/api/v1/itinerary

# Invalidate specific paths
# See CDN provider documentation for specific commands
```

---

## 11. Capacity Planning

### Traffic Projections

| Stage     | Daily Users | Peak RPS | Storage | Bandwidth |
|-----------|-------------|----------|---------|-----------|
| Prototype | 100         | 5        | 1 GB    | 10 GB/mo  |
| Pilot     | 1,000       | 50       | 10 GB   | 100 GB/mo |
| Scale-up  | 10,000      | 500      | 100 GB  | 1 TB/mo   |
| Mature    | 100,000     | 5,000    | 1 TB    | 10 TB/mo  |

### Scaling Triggers
- **CPU** > 70% sustained for 5 minutes → Scale up
- **Memory** > 80% sustained for 5 minutes → Scale up
- **Response time** > 1 second for p95 → Investigate/scale
- **Error rate** > 1% → Investigate immediately

---

## 12. Documentation Updates

After each deployment, update:
- [ ] API documentation (if endpoints changed)
- [ ] Architecture diagrams (if infrastructure changed)
- [ ] Runbook (if procedures changed)
- [ ] Known issues list
- [ ] Change log
- [ ] Partner notification (if API changes affect partners)

---

## Next Steps

1. **Prototype:** Set up GitHub Pages + basic CDN
2. **Pilot:** Deploy VM + integrate OTA APIs
3. **Scale-up:** Containerize + multi-region deployment
4. **Production:** Implement full CI/CD + monitoring

For questions about deployment, see the [Architecture Guide](architecture.md) or contact the operations team.
