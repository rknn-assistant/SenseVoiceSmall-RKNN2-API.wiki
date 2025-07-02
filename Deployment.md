# Deployment Guide

This guide covers production deployment, scaling, and monitoring for SenseVoiceSmall-RKNN2-API.

## 🚀 Production Deployment

### Prerequisites

**Hardware Requirements:**
- **CPU**: RK3588 or compatible ARM64 processor
- **Memory**: 4GB+ RAM (8GB recommended)
- **Storage**: 10GB+ SSD storage
- **Network**: Stable internet connection

**Software Requirements:**
- **OS**: Ubuntu 20.04+ or Debian 11+
- **Docker**: 20.10+ with Compose
- **Git**: 2.20+ with submodule support
- **Monitoring**: Prometheus + Grafana (optional)

### Production Environment Setup

```bash
# Create production user
sudo useradd -m -s /bin/bash sensevoice
sudo usermod -aG docker sensevoice

# Create application directory
sudo mkdir -p /opt/sensevoice
sudo chown sensevoice:sensevoice /opt/sensevoice

# Switch to production user
sudo su - sensevoice
cd /opt/sensevoice
```

### Production Configuration

```yaml
# docker-compose.prod.yml
version: '3.8'

services:
  sensevoice:
    build: .
    image: sensevoice-api:latest
    container_name: sensevoice-api
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - ./audio:/opt/sensevoice/audio:ro
      - ./models:/opt/sensevoice/models:ro
      - sensevoice_data:/opt/sensevoice/data
      - ./logs:/opt/sensevoice/logs
    environment:
      - SPEECH_SCALE=0.5
      - PYTHONUNBUFFERED=1
      - FLASK_DEBUG=false
      - PORT=8080
      - MAX_BATCH_SIZE=10
      - REQUEST_TIMEOUT=300
    deploy:
      resources:
        limits:
          memory: 4G
          cpus: '4.0'
        reservations:
          memory: 2G
          cpus: '2.0'
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  nginx:
    image: nginx:alpine
    container_name: sensevoice-nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./nginx/ssl:/etc/nginx/ssl
      - ./logs/nginx:/var/log/nginx
    depends_on:
      - sensevoice

  prometheus:
    image: prom/prometheus:latest
    container_name: sensevoice-prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - ./monitoring/alerts.yml:/etc/prometheus/alerts.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
      - '--storage.tsdb.retention.time=30d'
      - '--web.enable-lifecycle'

  grafana:
    image: grafana/grafana:latest
    container_name: sensevoice-grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards
      - ./monitoring/grafana/datasources:/etc/grafana/provisioning/datasources
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin123
      - GF_USERS_ALLOW_SIGN_UP=false
    depends_on:
      - prometheus

volumes:
  sensevoice_data:
  prometheus_data:
  grafana_data:
```

### Nginx Configuration

```nginx
# nginx/nginx.conf
events {
    worker_connections 1024;
}

http {
    upstream sensevoice_backend {
        server sensevoice:8080;
    }

    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

    server {
        listen 80;
        server_name your-domain.com;

        # Redirect to HTTPS
        return 301 https://$server_name$request_uri;
    }

    server {
        listen 443 ssl http2;
        server_name your-domain.com;

        # SSL configuration
        ssl_certificate /etc/nginx/ssl/cert.pem;
        ssl_certificate_key /etc/nginx/ssl/key.pem;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512;
        ssl_prefer_server_ciphers off;

        # Security headers
        add_header X-Frame-Options DENY;
        add_header X-Content-Type-Options nosniff;
        add_header X-XSS-Protection "1; mode=block";
        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains";

        # Rate limiting
        limit_req zone=api burst=20 nodelay;

        # API endpoints
        location / {
            proxy_pass http://sensevoice_backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_read_timeout 300s;
            proxy_connect_timeout 60s;
            proxy_send_timeout 300s;
        }

        # Health check
        location /health {
            proxy_pass http://sensevoice_backend/health;
            access_log off;
        }

        # Metrics
        location /metrics {
            proxy_pass http://sensevoice_backend/metrics;
            access_log off;
        }
    }
}
```

## 🔧 System Optimization

### Kernel Optimization

