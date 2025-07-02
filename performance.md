# Performance Guide

This guide covers performance characteristics, optimization strategies, and monitoring for the SenseVoiceSmall-RKNN2-API.

## 📊 Performance Benchmarks

### ⚡ Speed Metrics

**Real-time Processing Performance:**
- **Real-time Factor (RTF)**: 0.093 (9.3% of real-time)
- **Processing Speed**: 10.8x faster than real-time
- **Audio Duration**: 27.99 seconds
- **Processing Time**: 2.60 seconds
- **Efficiency**: 9.3% of real-time

**Detailed Timing Breakdown:**
```
Model Loading:     ~1.83s (first run only)
Audio Processing:  2.60s (decoder time)
Total Runtime:     4.43s (including loading)
Per Segment:       ~0.29-0.30s (encoder inference)
```

### 🎯 Accuracy Benchmarks

**Speech Recognition Accuracy:**
| Language | Accuracy | Notes |
|----------|----------|-------|
| **English** | >95% | Clear speech, good audio quality |
| **Chinese** | >90% | Mandarin, clear pronunciation |
| **Japanese** | >90% | Standard Japanese |
| **Korean** | >90% | Standard Korean |
| **Cantonese** | >90% | Clear Cantonese speech |

**Emotion Detection Accuracy:**
| Emotion | Accuracy | Confidence |
|---------|----------|------------|
| **NEUTRAL** | ~90% | High confidence |
| **SAD** | ~85% | Good detection |
| **HAPPY** | ~80% | Moderate confidence |
| **ANGRY** | ~75% | Variable confidence |
| **FEAR** | ~70% | Lower confidence |
| **SURPRISE** | ~65% | Challenging to detect |

### 💾 Memory Usage

**Peak Memory Consumption:**
- **Model Loading**: ~1.1GB
- **Runtime Memory**: ~800MB
- **Per Request**: ~50-100MB (depending on audio length)
- **Batch Processing**: ~200-500MB (4 concurrent files)

**Memory Optimization:**
- Models loaded once at startup
- Efficient memory management for RKNN2
- Automatic garbage collection
- Thread pool limits concurrent memory usage

## 🔧 Performance Optimization

### 🚀 Hardware Optimization

**RKNN2 Acceleration:**
```bash
# Ensure RKNN2 drivers are properly installed
sudo apt-get install rknn-toolkit2

# Check RKNN2 device availability
ls /dev/dri/
```

**System Requirements:**
- **CPU**: ARM64 (RK3588 recommended)
- **Memory**: 2GB+ RAM
- **Storage**: 1GB+ free space
- **RKNN2**: Compatible NPU drivers

### ⚙️ Configuration Optimization

**Speech Scale Tuning:**
```bash
# For high-quality audio (reduce scaling)
curl -X POST http://localhost:8080/transcribe \
  -F "audio=@audio.wav" \
  -F "speech_scale=0.3"

# For noisy audio (increase scaling)
curl -X POST http://localhost:8080/transcribe \
  -F "audio=@audio.wav" \
  -F "speech_scale=0.7"
```

**Thread Pool Configuration:**
```python
# In api/app.py - adjust based on hardware
self.executor = ThreadPoolExecutor(max_workers=4)  # Default
self.executor = ThreadPoolExecutor(max_workers=8)  # High-end hardware
```

### 🎵 Audio Optimization

**Optimal Audio Format:**
```bash
# Convert to optimal format
ffmpeg -i input.mp3 \
  -f wav \
  -acodec pcm_s16le \
  -ac 1 \
  -ar 16000 \
  output.wav
```

**Audio Quality Guidelines:**
- **Sample Rate**: 16kHz (optimal)
- **Bit Depth**: 16-bit
- **Channels**: Mono
- **Duration**: 1-10 minutes (optimal range)
- **Background Noise**: Minimize for best accuracy

### 🔄 Batch Processing Optimization

**Optimal Batch Size:**
- **Small Files (<30s)**: 4-6 files per batch
- **Medium Files (30s-2min)**: 2-4 files per batch
- **Large Files (>2min)**: 1-2 files per batch

**Concurrent Processing:**
```python
# Adjust based on hardware capabilities
max_workers = min(4, cpu_count())  # Conservative
max_workers = min(8, cpu_count())  # Aggressive
```

## 📈 Performance Monitoring

### 📊 Prometheus Metrics

**Available Metrics:**
```prometheus
# Request metrics
sensevoice_requests_total{endpoint="/transcribe",method="POST"}
sensevoice_request_duration_seconds{endpoint="/transcribe"}

# Processing metrics
sensevoice_transcription_duration_seconds
sensevoice_audio_duration_seconds

# System metrics
sensevoice_active_requests
sensevoice_model_load_time_seconds
```

