# Monitoring Guide

This guide covers monitoring setup, metrics collection, health checks, and alerting for SenseVoiceSmall-RKNN2-API.

## 📊 Monitoring Overview

### Monitoring Stack

```
┌─────────────────────────────────────────────────────────────────┐
│                    Monitoring Architecture                      │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                SenseVoice API                               │ │
│  │  - Prometheus metrics endpoint                              │ │
│  │  - Health check endpoint                                    │ │
│  │  - Application logs                                         │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                │                                │
│                                ▼                                │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                  Prometheus                                 │ │
│  │  - Metrics collection                                       │ │
│  │  - Data storage                                             │ │
│  │  - Alert evaluation                                         │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                │                                │
│                                ▼                                │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                   Grafana                                   │ │
│  │  - Dashboard visualization                                  │ │
│  │  - Alert management                                         │ │
│  │  - User interface                                           │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### Key Metrics

**Application Metrics:**
- Request count and rate
- Response time and latency
- Error rates and types
- Active requests

**Business Metrics:**
- Transcription success rate
- Audio processing time
- Language distribution
- Emotion detection accuracy

**System Metrics:**
- CPU and memory usage
- Model loading time
- File upload statistics
- Batch processing performance

## 🔧 Prometheus Setup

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
    honor_labels: true

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']
    scrape_interval: 15s

  - job_name: 'docker'
    static_configs:
      - targets: ['docker-exporter:9323']
    scrape_interval: 15s

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093
```

### Docker Compose Monitoring

```yaml
# docker-compose.monitoring.yml
version: '3.8'

services:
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
      - '--web.enable-admin-api'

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
      - GF_INSTALL_PLUGINS=grafana-piechart-panel
    depends_on:
      - prometheus

  alertmanager:
    image: prom/alertmanager:latest
    container_name: sensevoice-alertmanager
    restart: unless-stopped
    ports:
      - "9093:9093"
    volumes:
      - ./monitoring/alertmanager.yml:/etc/alertmanager/alertmanager.yml
      - alertmanager_data:/alertmanager
    command:
      - '--config.file=/etc/alertmanager/alertmanager.yml'
      - '--storage.path=/alertmanager'

  node-exporter:
    image: prom/node-exporter:latest
    container_name: sensevoice-node-exporter
    restart: unless-stopped
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.ignored-mount-points=^/(sys|proc|dev|host|etc)($$|/)'

volumes:
  prometheus_data:
  grafana_data:
  alertmanager_data:
```

## 📈 Metrics Collection

### Application Metrics

**Request Metrics:**
```python
# api/metrics.py
from prometheus_client import Counter, Histogram, Gauge, generate_latest

# Request counters
REQUESTS_TOTAL = Counter(
    'sensevoice_requests_total',
    'Total requests',
    ['endpoint', 'method', 'status']
)

# Request duration
REQUEST_DURATION = Histogram(
    'sensevoice_request_duration_seconds',
    'Request latency',
    ['endpoint', 'method'],
    buckets=[0.1, 0.5, 1.0, 2.0, 5.0, 10.0, 30.0, 60.0]
)

# Active requests
ACTIVE_REQUESTS = Gauge(
    'sensevoice_active_requests',
    'Number of active requests'
)

# Transcription metrics
TRANSCRIPTION_DURATION = Histogram(
    'sensevoice_transcription_duration_seconds',
    'Transcription processing time',
    buckets=[0.1, 0.5, 1.0, 2.0, 5.0, 10.0, 30.0, 60.0]
)

AUDIO_DURATION = Histogram(
    'sensevoice_audio_duration_seconds',
    'Audio duration processed',
    buckets=[1, 5, 10, 30, 60, 300, 600]
)

# Model metrics
MODEL_LOAD_TIME = Histogram(
    'sensevoice_model_load_time_seconds',
    'Model loading time',
    buckets=[1, 5, 10, 30, 60]
)

MODEL_MEMORY_USAGE = Gauge(
    'sensevoice_model_memory_bytes',
    'Model memory usage in bytes'
)

# Error metrics
ERRORS_TOTAL = Counter(
    'sensevoice_errors_total',
    'Total errors',
    ['type', 'endpoint']
)
```

