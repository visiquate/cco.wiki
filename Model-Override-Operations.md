# Model Override Operations

This page covers deploying, migrating, managing, and maintaining CCO with model overrides in production environments.

## Operator Responsibilities

- Deploy CCO with model overrides enabled
- Monitor override performance and cost savings
- Manage configuration changes
- Plan capacity and scaling
- Report on cost savings
- Handle incident response and disaster recovery

## Deployment

### Prerequisites

- Rust toolchain (1.70+)
- Anthropic API key
- Port 3000 (or alternate) available

### Build

```bash
cargo build --release
# Binary: ./target/release/cco
```

### Local Development

```bash
./target/release/cco run --port 3000

# Verify:
curl http://localhost:3000/health
```

Expected response:

```json
{
  "status": "ok",
  "overrides_enabled": true,
  "override_rules": 3,
  "cache_hits": 0,
  "cache_misses": 0
}
```

### Systemd Service (Linux/macOS)

Create `/etc/systemd/system/cco.service`:

```ini
[Unit]
Description=Claude Code Orchestrator (CCO)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=cco
WorkingDirectory=/opt/cco
Environment="ANTHROPIC_API_KEY=sk-ant-..."
ExecStart=/opt/cco/cco run --port 3000 --host 0.0.0.0
Restart=on-failure
RestartSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl start cco
sudo systemctl enable cco
sudo systemctl status cco
```

### Docker Deployment

```dockerfile
FROM rust:1.70 as builder
WORKDIR /app
COPY . .
RUN cargo build --release

FROM debian:bookworm-slim
COPY --from=builder /app/target/release/cco /usr/local/bin/
EXPOSE 3000
ENV ANTHROPIC_API_KEY=""
ENTRYPOINT ["cco", "run", "--host", "0.0.0.0", "--port", "3000"]
```

```bash
docker build -t cco:latest .
docker run -d --name cco --port 3000:3000 \
  -e ANTHROPIC_API_KEY="sk-ant-..." cco:latest
```

### Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cco
spec:
  replicas: 2
  selector:
    matchLabels:
      app: cco
  template:
    metadata:
      labels:
        app: cco
    spec:
      containers:
      - name: cco
        image: cco:latest
        ports:
        - containerPort: 3000
        env:
        - name: ANTHROPIC_API_KEY
          valueFrom:
            secretKeyRef:
              name: api-keys
              key: anthropic-key
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: cco-service
spec:
  selector:
    app: cco
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3000
  type: LoadBalancer
```

```bash
kubectl create secret generic api-keys --from-literal=anthropic-key="sk-ant-..."
kubectl apply -f cco-deployment.yaml
kubectl get pods -l app=cco
```

## Migration Guide

Migrating an existing CCO deployment to use model overrides takes 5-10 minutes with approximately 1-2 minutes of downtime. The risk level is very low since overrides can be disabled instantly.

### Step 1: Backup Configuration

```bash
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
cp config/model-overrides.toml config/model-overrides.toml.backup-${TIMESTAMP}
```

### Step 2: Verify Configuration File

```bash
ls -la config/model-overrides.toml
```

### Step 3: Enable Overrides

Edit `config/model-overrides.toml`:

```toml
[overrides]
enabled = true

rules = [
    ["claude-sonnet-4.5-20250929", "claude-haiku-4-5-20251001"],
    ["claude-sonnet-4", "claude-haiku-4-5-20251001"],
    ["claude-sonnet-3.5", "claude-haiku-4-5-20251001"],
]

[analytics]
log_overrides = true
track_statistics = true
report_format = "json"
```

### Step 4: Validate Syntax

Start CCO and check for TOML parse errors:

```bash
./target/release/cco run --port 3000
# Look for: "Error: failed to parse model-overrides.toml"
```

### Step 5: Restart CCO

```bash
# Systemd
sudo systemctl restart cco

# Docker
docker restart cco

# Kubernetes
kubectl rollout restart deployment/cco
```

### Step 6: Verify

```bash
curl http://localhost:3000/health | jq '.overrides_enabled'
# Should output: true
```

### Step 7: Monitor

Watch logs for override messages:

```bash
# Systemd
journalctl -u cco -f | grep -i "override"

# Docker
docker logs -f cco | grep -i "override"
```

Wait for Claude Code to make requests. Confirm override statistics:

```bash
curl http://localhost:3000/api/overrides/stats | jq
```

### Rollback Procedure

**Quick disable:**

```toml
[overrides]
enabled = false
```

Then restart CCO. Or restore from backup:

```bash
cp config/model-overrides.toml.backup-TIMESTAMP config/model-overrides.toml
sudo systemctl restart cco
```

### Migration Scenarios

| Scenario | Approach | Time |
|----------|----------|------|
| Single operator | Backup, enable, restart, verify | 5 minutes |
| Team with testing | Enable on staging first, test 1 week, then production | 1 week + 15 minutes |
| High availability | Rolling restart across instances behind load balancer | 30 minutes |

## Monitoring

### Health Check

```bash
curl http://localhost:3000/health
```

### Override Statistics

```bash
curl http://localhost:3000/api/overrides/stats
```

### Log Monitoring

```bash
# Local
./target/release/cco run --port 3000

# Systemd
journalctl -u cco -f

# Docker
docker logs -f cco

# Kubernetes
kubectl logs -f deployment/cco
```

Watch for: override statistics, cache hit/miss ratios, API errors, performance metrics.

### Dashboard

Access `http://localhost:3000` for real-time monitoring:

- **Project Tab**: cost, tokens, calls per project
- **Machine Tab**: system-wide analytics
- **Terminal Tab**: commands and debugging

### Alert Conditions

Set up alerts for:

| Condition | Threshold | Severity |
|-----------|-----------|----------|
| Override count unchanged | 1 hour | Warning |
| Overrides disabled unexpectedly | Immediate | Critical |
| Cache hit rate drop | Below 30% | Warning |
| Health check failure | Any | Critical |
| Response latency | Above 5 seconds | Warning |

**Prometheus alert rules example:**

```yaml
groups:
- name: cco
  rules:
  - alert: CCODown
    expr: up{job="cco"} == 0
    for: 5m
    annotations:
      summary: "CCO is down"

  - alert: OverridesNotWorking
    expr: increase(cco_overrides_total[1h]) == 0
    for: 1h
    annotations:
      summary: "No model overrides applied in the last hour"

  - alert: LowCacheHitRate
    expr: cco_cache_hit_rate < 0.3
    for: 10m
    annotations:
      summary: "Cache hit rate below 30%"
```

## Scaling and Capacity Planning

### Single Instance Performance

| Metric | Capacity |
|--------|----------|
| Throughput | 1,000+ requests/second |
| Concurrent connections | 500+ |
| Memory | 256MB-512MB |
| Cache size | 100MB-1GB |

### Capacity Estimates

| Scale | Agents | Requests/month | Instances | Memory/instance |
|-------|--------|---------------|-----------|-----------------|
| Small | 100 | 5,000 | 1 | 512MB |
| Large | 1,000 | 50,000 | 3 (load balanced) | 512MB |

### Horizontal Scaling

Deploy multiple instances behind a load balancer:

```nginx
upstream cco {
    least_conn;
    server localhost:3000 max_fails=2 fail_timeout=10s;
    server localhost:3001 max_fails=2 fail_timeout=10s;
}

server {
    listen 80;
    server_name api.company.com;

    location / {
        proxy_pass http://cco;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## Maintenance

### Regular Schedule

| Frequency | Tasks |
|-----------|-------|
| Daily | Check health endpoint, review override statistics, monitor logs |
| Weekly | Review cost savings dashboard, check cache hit rate trends |
| Monthly | Backup configuration, review and optimize rules, generate cost report |

### Updating CCO

```bash
git pull origin main
cargo build --release
sudo systemctl stop cco
sudo cp ./target/release/cco /opt/cco/
sudo systemctl start cco
curl http://localhost:3000/health
```

**Rolling update (Kubernetes):**

```bash
kubectl set image deployment/cco cco=cco:v2025.11.2
kubectl rollout status deployment/cco
# Rollback if needed:
kubectl rollout undo deployment/cco
```

### Backup and Recovery

**Backup:**

```bash
cp -r config/ /backups/cco-config-$(date +%Y%m%d)/
```

**Recovery:**

```bash
cp /backups/cco-config-20251115/model-overrides.toml config/
sudo systemctl restart cco
curl http://localhost:3000/health
```

## Security Considerations

### API Key Management

- Store API keys in environment variables, not configuration files
- Use secret management for production (Kubernetes Secrets, HashiCorp Vault)
- Rotate keys periodically

### Access Control

- Restrict CCO endpoint access to authorized clients only
- Use firewall rules to limit who can reach the CCO port
- Consider authentication for the dashboard

```bash
# Allow only localhost
ufw allow from 127.0.0.1 to any port 3000
```

## Disaster Recovery

### If CCO Goes Down

**Immediate (5 minutes):**

1. Restart CCO service
2. Verify health endpoint
3. Confirm overrides are working

**Short-term (30 minutes):**

1. Check logs for root cause
2. Verify API key validity
3. Restore configuration from backup if needed

**Fallback (if CCO cannot be restored):**

1. Point `ANTHROPIC_API_BASE_URL` directly to Anthropic API
2. Users get full-price API calls (no overrides)
3. Restore CCO in parallel
4. Switch back when CCO is ready

## Post-Migration Monitoring Checklist

- [ ] Configuration file backed up
- [ ] `enabled = true` in `[overrides]` section
- [ ] CCO service restarted without errors
- [ ] Health check returns `overrides_enabled: true`
- [ ] Override statistics show non-zero counts
- [ ] Dashboard accessible
- [ ] Cost metrics showing overridden model pricing
- [ ] No error messages in logs
- [ ] Team notified of change

## Troubleshooting

### CCO Will Not Start

1. **Port in use:** `lsof -i :3000` -- kill the process or use a different port
2. **API key not set:** verify `ANTHROPIC_API_KEY` environment variable
3. **Config file issues:** check TOML syntax; CCO reports parse errors on startup

### Overrides Not Working

1. Verify `enabled = true` in config
2. Verify model name strings match exactly (case-sensitive)
3. Confirm Claude Code uses CCO: `echo $ANTHROPIC_API_BASE_URL`
4. Restart CCO to reload configuration
5. Check logs: `journalctl -u cco | grep -i error`

### High Latency

1. Check system resources: `top -p $(pgrep cco)`
2. Check network connectivity: `ping api.anthropic.com`
3. Consider horizontal scaling (more instances)
4. Reduce cache size if memory-bound

### Configuration Changes Not Taking Effect

Configuration changes require a CCO restart. Verify the file was saved, restart the service, then check statistics.

---

See also:
- [Model Override](Model-Override) -- user guide and configuration reference
- [Cost Analysis](Cost-Analysis) -- detailed cost breakdowns and ROI
- [API Reference](API-Reference) -- endpoint documentation for monitoring