```bash
# /etc/sysctl.conf
# Memory optimization
vm.swappiness=10
vm.dirty_ratio=15
vm.dirty_background_ratio=5
vm.overcommit_memory=1

# Network optimization
net.core.rmem_max=16777216
net.core.wmem_max=16777216
net.ipv4.tcp_rmem=4096 87380 16777216
net.ipv4.tcp_wmem=4096 65536 16777216

# File system optimization
fs.file-max=65536
fs.inotify.max_user_watches=524288

# Apply changes
sudo sysctl -p
```

### CPU and I/O Optimization

```bash
# CPU governor
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# I/O scheduler
echo deadline | sudo tee /sys/block/sda/queue/scheduler

# Disable swap
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab
```

### Docker Optimization

```json
// /etc/docker/daemon.json
{
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "default-ulimits": {
    "nofile": {
      "Hard": 65536,
      "Name": "nofile",
      "Soft": 65536
    }
  },
  "max-concurrent-downloads": 10,
  "max-concurrent-uploads": 5
}
```

## 📊 Monitoring Setup

### Prometheus Configuration

```yaml
# monitoring/prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alerts.yml"

scrape_configs:
  - job_name: 'sensevoice'
    static_configs:
      - targets: ['sensevoice:8080']
    metrics_path: '/metrics'
    scrape_interval: 5s
    scrape_timeout: 10s

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']
    scrape_interval: 15s

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093
```

### Alert Rules

```yaml
# monitoring/alerts.yml
groups:
  - name: sensevoice
    rules:
      - alert: HighErrorRate
        expr: rate(transcription_errors_total[5m]) > 0.1
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "High transcription error rate"
          description: "Error rate is {{ $value }} errors per second"

      - alert: HighResponseTime
        expr: histogram_quantile(0.95, rate(transcription_duration_seconds_bucket[5m])) > 30
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High response time"
          description: "95th percentile response time is {{ $value }} seconds"

      - alert: HighMemoryUsage
        expr: (container_memory_usage_bytes{container="sensevoice"} / container_spec_memory_limit_bytes{container="sensevoice"}) > 0.8
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage"
          description: "Memory usage is {{ $value | humanizePercentage }}"

      - alert: ServiceDown
        expr: up{job="sensevoice"} == 0
        for: 30s
        labels:
          severity: critical
        annotations:
          summary: "SenseVoice service is down"
          description: "Service has been down for more than 30 seconds"
```

### Grafana Dashboards

```json
// monitoring/grafana/dashboards/sensevoice.json
{
  "dashboard": {
    "title": "SenseVoice API Dashboard",
    "panels": [
      {
        "title": "Transcription Requests",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(transcription_requests_total[5m])",
            "legendFormat": "requests/sec"
          }
        ]
      },
      {
        "title": "Response Time",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(transcription_duration_seconds_bucket[5m]))",
            "legendFormat": "95th percentile"
          }
        ]
      },
      {
        "title": "Memory Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "container_memory_usage_bytes{container=\"sensevoice\"} / 1024 / 1024",
            "legendFormat": "MB"
          }
        ]
      }
    ]
  }
}
```

## 🔄 Scaling Strategies

### Horizontal Scaling

```yaml
# docker-compose.scale.yml
version: '3.8'

services:
  sensevoice:
    image: sensevoice-api:latest
    deploy:
      replicas: 3
      resources:
        limits:
          memory: 2G
          cpus: '2.0'
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first

  nginx:
    image: nginx:alpine
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - sensevoice
```

### Load Balancer Configuration

```nginx
# nginx/nginx.conf (scaled)
upstream sensevoice_backend {
    server sensevoice:8080 max_fails=3 fail_timeout=30s;
    server sensevoice:8080 max_fails=3 fail_timeout=30s;
    server sensevoice:8080 max_fails=3 fail_timeout=30s;
}

# Health checks
match health_check {
    status 200;
    header Content-Type = application/json;
    body ~ '"status":"healthy"';
}

server {
    location / {
        proxy_pass http://sensevoice_backend;
        proxy_next_upstream error timeout invalid_header http_500 http_502 http_503;
        proxy_next_upstream_tries 3;
        proxy_next_upstream_timeout 10s;
    }
}
```

### Auto-scaling with Docker Swarm