**Metrics Collection:**
```python
# api/app.py
import time
from functools import wraps
from flask import request, g

def collect_metrics(f):
    @wraps(f)
    def decorated_function(*args, **kwargs):
        start_time = time.time()
        ACTIVE_REQUESTS.inc()
        
        try:
            response = f(*args, **kwargs)
            status = response.status_code if hasattr(response, 'status_code') else 200
            REQUESTS_TOTAL.labels(
                endpoint=request.endpoint,
                method=request.method,
                status=status
            ).inc()
            return response
        except Exception as e:
            ERRORS_TOTAL.labels(
                type=type(e).__name__,
                endpoint=request.endpoint
            ).inc()
            raise
        finally:
            duration = time.time() - start_time
            REQUEST_DURATION.labels(
                endpoint=request.endpoint,
                method=request.method
            ).observe(duration)
            ACTIVE_REQUESTS.dec()
    
    return decorated_function

@app.route('/metrics')
def metrics():
    """Prometheus metrics endpoint."""
    return generate_latest(), 200, {'Content-Type': 'text/plain'}
```

### Business Metrics

**Transcription Metrics:**
```python
# api/transcription_metrics.py
class TranscriptionMetrics:
    def __init__(self):
        self.transcription_success = Counter(
            'sensevoice_transcription_success_total',
            'Successful transcriptions',
            ['language', 'emotion']
        )
        
        self.transcription_errors = Counter(
            'sensevoice_transcription_errors_total',
            'Transcription errors',
            ['error_type', 'language']
        )
        
        self.batch_processing = Histogram(
            'sensevoice_batch_processing_duration_seconds',
            'Batch processing time',
            ['batch_size']
        )
        
        self.file_upload_size = Histogram(
            'sensevoice_file_upload_size_bytes',
            'File upload size',
            buckets=[1024, 10240, 102400, 1048576, 10485760, 104857600]
        )
    
    def record_transcription(self, result, language, emotion):
        """Record successful transcription."""
        self.transcription_success.labels(
            language=language,
            emotion=emotion
        ).inc()
    
    def record_error(self, error_type, language):
        """Record transcription error."""
        self.transcription_errors.labels(
            error_type=error_type,
            language=language
        ).inc()
    
    def record_batch_processing(self, batch_size, duration):
        """Record batch processing time."""
        self.batch_processing.labels(batch_size=batch_size).observe(duration)
    
    def record_file_upload(self, file_size):
        """Record file upload size."""
        self.file_upload_size.observe(file_size)
```

## 🔍 Health Checks

### Health Check Endpoint

```python
# api/health.py
import psutil
import os
from flask import jsonify

@app.route('/health')
def health_check():
    """Health check endpoint."""
    health_status = {
        'status': 'healthy',
        'timestamp': datetime.utcnow().isoformat(),
        'version': '1.0.0',
        'models_loaded': [],
        'system': {},
        'dependencies': {}
    }
    
    # Check model loading
    try:
        models = api_instance.get_loaded_models()
        health_status['models_loaded'] = models
    except Exception as e:
        health_status['status'] = 'unhealthy'
        health_status['error'] = f'Model loading failed: {str(e)}'
    
    # Check system resources
    try:
        cpu_percent = psutil.cpu_percent(interval=1)
        memory = psutil.virtual_memory()
        disk = psutil.disk_usage('/')
        
        health_status['system'] = {
            'cpu_percent': cpu_percent,
            'memory_percent': memory.percent,
            'memory_available_gb': memory.available / (1024**3),
            'disk_percent': disk.percent,
            'disk_free_gb': disk.free / (1024**3)
        }
    except Exception as e:
        health_status['system_error'] = str(e)
    
    # Check dependencies
    try:
        # Check RKNN2 availability
        import rknnlite
        health_status['dependencies']['rknn2'] = 'available'
    except ImportError:
        health_status['dependencies']['rknn2'] = 'unavailable'
        health_status['status'] = 'unhealthy'
    
    # Determine overall status
    if health_status['status'] == 'healthy':
        status_code = 200
    else:
        status_code = 503
    
    return jsonify(health_status), status_code
```

