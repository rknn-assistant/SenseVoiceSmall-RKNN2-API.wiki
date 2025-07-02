# Troubleshooting Guide

This guide covers common issues, error messages, and solutions for SenseVoiceSmall-RKNN2-API.

## 🔍 Quick Diagnosis

### Health Check

```bash
# Check API health
curl http://localhost:8080/health

# Expected response:
{
  "status": "healthy",
  "models_loaded": ["frontend", "model", "vad"],
  "system": {
    "cpu_percent": 15.2,
    "memory_percent": 45.8,
    "memory_available_gb": 2.1
  }
}
```

### System Status

```bash
# Check system resources
free -h
df -h
top -n 1

# Check Docker status (if using Docker)
docker ps
docker stats

# Check logs
docker logs sensevoice-api
```

## 🚨 Common Issues

### 1. Model Loading Failures

**Symptoms:**
- API returns 500 error on startup
- "Model not found" errors
- RKNN2 initialization failures

**Diagnosis:**
```bash
# Check model files
ls -la submodules/SenseVoiceSmall-RKNN2/

# Verify submodules
git submodule status
git submodule update --init --recursive

# Check file permissions
ls -la submodules/SenseVoiceSmall-RKNN2/*.rknn
```

**Solutions:**

**Missing Model Files:**
```bash
# Reinitialize submodules
git submodule update --init --recursive

# Manual download (if submodule fails)
cd submodules
rm -rf SenseVoiceSmall-RKNN2
git clone https://github.com/original-repo/SenseVoiceSmall-RKNN2.git
cd ..
```

**Permission Issues:**
```bash
# Fix permissions
chmod 644 submodules/SenseVoiceSmall-RKNN2/*.rknn
chmod 755 submodules/SenseVoiceSmall-RKNN2/

# Docker permissions
docker exec sensevoice-api chmod 644 /opt/sensevoice/submodules/SenseVoiceSmall-RKNN2/*.rknn
```

**RKNN2 Driver Issues:**
```bash
# Check RKNN2 installation
python3 -c "import rknnlite; print('RKNN2 OK')"

# Install RKNN2 drivers
sudo apt-get update
sudo apt-get install -y rknn-toolkit2

# Check device access
ls -la /dev/dri/
sudo chmod 666 /dev/dri/card0
sudo chmod 666 /dev/dri/renderD128
```

### 2. Memory Issues

**Symptoms:**
- "Out of memory" errors
- Slow performance
- Container crashes

**Diagnosis:**
```bash
# Check memory usage
free -h
docker stats sensevoice-api

# Check memory limits
docker inspect sensevoice-api | grep -i memory
```

**Solutions:**

**Increase Memory Limits:**
```bash
# Docker run with more memory
docker run -d \
  --name sensevoice-api \
  --memory=4g \
  --memory-swap=4g \
  -p 8080:8080 \
  sensevoice-api

# Docker Compose
# docker-compose.yml
services:
  sensevoice:
    deploy:
      resources:
        limits:
          memory: 4G
        reservations:
          memory: 2G
```

**Optimize Memory Usage:**
```bash
# System optimization
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
echo 'vm.dirty_ratio=15' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

# Reduce batch size
export MAX_BATCH_SIZE=5
```

### 3. Audio Format Issues

**Symptoms:**
- "Unsupported audio format" errors
- Transcription failures
- Poor audio quality

**Diagnosis:**
```bash
# Check audio file format
ffprobe audio/test.wav

# Expected output:
# Duration: 00:00:27.00, start: 0.000000, bitrate: 256 kb/s
# Stream #0:0: Audio: pcm_s16le, 16000 Hz, mono, s16, 256 kb/s
```

**Solutions:**

**Convert Audio Format:**
```bash
# Convert to proper format
ffmpeg -i input.mp3 \
  -f wav \
  -acodec pcm_s16le \
  -ac 1 \
  -ar 16000 \
  output.wav

# Batch conversion
for file in *.mp3; do
  ffmpeg -i "$file" \
    -f wav \
    -acodec pcm_s16le \
    -ac 1 \
    -ar 16000 \
    "${file%.mp3}.wav"
done
```

**Audio Quality Issues:**
```bash
# Improve audio quality
ffmpeg -i input.wav \
  -af "highpass=f=200,lowpass=f=3000" \
  -f wav \
  -acodec pcm_s16le \
  -ac 1 \
  -ar 16000 \
  output.wav
```

### 4. Network and Port Issues

**Symptoms:**
- "Connection refused" errors
- API not accessible
- Port conflicts

**Diagnosis:**
```bash
# Check port usage
netstat -tulpn | grep 8080
lsof -i :8080

# Check Docker networking
docker network ls
docker inspect sensevoice-api | grep -i network
```

**Solutions:**

**Port Conflicts:**
```bash
# Kill process using port
sudo fuser -k 8080/tcp

# Use different port
docker run -d -p 8081:8080 sensevoice-api

# Update Docker Compose
# docker-compose.yml
services:
  sensevoice:
    ports:
      - "8081:8080"
```

**Network Issues:**
```bash
# Check Docker network
docker network create sensevoice-network

# Run with custom network
docker run -d \
  --network sensevoice-network \
  --name sensevoice-api \
  -p 8080:8080 \
  sensevoice-api
```

### 5. Performance Issues

