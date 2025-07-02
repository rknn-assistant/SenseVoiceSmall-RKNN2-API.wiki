# Docker Setup

This guide covers Docker configuration, optimization, and deployment for SenseVoiceSmall-RKNN2-API.

## 🐳 Docker Overview

### Why Docker?

**Benefits:**
- **Consistency**: Same environment across development and production
- **Isolation**: No conflicts with system dependencies
- **Portability**: Easy deployment across different systems
- **Versioning**: Reproducible builds and deployments
- **Resource Management**: Controlled resource allocation

### Architecture

```
┌─────────────────────────────────────┐
│           Docker Host               │
│  ┌─────────────────────────────────┐ │
│  │      SenseVoice Container       │ │
│  │  ┌─────────────────────────────┐ │ │
│  │  │        Flask API            │ │ │
│  │  │  ┌─────────────────────────┐ │ │ │
│  │  │  │   SenseVoice Models     │ │ │ │
│  │  │  │   - Frontend            │ │ │ │
│  │  │  │   - Encoder             │ │ │ │
│  │  │  │   - VAD                 │ │ │ │
│  │  │  └─────────────────────────┘ │ │ │
│  │  └─────────────────────────────┘ │ │
│  └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

## 🔧 Dockerfile Configuration

### Base Dockerfile

```dockerfile
# Use ARM64 base image for RK3588 compatibility
FROM arm64v8/python:3.12-slim

# Set environment variables
ENV PYTHONUNBUFFERED=1
ENV DEBIAN_FRONTEND=noninteractive
ENV SPEECH_SCALE=0.5

# Install system dependencies
RUN apt-get update && apt-get install -y \
    libgomp1 \
    wget \
    curl \
    git \
    build-essential \
    ffmpeg \
    libasound2-dev \
    libsndfile1 \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /opt/sensevoice

# Copy requirements and install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create audio directory
RUN mkdir -p audio

# Expose port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

# Start application
CMD ["python3", "api/app.py"]
```

### Multi-stage Dockerfile (Optimized)

```dockerfile
# Build stage
FROM arm64v8/python:3.12-slim as builder