### Detailed Health Check

```python
# api/detailed_health.py
@app.route('/health/detailed')
def detailed_health_check():
    """Detailed health check with component status."""
    components = {
        'api': check_api_health(),
        'models': check_models_health(),
        'system': check_system_health(),
        'storage': check_storage_health(),
        'network': check_network_health()
    }
    
    overall_status = 'healthy'
    if any(comp['status'] == 'unhealthy' for comp in components.values()):
        overall_status = 'unhealthy'
    
    return jsonify({
        'status': overall_status,
        'timestamp': datetime.utcnow().isoformat(),
        'components': components
    })

def check_api_health():
    """Check API component health."""
    return {
        'status': 'healthy',
        'uptime': time.time() - start_time,
        'active_requests': get_active_request_count(),
        'last_request': get_last_request_time()
    }

def check_models_health():
    """Check model component health."""
    try:
        models = api_instance.get_loaded_models()
        return {
            'status': 'healthy',
            'loaded_models': models,
            'model_memory_usage': get_model_memory_usage()
        }
    except Exception as e:
        return {
            'status': 'unhealthy',
            'error': str(e)
        }
```

## 📊 Grafana Dashboards

### Main Dashboard

```json
// monitoring/grafana/dashboards/sensevoice-main.json
{
  "dashboard": {
    "title": "SenseVoice API Dashboard",
    "panels": [
      {
        "title": "Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(sensevoice_requests_total[5m])",
            "legendFormat": "{{endpoint}} - {{method}}"
          }
        ],
        "yAxes": [
          {
            "label": "Requests per second"
          }
        ]
      },
      {
        "title": "Response Time",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(sensevoice_request_duration_seconds_bucket[5m]))",
            "legendFormat": "95th percentile - {{endpoint}}"
          },
          {
            "expr": "histogram_quantile(0.50, rate(sensevoice_request_duration_seconds_bucket[5m]))",
            "legendFormat": "50th percentile - {{endpoint}}"
          }
        ],
        "yAxes": [
          {
            "label": "Response time (seconds)"
          }
        ]
      },
      {
        "title": "Error Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(sensevoice_errors_total[5m])",
            "legendFormat": "{{type}} - {{endpoint}}"
          }
        ],
        "yAxes": [
          {
            "label": "Errors per second"
          }
        ]
      },
      {
        "title": "Active Requests",
        "type": "stat",
        "targets": [
          {
            "expr": "sensevoice_active_requests",
            "legendFormat": "Active Requests"
          }
        ]
      },
      {
        "title": "Transcription Success Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(sensevoice_transcription_success_total[5m])",
            "legendFormat": "{{language}} - {{emotion}}"
          }
        ],
        "yAxes": [
          {
            "label": "Transcriptions per second"
          }
        ]
      },
      {
        "title": "System Resources",
        "type": "graph",
        "targets": [
          {
            "expr": "100 - (avg by (instance) (irate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)",
            "legendFormat": "CPU Usage %"
          },
          {
            "expr": "100 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100)",
            "legendFormat": "Memory Usage %"
          }
        ],
        "yAxes": [
          {
            "label": "Usage %"
          }
        ]
      }
    ]
  }
}
```

### Performance Dashboard

```json
// monitoring/grafana/dashboards/sensevoice-performance.json
{
  "dashboard": {
    "title": "SenseVoice Performance Dashboard",
    "panels": [
      {
        "title": "Transcription Processing Time",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(sensevoice_transcription_duration_seconds_bucket[5m]))",
            "legendFormat": "95th percentile"
          },
          {
            "expr": "histogram_quantile(0.50, rate(sensevoice_transcription_duration_seconds_bucket[5m]))",
            "legendFormat": "50th percentile"
          }
        ]
      },
      {
        "title": "Audio Duration Distribution",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(sensevoice_audio_duration_seconds_bucket[5m])",
            "legendFormat": "{{le}}"
          }
        ]
      },
      {
        "title": "Batch Processing Performance",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(sensevoice_batch_processing_duration_seconds_bucket[5m]))",
            "legendFormat": "95th percentile - {{batch_size}} files"
          }
        ]
      },
      {
        "title": "Model Memory Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "sensevoice_model_memory_bytes",
            "legendFormat": "Model Memory"
          }
        ]
      },
      {
        "title": "File Upload Size Distribution",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(sensevoice_file_upload_size_bytes_bucket[5m])",
            "legendFormat": "{{le}}"
          }
        ]
      }
    ]
  }
}
```