**Symptoms:**
- Slow transcription
- High CPU usage
- Long response times

**Diagnosis:**
```bash
# Check performance metrics
curl http://localhost:8080/metrics | grep transcription

# Monitor system resources
htop
iotop
```

**Solutions:**

**Optimize Model Configuration:**
```bash
# Reduce speech scale for faster processing
export SPEECH_SCALE=0.3

# Increase thread count
export INTRA_OP_NUM_THREADS=8

# Use RKNN2 acceleration
export DEVICE_ID=0
```

**System Optimization:**
```bash
# CPU governor
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# I/O scheduler
echo deadline | sudo tee /sys/block/sda/queue/scheduler

# Disable swap
sudo swapoff -a
```

## 🔧 Error Messages

### Common Error Messages

**1. "ModuleNotFoundError: No module named 'rknnlite'":**
```bash
# Solution: Install RKNN2 toolkit
sudo apt-get update
sudo apt-get install -y rknn-toolkit2
```

**2. "RuntimeError: RKNN model load failed":**
```bash
# Solution: Check model files and permissions
ls -la submodules/SenseVoiceSmall-RKNN2/*.rknn
chmod 644 submodules/SenseVoiceSmall-RKNN2/*.rknn
```

**3. "ValueError: Audio file format not supported":**
```bash
# Solution: Convert audio format
ffmpeg -i input.mp3 -f wav -acodec pcm_s16le -ac 1 -ar 16000 output.wav
```

**4. "MemoryError: Unable to allocate array":**
```bash
# Solution: Increase memory or reduce batch size
export MAX_BATCH_SIZE=1
docker run --memory=4g sensevoice-api
```

**5. "ConnectionError: Connection refused":**
```bash
# Solution: Check if service is running
docker ps
curl http://localhost:8080/health
```

### Debug Mode

**Enable Debug Logging:**
```bash
# Set debug environment
export FLASK_DEBUG=1
export LOG_LEVEL=DEBUG

# Run with debug
python3 api/app.py
```

**Docker Debug:**
```bash
# Run container in debug mode
docker run -it \
  --env FLASK_DEBUG=1 \
  --env LOG_LEVEL=DEBUG \
  -p 8080:8080 \
  sensevoice-api bash

# Check logs
docker logs -f sensevoice-api
```

## 🔧 Recovery Procedures

### Service Recovery

**Restart Service:**
```bash
# Docker restart
docker restart sensevoice-api

# Docker Compose restart
docker compose restart

# System service restart
sudo systemctl restart sensevoice
```

**Clean Restart:**
```bash
# Stop and remove container
docker stop sensevoice-api
docker rm sensevoice-api

# Rebuild and start
docker compose down
docker compose build --no-cache
docker compose up -d
```

### Data Recovery

**Backup Configuration:**
```bash
# Backup important files
cp docker-compose.yml docker-compose.yml.backup
cp .env .env.backup
cp -r submodules submodules.backup
```

**Restore Configuration:**
```bash
# Restore from backup
cp docker-compose.yml.backup docker-compose.yml
cp .env.backup .env
rm -rf submodules
cp -r submodules.backup submodules
```

## 🔧 Performance Troubleshooting

### Slow Transcription

**Diagnosis:**
```bash
# Check processing time
time curl -X POST http://localhost:8080/transcribe \
  -F "audio=@audio/test.wav"

# Monitor system resources
htop
free -h
```

**Solutions:**
```bash
# Optimize model parameters
export SPEECH_SCALE=0.3
export INTRA_OP_NUM_THREADS=8

# Use hardware acceleration
export DEVICE_ID=0

# Reduce audio quality for speed
ffmpeg -i input.wav -ar 8000 -ac 1 output.wav
```

### High Memory Usage

**Diagnosis:**
```bash
# Check memory usage
docker stats sensevoice-api
free -h

# Check memory leaks
docker exec sensevoice-api ps aux --sort=-%mem
```

**Solutions:**
```bash
# Increase memory limits
docker run --memory=4g --memory-swap=4g sensevoice-api

# Optimize memory usage
export MAX_BATCH_SIZE=1
export ENABLE_CACHE=false
```

## 🔧 Monitoring and Alerts

### Health Monitoring

**Setup Monitoring:**
```bash
# Prometheus configuration
# prometheus.yml
scrape_configs:
  - job_name: 'sensevoice'
    static_configs:
      - targets: ['localhost:8080']
    metrics_path: '/metrics'
    scrape_interval: 5s
```

**Alert Rules:**
```yaml
# alert.rules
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
```

### Log Analysis

**Log Parsing:**
```bash
# Parse error logs
docker logs sensevoice-api | grep ERROR

# Monitor specific errors
docker logs -f sensevoice-api | grep -E "(ERROR|CRITICAL)"

# Log analysis script
#!/bin/bash
# analyze_logs.sh
docker logs sensevoice-api | \
  grep -E "(ERROR|WARNING)" | \
  awk '{print $1, $2, $3, $NF}' | \
  sort | uniq -c | sort -nr
```

## 🔗 Related Documentation

- [Installation Guide](Installation-Guide) - Installation troubleshooting
- [Performance Guide](Performance-Guide) - Performance optimization
- [API Reference](API-Reference) - API error codes
- [Docker Setup](Docker-Setup) - Docker troubleshooting
- [Development Guide](Development-Guide) - Debugging tools 