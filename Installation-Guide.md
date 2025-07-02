# Installation Guide

This guide covers all installation methods for SenseVoiceSmall-RKNN2-API, from Docker to bare metal installation.

## 🎯 System Requirements

### Hardware Requirements

**Minimum Requirements:**
- **CPU**: ARM64 processor (RK3588 recommended)
- **Memory**: 2GB RAM
- **Storage**: 1GB free space
- **Network**: Internet connection for initial setup

**Recommended Requirements:**
- **CPU**: RK3588 or compatible RKNN2 device
- **Memory**: 4GB+ RAM
- **Storage**: 2GB+ free space
- **GPU**: RKNN2 NPU for acceleration

### Software Requirements

**Operating System:**
- **Linux**: Ubuntu 20.04+, Debian 11+, or compatible
- **Architecture**: ARM64 (aarch64)
- **Kernel**: 5.4+ (for RKNN2 support)

**Dependencies:**
- **Docker**: 20.10+ (for containerized installation)
- **Docker Compose**: 2.0+ (for orchestration)
- **Python**: 3.8+ (for bare metal installation)
- **Git**: 2.20+ (with submodule support)

## 🐳 Docker Installation (Recommended)

### Prerequisites

```bash
# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Add user to docker group
sudo usermod -aG docker $USER
newgrp docker
```

### Installation Steps

```bash
# Clone repository with submodules
git clone --recursive https://github.com/your-username/SenseVoiceSmall-RKNN2-API.git
cd SenseVoiceSmall-RKNN2-API

# Build Docker image
docker compose build

# Start services
docker compose up -d

# Verify installation
docker compose ps
curl http://localhost:8080/health
```

### Configuration

**Environment Variables:**
```bash
# Create .env file
cat > .env << EOF
SPEECH_SCALE=0.5
PYTHONUNBUFFERED=1
FLASK_DEBUG=false
PORT=8080
EOF
```

**Docker Compose Configuration:**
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
    environment:
      - SPEECH_SCALE=0.5
    privileged: true
    devices:
      - /dev/dri:/dev/dri
```

## 🔧 Bare Metal Installation

### System Dependencies

```bash
# Update system
sudo apt-get update
sudo apt-get upgrade -y

# Install system dependencies
sudo apt-get install -y \
    python3 \
    python3-pip \
    python3-venv \
    git \
    wget \
    curl \
    build-essential \
    ffmpeg \
    libasound2-dev \
    libsndfile1 \
    libgomp1

# Install RKNN2 drivers (if using RK3588)
sudo apt-get install -y rknn-toolkit2
```

### Python Environment Setup

```bash
# Create virtual environment
python3 -m venv sensevoice_env
source sensevoice_env/bin/activate

# Upgrade pip
pip install --upgrade pip

# Install Python dependencies
pip install -r requirements.txt
```

### Model Setup

```bash
# Clone repository with submodules
git clone --recursive https://github.com/your-username/SenseVoiceSmall-RKNN2-API.git
cd SenseVoiceSmall-RKNN2-API

# Verify submodules
git submodule update --init --recursive

# Check model files
ls -la submodules/SenseVoiceSmall-RKNN2/
```

### API Setup

```bash
# Set up environment
export PYTHONPATH="${PYTHONPATH}:$(pwd)"
export SPEECH_SCALE=0.5

# Test installation
python3 submodules/SenseVoiceSmall-RKNN2/sensevoice_rknn.py --audio_file audio/test.wav

# Start API server
python3 api/app.py
```

## 🔧 RKNN2 Setup

### Driver Installation

```bash
# Install RKNN2 drivers
sudo apt-get update
sudo apt-get install -y rknn-toolkit2

# Verify installation
python3 -c "import rknnlite; print('RKNN2 installed successfully')"
```

### Device Permissions

```bash
# Add user to video group
sudo usermod -aG video $USER

# Set device permissions
sudo chmod 666 /dev/dri/card0
sudo chmod 666 /dev/dri/renderD128

# Verify device access
ls -la /dev/dri/
```

### Model Optimization

```bash
# Convert models to RKNN format (if needed)
cd submodules/SenseVoiceSmall-RKNN2
python3 convert_rknn.py