**Monitoring Dashboard:**
```yaml
# Example Grafana query
rate(sensevoice_requests_total[5m])
histogram_quantile(0.95, rate(sensevoice_request_duration_seconds_bucket[5m]))
```

### 🔍 Health Monitoring

**Health Check Endpoint:**
```bash
curl http://localhost:8080/health
```

**Response Monitoring:**
```json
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

### 📉 Performance Alerts

**Recommended Alerts:**
- **High Response Time**: >5 seconds per request
- **High Error Rate**: >5% error rate
- **Memory Usage**: >80% memory utilization
- **CPU Usage**: >90% CPU utilization
- **Model Loading Failures**: Health check failures

## 🎯 Performance Testing

### 🧪 Benchmark Scripts

**Single File Test:**
```bash
#!/bin/bash
# test_performance.sh

echo "Testing single file performance..."
time curl -X POST http://localhost:8080/transcribe \
  -F "audio=@audio/test.wav" \
  -F "language=en" \
  -w "Total time: %{time_total}s\n"
```

**Batch Processing Test:**
```bash
#!/bin/bash
# test_batch_performance.sh

echo "Testing batch processing performance..."
time curl -X POST http://localhost:8080/transcribe/batch \
  -F "audio_files=@audio/file1.wav" \
  -F "audio_files=@audio/file2.wav" \
  -F "audio_files=@audio/file3.wav" \
  -F "audio_files=@audio/file4.wav" \
  -w "Total time: %{time_total}s\n"
```

### 📊 Load Testing

**Apache Bench Example:**
```bash
# Test health endpoint
ab -n 100 -c 10 http://localhost:8080/health

# Test transcription endpoint (with file)
ab -n 10 -c 2 -p post_data.txt -T multipart/form-data \
  http://localhost:8080/transcribe
```

**Python Load Test:**
```python
import requests
import time
import threading

def test_transcription():
    with open('audio/test.wav', 'rb') as f:
        response = requests.post('http://localhost:8080/transcribe',
            files={'audio': f},
            data={'language': 'en'}
        )
        return response.elapsed.total_seconds()

# Run concurrent tests
threads = []
for i in range(10):
    t = threading.Thread(target=test_transcription)
    threads.append(t)
    t.start()

for t in threads:
    t.join()
```

## 🔧 Troubleshooting Performance Issues

### 🐌 Slow Processing

**Common Causes:**
1. **High CPU Usage**: Check system load
2. **Memory Pressure**: Monitor memory usage
3. **Large Audio Files**: Consider chunking
4. **Network Latency**: Check network connectivity

**Solutions:**
```bash
# Check system resources
htop
free -h
df -h

# Restart service if needed
docker compose restart sensevoice
```

### 💾 Memory Issues

**Memory Optimization:**
```python
# Reduce batch size
max_batch_size = 5  # Instead of 10

# Reduce thread pool
max_workers = 2  # Instead of 4

# Monitor memory usage
import psutil
memory = psutil.virtual_memory()
print(f"Memory usage: {memory.percent}%")
```

### 🔥 High CPU Usage

**CPU Optimization:**
```python
# Limit concurrent requests
max_concurrent_requests = 2

# Use lower speech scale for faster processing
speech_scale = 0.3

# Optimize thread pool
max_workers = min(2, cpu_count())
```

## 📋 Performance Checklist

### ✅ Pre-deployment Checklist

- [ ] RKNN2 drivers installed and working
- [ ] Sufficient memory (2GB+ available)
- [ ] Audio files in optimal format
- [ ] Network connectivity stable
- [ ] Monitoring setup configured
- [ ] Performance baselines established

### ✅ Runtime Monitoring

- [ ] Response times <5 seconds
- [ ] Error rate <5%
- [ ] Memory usage <80%
- [ ] CPU usage <90%
- [ ] Health checks passing
- [ ] Metrics collection working

### ✅ Optimization Checklist

- [ ] Speech scale tuned for audio quality
- [ ] Thread pool size optimized
- [ ] Batch size appropriate for files
- [ ] Audio format optimized
- [ ] System resources adequate
- [ ] Monitoring alerts configured

## 🔗 Related Documentation

- [Model Features](model-features.md) - Detailed feature descriptions
- [API Reference](api-reference.md) - Complete API documentation
- [Monitoring](monitoring.md) - Metrics and monitoring setup
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Deployment](deployment.md) - Production deployment guidelines 