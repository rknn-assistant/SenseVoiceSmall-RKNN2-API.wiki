# Quick Start Guide

Get up and running with SenseVoiceSmall-RKNN2-API in minutes! This guide will walk you through the fastest way to get the API running and transcribing your first audio file.

## 🎯 Prerequisites

Before you begin, ensure you have:

- **Docker and Docker Compose** installed
- **RKNN2-compatible hardware** (RK3588 recommended)
- **Audio files** in WAV format (16kHz, 16-bit, mono preferred)
- **Git** with submodule support

## 🚀 5-Minute Setup

### Step 1: Clone the Repository

```bash
# Clone with submodules (important!)
git clone --recursive https://github.com/your-username/SenseVoiceSmall-RKNN2-API.git
cd SenseVoiceSmall-RKNN2-API
```

### Step 2: Build and Start

```bash
# Build the Docker image
docker compose build

# Start the service
docker compose up -d

# Check if it's running
docker compose ps
```

### Step 3: Test with Sample Audio

```bash
# Test the health endpoint
curl http://localhost:8080/health

# Test transcription with sample audio
curl -X POST http://localhost:8080/transcribe \
  -F "audio=@audio/test.wav" \
  -F "language=en"
```

## 🎵 Prepare Your Audio

### Audio Format Requirements

For best results, your audio should be:
- **Format**: WAV (recommended), FLAC, MP3, OGG
- **Sample Rate**: 16kHz (auto-converted if different)
- **Bit Depth**: 16-bit
- **Channels**: Mono (auto-converted if stereo)

### Convert Your Audio

```bash
# Convert any audio to optimal format
ffmpeg -i your_audio.mp3 \
  -f wav \
  -acodec pcm_s16le \
  -ac 1 \
  -ar 16000 \
  output.wav
```

## 🔧 Basic Usage

### Single File Transcription

```bash
# Basic transcription
curl -X POST http://localhost:8080/transcribe \
  -F "audio=@your_audio.wav"

# With language specification
curl -X POST http://localhost:8080/transcribe \
  -F "audio=@your_audio.wav" \
  -F "language=en"

# With emotion detection
curl -X POST http://localhost:8080/transcribe \
  -F "audio=@your_audio.wav" \
  -F "enable_emotion_detection=true"
```

### Batch Processing

```bash
# Process multiple files
curl -X POST http://localhost:8080/transcribe/batch \
  -F "audio_files=@file1.wav" \
  -F "audio_files=@file2.wav" \
  -F "language=en"
```

### Python Example

```python
import requests

# Single transcription
with open('audio.wav', 'rb') as f:
    response = requests.post('http://localhost:8080/transcribe', 
        files={'audio': f},
        data={'language': 'en', 'enable_emotion_detection': 'true'}
    )
    result = response.json()
    print(result['results'][0]['text'])
```

## 🌍 Supported Languages

The API supports multiple languages:

| Language | Code | Description |
|----------|------|-------------|
| `auto` | Automatic | Automatic language detection |
| `en` | English | English transcription |
| `zh` | Chinese | Chinese (Mandarin) |
| `ja` | Japanese | Japanese |
| `ko` | Korean | Korean |
| `yue` | Cantonese | Cantonese |

## 😊 Emotion Detection

The API can detect emotions in speech:

- **NEUTRAL** - Neutral or calm speech
- **SAD** - Sad, melancholic, or depressed
- **HAPPY** - Happy, joyful, or excited
- **ANGRY** - Angry, frustrated, or aggressive
- **FEAR** - Fearful, anxious, or scared
- **SURPRISE** - Surprised, shocked, or amazed

## 📊 API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | System health check |
| `/transcribe` | POST | Single audio transcription |
| `/transcribe/batch` | POST | Batch audio transcription |
| `/languages` | GET | Supported languages |
| `/config` | GET | API configuration |
| `/metrics` | GET | Prometheus metrics |

## 🔍 Check System Status

```bash
# Health check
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

## 🎯 Performance Expectations

- **Processing Speed**: ~10.8x real-time (RTF: 0.093)
- **Memory Usage**: ~1.1GB
- **Response Time**: <5 seconds for typical audio files
- **Concurrent Requests**: Up to 4 simultaneous transcriptions

## 🐛 Troubleshooting

### Common Issues

**1. Models not loading:**
```bash
# Check logs
docker compose logs sensevoice

# Restart service
docker compose restart sensevoice
```

**2. Audio format issues:**
```bash
# Convert audio to proper format
ffmpeg -i input.mp3 -f wav -acodec pcm_s16le -ac 1 -ar 16000 output.wav
```

**3. Memory issues:**
```bash
# Check available memory
free -h

# Reduce batch size if needed
# Use smaller audio files
```

**4. Port conflicts:**
```bash
# Check if port 8080 is in use
netstat -tulpn | grep 8080

# Change port in docker-compose.yml if needed
```

## 📈 Next Steps

Now that you have the basic setup working:

1. **Explore the API**: Try different endpoints and parameters
2. **Read the Documentation**: Check out the [API Reference](API-Reference)
3. **Optimize Performance**: See the [Performance Guide](Performance-Guide)
4. **Set up Monitoring**: Configure [Prometheus metrics](Monitoring)
5. **Deploy to Production**: Follow the [Deployment Guide](Deployment)

## 🔗 Related Documentation

- [API Reference](API-Reference) - Complete API documentation
- [Installation Guide](Installation-Guide) - Detailed installation
- [Performance Guide](Performance-Guide) - Optimization tips
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Model Features](Model-Features) - Feature descriptions

---

**Need Help?** Check out our [Troubleshooting Guide](Troubleshooting) or open an issue on GitHub! 