## 🚨 Alerting

### Alert Rules

```yaml
# monitoring/alerts.yml
groups:
  - name: sensevoice
    rules:
      - alert: HighErrorRate
        expr: rate(sensevoice_errors_total[5m]) > 0.1
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value }} errors per second"

      - alert: HighResponseTime
        expr: histogram_quantile(0.95, rate(sensevoice_request_duration_seconds_bucket[5m])) > 30
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High response time detected"
          description: "95th percentile response time is {{ $value }} seconds"

      - alert: HighMemoryUsage
        expr: (container_memory_usage_bytes{container="sensevoice"} / container_spec_memory_limit_bytes{container="sensevoice"}) > 0.8
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage detected"
          description: "Memory usage is {{ $value | humanizePercentage }}"

      - alert: ServiceDown
        expr: up{job="sensevoice"} == 0
        for: 30s
        labels:
          severity: critical
        annotations:
          summary: "SenseVoice service is down"
          description: "Service has been down for more than 30 seconds"

      - alert: ModelLoadingFailed
        expr: sensevoice_model_load_time_seconds > 60
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Model loading failed"
          description: "Model loading took {{ $value }} seconds"

      - alert: HighTranscriptionErrors
        expr: rate(sensevoice_transcription_errors_total[5m]) > 0.05
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High transcription error rate"
          description: "Transcription error rate is {{ $value }} errors per second"

      - alert: LowSuccessRate
        expr: rate(sensevoice_transcription_success_total[5m]) / (rate(sensevoice_transcription_success_total[5m]) + rate(sensevoice_transcription_errors_total[5m])) < 0.95
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Low transcription success rate"
          description: "Success rate is {{ $value | humanizePercentage }}"
```

### Alert Manager Configuration

```yaml
# monitoring/alertmanager.yml
global:
  resolve_timeout: 5m
  slack_api_url: 'https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK'

route:
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h
  receiver: 'web.hook'

receivers:
  - name: 'web.hook'
    webhook_configs:
      - url: 'http://127.0.0.1:5001/'

  - name: 'slack'
    slack_configs:
      - channel: '#alerts'
        title: '{{ template "slack.title" . }}'
        text: '{{ template "slack.text" . }}'
        send_resolved: true

templates:
  - '/etc/alertmanager/template/*.tmpl'
```

## 📝 Logging

### Log Configuration

```python
# api/logging_config.py
import logging
import logging.handlers
import os

def setup_logging():
    """Setup application logging."""
    # Create logs directory
    os.makedirs('/var/log/sensevoice', exist_ok=True)
    
    # Configure root logger
    logging.basicConfig(
        level=logging.INFO,
        format='%(asctime)s %(name)s %(levelname)s [%(filename)s:%(lineno)d] %(message)s',
        handlers=[
            logging.handlers.RotatingFileHandler(
                '/var/log/sensevoice/app.log',
                maxBytes=10*1024*1024,  # 10MB
                backupCount=5
            ),
            logging.StreamHandler()
        ]
    )
    
    # Configure specific loggers
    logger = logging.getLogger('sensevoice')
    logger.setLevel(logging.INFO)
    
    # Security logger
    security_logger = logging.getLogger('sensevoice.security')
    security_logger.setLevel(logging.INFO)
    security_handler = logging.handlers.RotatingFileHandler(
        '/var/log/sensevoice/security.log',
        maxBytes=10*1024*1024,
        backupCount=5
    )
    security_logger.addHandler(security_handler)
    
    # Performance logger
    perf_logger = logging.getLogger('sensevoice.performance')
    perf_logger.setLevel(logging.INFO)
    perf_handler = logging.handlers.RotatingFileHandler(
        '/var/log/sensevoice/performance.log',
        maxBytes=10*1024*1024,
        backupCount=5
    )
    perf_logger.addHandler(perf_handler)
```