# Verify model files
ls -la *.rknn
```

## 🔧 Development Installation

### Prerequisites

```bash
# Install development tools
sudo apt-get install -y \
    python3-dev \
    build-essential \
    git \
    curl \
    wget

# Install Python development dependencies
pip install -r requirements-dev.txt
```

### Development Setup

```bash
# Clone repository
git clone --recursive https://github.com/your-username/SenseVoiceSmall-RKNN2-API.git
cd SenseVoiceSmall-RKNN2-API

# Install in development mode
pip install -e .

# Set up pre-commit hooks
pre-commit install
```

### Testing Setup

```bash
# Install test dependencies
pip install pytest pytest-cov pytest-mock

# Run tests
python3 -m pytest tests/ -v

# Run with coverage
python3 -m pytest tests/ --cov=api --cov-report=html
```

## 🔧 Production Installation

### System Optimization

```bash
# Optimize system for production
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
echo 'vm.dirty_ratio=15' | sudo tee -a /etc/sysctl.conf
echo 'vm.dirty_background_ratio=5' | sudo tee -a /etc/sysctl.conf

# Apply changes
sudo sysctl -p
```

### Service Setup

```bash
# Create systemd service
sudo tee /etc/systemd/system/sensevoice.service << EOF
[Unit]
Description=SenseVoice API
After=network.target

[Service]
Type=simple
User=sensevoice
WorkingDirectory=/opt/sensevoice
Environment=PATH=/opt/sensevoice/venv/bin
ExecStart=/opt/sensevoice/venv/bin/python api/app.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

# Enable and start service
sudo systemctl enable sensevoice
sudo systemctl start sensevoice
```

### Monitoring Setup

```bash
# Install monitoring tools
sudo apt-get install -y prometheus node-exporter

# Configure Prometheus
sudo tee /etc/prometheus/prometheus.yml << EOF
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'sensevoice'
    static_configs:
      - targets: ['localhost:8080']
    metrics_path: '/metrics'
EOF

# Start monitoring
sudo systemctl enable prometheus
sudo systemctl start prometheus
```

## 🔧 Verification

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

### Performance Test

```bash
# Test transcription performance
time curl -X POST http://localhost:8080/transcribe \
  -F "audio=@audio/test.wav" \
  -F "language=en"

# Expected performance:
# - Processing time: <5 seconds
# - Memory usage: ~1.1GB
# - Real-time factor: ~0.093
```

### Load Test

```bash
# Install Apache Bench
sudo apt-get install -y apache2-utils

# Test health endpoint
ab -n 100 -c 10 http://localhost:8080/health

# Test transcription endpoint
ab -n 10 -c 2 -p post_data.txt -T multipart/form-data \
  http://localhost:8080/transcribe
```

## 🔧 Troubleshooting

### Common Issues

**1. Model Loading Failures:**
```bash
# Check model files
ls -la submodules/SenseVoiceSmall-RKNN2/

# Verify submodules
git submodule update --init --recursive

# Check permissions
chmod 644 submodules/SenseVoiceSmall-RKNN2/*.rknn
```

**2. RKNN2 Driver Issues:**
```bash
# Check driver installation
python3 -c "import rknnlite; print('RKNN2 OK')"

# Check device access
ls -la /dev/dri/

# Fix permissions
sudo chmod 666 /dev/dri/card0
sudo chmod 666 /dev/dri/renderD128
```

**3. Memory Issues:**
```bash
# Check available memory
free -h

# Optimize memory usage
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

**4. Audio Format Issues:**
```bash
# Convert audio to proper format
ffmpeg -i input.mp3 -f wav -acodec pcm_s16le -ac 1 -ar 16000 output.wav

# Verify audio format
ffprobe output.wav
```

## 🔗 Related Documentation

- [Quick Start Guide](Quick-Start-Guide) - Get up and running quickly
- [Docker Setup](Docker-Setup) - Docker configuration details
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Performance Guide](Performance-Guide) - Optimization tips
- [Deployment](Deployment) - Production deployment guidelines 