```yaml
# docker-stack.yml
version: '3.8'

services:
  sensevoice:
    image: sensevoice-api:latest
    deploy:
      replicas: 2
      resources:
        limits:
          memory: 2G
          cpus: '2.0'
      restart_policy:
        condition: on-failure
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
      rollback_config:
        parallelism: 1
        delay: 5s
        order: stop-first
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
```

## 🔒 Security Configuration

### SSL/TLS Setup

```bash
# Generate SSL certificate
sudo mkdir -p /opt/sensevoice/nginx/ssl
cd /opt/sensevoice/nginx/ssl

# Self-signed certificate (for testing)
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout key.pem -out cert.pem \
  -subj "/C=US/ST=State/L=City/O=Organization/CN=your-domain.com"

# Let's Encrypt (for production)
sudo apt-get install certbot python3-certbot-nginx
sudo certbot --nginx -d your-domain.com
```

### Security Headers

```nginx
# Security headers
add_header X-Frame-Options DENY;
add_header X-Content-Type-Options nosniff;
add_header X-XSS-Protection "1; mode=block";
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains";
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'";
add_header Referrer-Policy "strict-origin-when-cross-origin";
```

### Firewall Configuration

```bash
# UFW firewall setup
sudo ufw enable
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH
sudo ufw allow ssh

# Allow HTTP/HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Allow monitoring ports
sudo ufw allow 9090/tcp  # Prometheus
sudo ufw allow 3000/tcp  # Grafana

# Status
sudo ufw status verbose
```

## 🔄 Backup and Recovery

### Backup Strategy

```bash
#!/bin/bash
# backup.sh
#!/bin/bash

BACKUP_DIR="/opt/backups/sensevoice"
DATE=$(date +%Y%m%d_%H%M%S)

# Create backup directory
mkdir -p $BACKUP_DIR

# Backup configuration
tar -czf $BACKUP_DIR/config_$DATE.tar.gz \
  docker-compose.prod.yml \
  nginx/ \
  monitoring/ \
  .env

# Backup data volumes
docker run --rm -v sensevoice_data:/data -v $BACKUP_DIR:/backup \
  alpine tar -czf /backup/data_$DATE.tar.gz -C /data .

# Backup logs
tar -czf $BACKUP_DIR/logs_$DATE.tar.gz logs/

# Clean old backups (keep 7 days)
find $BACKUP_DIR -name "*.tar.gz" -mtime +7 -delete

echo "Backup completed: $BACKUP_DIR"
```

### Recovery Procedure

```bash
#!/bin/bash
# restore.sh
#!/bin/bash

BACKUP_FILE=$1
BACKUP_DIR="/opt/backups/sensevoice"

if [ -z "$BACKUP_FILE" ]; then
    echo "Usage: $0 <backup_file>"
    exit 1
fi

# Stop services
docker compose down

# Restore configuration
tar -xzf $BACKUP_DIR/config_$BACKUP_FILE.tar.gz

# Restore data
docker run --rm -v sensevoice_data:/data -v $BACKUP_DIR:/backup \
  alpine tar -xzf /backup/data_$BACKUP_FILE.tar.gz -C /data

# Start services
docker compose up -d

echo "Recovery completed"
```

## 🔧 Maintenance

### Update Procedure

```bash
#!/bin/bash
# update.sh
#!/bin/bash

echo "Starting update procedure..."

# Backup current deployment
./backup.sh

# Pull latest changes
git pull origin main
git submodule update --init --recursive

# Build new image
docker compose build --no-cache

# Update with zero downtime
docker compose up -d --no-deps --build sensevoice

# Health check
sleep 30
curl -f http://localhost:8080/health

if [ $? -eq 0 ]; then
    echo "Update successful"
else
    echo "Update failed, rolling back..."
    docker compose rollback sensevoice
fi
```

### Log Rotation

```bash
# /etc/logrotate.d/sensevoice
/opt/sensevoice/logs/*.log {
    daily
    missingok
    rotate 7
    compress
    delaycompress
    notifempty
    create 644 sensevoice sensevoice
    postrotate
        docker compose restart sensevoice
    endscript
}
```

## 🔗 Related Documentation

- [Installation Guide](Installation-Guide) - Initial setup
- [Performance Guide](Performance-Guide) - Performance optimization
- [Monitoring](Monitoring) - Monitoring setup
- [Troubleshooting](Troubleshooting) - Issue resolution
- [Security](Security) - Security best practices 