### Structured Logging

```python
# api/structured_logging.py
import json
import logging
from datetime import datetime

class StructuredLogger:
    def __init__(self, logger_name):
        self.logger = logging.getLogger(logger_name)
    
    def log_request(self, request, response, duration):
        """Log structured request information."""
        log_data = {
            'timestamp': datetime.utcnow().isoformat(),
            'type': 'request',
            'method': request.method,
            'path': request.path,
            'status_code': response.status_code,
            'duration': duration,
            'ip_address': request.remote_addr,
            'user_agent': request.headers.get('User-Agent', ''),
            'content_length': request.content_length
        }
        
        self.logger.info(json.dumps(log_data))
    
    def log_transcription(self, audio_duration, processing_time, language, emotion):
        """Log structured transcription information."""
        log_data = {
            'timestamp': datetime.utcnow().isoformat(),
            'type': 'transcription',
            'audio_duration': audio_duration,
            'processing_time': processing_time,
            'language': language,
            'emotion': emotion,
            'real_time_factor': audio_duration / processing_time
        }
        
        self.logger.info(json.dumps(log_data))
    
    def log_error(self, error_type, error_message, context=None):
        """Log structured error information."""
        log_data = {
            'timestamp': datetime.utcnow().isoformat(),
            'type': 'error',
            'error_type': error_type,
            'error_message': error_message,
            'context': context or {}
        }
        
        self.logger.error(json.dumps(log_data))
```

## 🔧 Monitoring Setup Scripts

### Setup Script

```bash
#!/bin/bash
# scripts/setup-monitoring.sh

echo "Setting up monitoring for SenseVoice API..."

# Create monitoring directories
mkdir -p monitoring/grafana/dashboards
mkdir -p monitoring/grafana/datasources
mkdir -p monitoring/prometheus

# Copy configuration files
cp monitoring/prometheus.yml monitoring/prometheus/
cp monitoring/alerts.yml monitoring/prometheus/
cp monitoring/alertmanager.yml monitoring/alertmanager/

# Copy Grafana dashboards
cp monitoring/grafana/dashboards/*.json monitoring/grafana/dashboards/

# Set permissions
chmod 644 monitoring/prometheus/*
chmod 644 monitoring/grafana/dashboards/*
chmod 644 monitoring/alertmanager/*

# Start monitoring stack
docker compose -f docker-compose.monitoring.yml up -d

echo "Monitoring setup completed!"
echo "Prometheus: http://localhost:9090"
echo "Grafana: http://localhost:3000 (admin/admin123)"
echo "AlertManager: http://localhost:9093"
```

### Health Check Script

```bash
#!/bin/bash
# scripts/health-check.sh

echo "Performing health check..."

# Check API health
echo "Checking API health..."
curl -f http://localhost:8080/health
if [ $? -eq 0 ]; then
    echo "✅ API is healthy"
else
    echo "❌ API is unhealthy"
    exit 1
fi

# Check Prometheus
echo "Checking Prometheus..."
curl -f http://localhost:9090/-/healthy
if [ $? -eq 0 ]; then
    echo "✅ Prometheus is healthy"
else
    echo "❌ Prometheus is unhealthy"
fi

# Check Grafana
echo "Checking Grafana..."
curl -f http://localhost:3000/api/health
if [ $? -eq 0 ]; then
    echo "✅ Grafana is healthy"
else
    echo "❌ Grafana is unhealthy"
fi

# Check metrics endpoint
echo "Checking metrics endpoint..."
curl -f http://localhost:8080/metrics | head -10
if [ $? -eq 0 ]; then
    echo "✅ Metrics endpoint is working"
else
    echo "❌ Metrics endpoint is not working"
fi

echo "Health check completed!"
```

## 🔗 Related Documentation

- [API Reference](api-reference.md) - API endpoints and metrics
- [Performance Guide](performance.md) - Performance monitoring
- [Deployment Guide](Deployment.md) - Production monitoring setup
- [Troubleshooting](Troubleshooting.md) - Monitoring issues
- [Architecture](Architecture.md) - System architecture 