# Install build dependencies
RUN apt-get update && apt-get install -y \
    build-essential \
    git \
    && rm -rf /var/lib/apt/lists/*

# Create virtual environment
RUN python3 -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Production stage
FROM arm64v8/python:3.12-slim

# Install runtime dependencies
RUN apt-get update && apt-get install -y \
    libgomp1 \
    ffmpeg \
    libasound2-dev \
    libsndfile1 \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Copy virtual environment
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Set working directory
WORKDIR /opt/sensevoice

# Copy application code
COPY . .

# Create non-root user
RUN useradd -m -u 1000 sensevoice && \
    chown -R sensevoice:sensevoice /opt/sensevoice

USER sensevoice

# Expose port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

# Start application
CMD ["python3", "api/app.py"]
```

## 🚀 Docker Compose Configuration

### Basic Configuration

```yaml
# docker-compose.yml
version: '3.8'

services:
  sensevoice:
    build: .
    ports:
      - "8080:8080"
    volumes:
      - ./audio:/opt/sensevoice/audio
      - ./models:/opt/sensevoice/models
    environment:
      - SPEECH_SCALE=0.5
      - PYTHONUNBUFFERED=1
      - FLASK_DEBUG=false
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
```

### Production Configuration

```yaml
# docker-compose.prod.yml
version: '3.8'

services:
  sensevoice:
    build: .
    ports:
      - "8080:8080"
    volumes:
      - ./audio:/opt/sensevoice/audio:ro
      - ./models:/opt/sensevoice/models:ro
      - sensevoice_data:/opt/sensevoice/data
    environment:
      - SPEECH_SCALE=0.5
      - PYTHONUNBUFFERED=1
      - FLASK_DEBUG=false
      - PORT=8080
    restart: unless-stopped
    deploy:
      resources:
        limits:
          memory: 2G
          cpus: '2.0'
        reservations:
          memory: 1G
          cpus: '1.0'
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

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
      - '--storage.tsdb.retention.time=200h'
      - '--web.enable-lifecycle'

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards
      - ./monitoring/grafana/datasources:/etc/grafana/provisioning/datasources
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    depends_on:
      - prometheus

volumes:
  sensevoice_data:
  prometheus_data:
  grafana_data:
```

### Development Configuration

```yaml
# docker-compose.dev.yml
version: '3.8'

services:
  sensevoice:
    build: .
    ports:
      - "8080:8080"
    volumes:
      - ./audio:/opt/sensevoice/audio
      - ./models:/opt/sensevoice/models
      - .:/opt/sensevoice
    environment:
      - SPEECH_SCALE=0.5
      - PYTHONUNBUFFERED=1
      - FLASK_DEBUG=true
    restart: unless-stopped
    command: ["python3", "-m", "flask", "run", "--host=0.0.0.0", "--port=8080", "--reload"]

  # Development tools
  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  redis_data:
```

## 🔧 Environment Configuration

### Environment Variables

```bash
# .env
# Application settings
SPEECH_SCALE=0.5
PYTHONUNBUFFERED=1
FLASK_DEBUG=false
PORT=8080

# Model settings
MODEL_PATH=/opt/sensevoice/submodules/SenseVoiceSmall-RKNN2
DEVICE_ID=-1
INTRA_OP_NUM_THREADS=4

# API settings
MAX_FILE_SIZE=104857600  # 100MB
MAX_BATCH_SIZE=10
REQUEST_TIMEOUT=300

# Monitoring
ENABLE_METRICS=true
METRICS_PORT=8080
```

### Configuration Files

```yaml
# config/docker.yml
api:
  host: 0.0.0.0
  port: 8080
  debug: false
  workers: 4

model:
  path: /opt/sensevoice/submodules/SenseVoiceSmall-RKNN2
  device_id: -1
  speech_scale: 0.5
  intra_op_num_threads: 4

audio:
  max_file_size: 104857600
  supported_formats:
    - wav
    - flac
    - mp3
    - ogg

batch:
  max_size: 10
  timeout: 300

monitoring:
  enabled: true
  metrics_port: 8080
```

## 🚀 Deployment Strategies

### Single Container Deployment

```bash
# Build and run single container
docker build -t sensevoice-api .
docker run -d \
  --name sensevoice \
  -p 8080:8080 \
  -v $(pwd)/audio:/opt/sensevoice/audio \
  --restart unless-stopped \
  sensevoice-api
```

### Docker Compose Deployment

```bash
# Development
docker compose -f docker-compose.dev.yml up -d

# Production
docker compose -f docker-compose.prod.yml up -d

# With custom environment
docker compose --env-file .env.prod up -d
```

### Docker Swarm Deployment

```yaml
# docker-stack.yml
version: '3.8'

services:
  sensevoice:
    image: sensevoice-api:latest
    ports:
      - "8080:8080"
    volumes:
      - ./audio:/opt/sensevoice/audio:ro
    environment:
      - SPEECH_SCALE=0.5
    deploy:
      replicas: 2
      resources:
        limits:
          memory: 2G
          cpus: '2.0'
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
```

```bash
# Deploy to swarm
docker stack deploy -c docker-stack.yml sensevoice
```

## 🔧 Optimization

### Resource Limits

```yaml
# Resource optimization
deploy:
  resources:
    limits:
      memory: 2G        # Maximum memory usage
      cpus: '2.0'       # Maximum CPU usage
    reservations:
      memory: 1G        # Guaranteed memory
      cpus: '1.0'       # Guaranteed CPU
```

### Performance Tuning

```bash
# Docker daemon optimization
# /etc/docker/daemon.json
{
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "default-ulimits": {
    "nofile": {
      "Hard": 64000,
      "Name": "nofile",
      "Soft": 64000
    }
  }
}
```

### Network Optimization

```yaml
# Network configuration
networks:
  sensevoice_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16

services:
  sensevoice:
    networks:
      - sensevoice_network
```

## 📊 Monitoring

### Health Checks

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 60s
```

### Logging

```yaml
logging:
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "3"
```

### Prometheus Configuration

```yaml
# monitoring/prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'sensevoice'
    static_configs:
      - targets: ['sensevoice:8080']
    metrics_path: '/metrics'
    scrape_interval: 5s
```

## 🔧 Troubleshooting

### Common Issues

**1. Container won't start:**
```bash
# Check logs
docker logs sensevoice

# Check resource usage
docker stats sensevoice

# Check container status
docker ps -a
```

**2. Model loading issues:**
```bash
# Check model files
docker exec sensevoice ls -la /opt/sensevoice/submodules/SenseVoiceSmall-RKNN2/

# Check permissions
docker exec sensevoice chmod 644 /opt/sensevoice/submodules/SenseVoiceSmall-RKNN2/*.rknn
```

**3. Memory issues:**
```bash
# Check memory usage
docker stats sensevoice

# Increase memory limit
docker run -d --memory=4g --memory-swap=4g sensevoice-api
```

**4. Port conflicts:**
```bash
# Check port usage
netstat -tulpn | grep 8080

# Use different port
docker run -d -p 8081:8080 sensevoice-api
```

### Debug Commands

```bash
# Enter container
docker exec -it sensevoice bash

# Check processes
docker exec sensevoice ps aux

# Check environment
docker exec sensevoice env

# Check network
docker exec sensevoice netstat -tulpn
```

## 🔗 Related Documentation

- [Installation Guide](Installation-Guide) - Complete installation instructions
- [Performance Guide](Performance-Guide) - Performance optimization
- [Monitoring](Monitoring) - Metrics and monitoring setup
- [Deployment](Deployment) - Production deployment guidelines
- [Troubleshooting](Troubleshooting) - Common issues and solutions 