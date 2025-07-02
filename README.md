# SenseVoiceSmall-RKNN2-API Documentation

Welcome to the comprehensive documentation for the SenseVoiceSmall-RKNN2-API project. This project provides a Docker containerized speech-to-text model with RKNN2 acceleration and a REST API interface.

## 📚 Documentation Index

### 🚀 Getting Started
- **[Quick Start Guide](Quick-Start-Guide.md)** - Get up and running in minutes
- **[Installation Guide](Installation-Guide.md)** - Detailed installation instructions
- **[Docker Setup](Docker-Setup.md)** - Docker and Docker Compose configuration

### 🔧 Core Features
- **[API Reference](api-reference.md)** - Complete REST API documentation
- **[Model Features](model-features.md)** - Speech recognition, emotion detection, language identification
- **[Performance Guide](performance.md)** - Performance metrics and optimization

### 🛠️ Development & Testing
- **[Development Guide](Development-Guide.md)** - Setting up development environment
- **[Testing Guide](testing.md)** - Running tests and test coverage
- **[Architecture](Architecture.md)** - System architecture and design decisions

### 📊 Monitoring & Operations
- **[Monitoring](Monitoring.md)** - Prometheus metrics and health checks
- **[Deployment](Deployment.md)** - Production deployment guidelines
- **[Production Checklist](Production-Checklist.md)** - Deployment validation checklist
- **[Troubleshooting](Troubleshooting.md)** - Common issues and solutions

### 🔗 Project Structure
- **[Project Structure](Project-Structure.md)** - Codebase organization
- **[Submodules](Submodules.md)** - Git submodule management
- **[Contributing](Contributing.md)** - How to contribute to the project

## 🎯 Quick Overview

### What is SenseVoiceSmall-RKNN2-API?

SenseVoiceSmall-RKNN2-API is a high-performance speech-to-text solution that provides:

- **Multi-language Speech Recognition** (Chinese, English, Japanese, Korean, Cantonese)
- **Real-time Processing** (~10.8x faster than real-time on RK3588)
- **Emotion Detection** (NEUTRAL, SAD, HAPPY, ANGRY, FEAR, SURPRISE)
- **Language Identification** (Automatic language detection)
- **REST API Interface** (Easy integration)
- **Docker Containerization** (Simple deployment)
- **RKNN2 Acceleration** (Optimized for RK3588 hardware)

### Key Performance Metrics

- **Processing Speed**: 10.8x real-time (RTF: 0.093)
- **Memory Usage**: ~1.1GB
- **Latency**: Extremely low inference delay
- **Supported Formats**: WAV, FLAC, MP3, OGG
- **Max File Size**: 100MB
- **Batch Processing**: Up to 10 files simultaneously

### Quick Start

```bash
# Clone with submodules
git clone --recursive <repository-url>
cd SenseVoiceSmall-RKNN2-API

# Build and run with Docker Compose
docker compose build
docker compose up -d

# Test transcription
curl -X POST http://localhost:8080/transcribe \
  -F "audio=@audio/test.wav" \
  -F "language=en"
```

## 📈 Recent Updates

### Latest Features Added
- ✅ **REST API with Flask** - Complete HTTP interface
- ✅ **Prometheus Metrics** - Performance monitoring
- ✅ **Batch Processing** - Multiple file transcription
- ✅ **Comprehensive Testing** - Unit and integration tests
- ✅ **Docker Optimization** - Production-ready containers
- ✅ **Health Checks** - System monitoring endpoints

### Performance Improvements
- **Real-time Factor**: 0.093 (9.3% of real-time)
- **Processing Speed**: 10.8x faster than real-time
- **Memory Efficiency**: Optimized model loading
- **Concurrent Processing**: Thread pool for batch operations

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](Contributing.md) for details on how to:

- Report bugs
- Request features
- Submit pull requests
- Improve documentation

## 📄 License

This project is licensed under the AGPL-3.0 License - see the [LICENSE](../LICENSE) file for details.

## 🆘 Support

- **Issues**: [GitHub Issues](https://github.com/your-repo/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-repo/discussions)
- **Documentation**: This documentation site
- **Wiki**: [GitHub Wiki](https://github.com/your-repo/wiki) (if enabled)

---

**Last Updated**: July 2, 2025  
**Version**: 1.0.0  
**Maintainer**: [Your Name/Organization] 