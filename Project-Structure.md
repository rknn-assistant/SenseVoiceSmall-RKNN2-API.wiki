# Project Structure Guide

This guide explains the organization and structure of the SenseVoiceSmall-RKNN2-API codebase.

## 📁 Root Directory Structure

```
SenseVoiceSmall-RKNN2-API/
├── api/                          # Main API application
├── tests/                        # Test suite
├── submodules/                   # Git submodules
├── docs/                         # Documentation
├── scripts/                      # Utility scripts
├── audio/                        # Sample audio files
├── models/                       # Model files (if any)
├── monitoring/                   # Monitoring configuration
├── nginx/                        # Nginx configuration
├── .env                          # Environment variables
├── .env.example                  # Environment variables template
├── .gitignore                    # Git ignore rules
├── .gitmodules                   # Git submodules configuration
├── Dockerfile                    # Docker configuration
├── docker-compose.yml            # Docker Compose configuration
├── docker-compose.prod.yml       # Production Docker Compose
├── docker-compose.dev.yml        # Development Docker Compose
├── requirements.txt              # Python dependencies
├── requirements-dev.txt          # Development dependencies
├── run_tests.py                  # Test runner script
├── README.md                     # Project overview
└── LICENSE                       # License file
```

## 🔧 Core Application Structure

### API Module (`api/`)

```
api/
├── __init__.py                   # Package initialization
├── app.py                       # Main Flask application
├── config.py                    # Configuration management
├── metrics.py                   # Prometheus metrics
├── health.py                    # Health check endpoints
├── auth.py                      # Authentication and authorization
├── validation.py                # Input validation
├── transcription_service.py     # Core transcription logic
├── audio_processor.py           # Audio processing utilities
├── model_manager.py             # Model management
├── result_processor.py          # Result post-processing
├── error_handlers.py            # Error handling
├── middleware.py                # Custom middleware
├── utils.py                     # Utility functions
└── logging_config.py            # Logging configuration
```

**Key Files:**

**`app.py`** - Main Flask application
```python
# Main application entry point
# Route definitions
# Middleware setup
# Error handlers
# Application configuration
```

**`config.py`** - Configuration management
```python
# Environment-based configuration
# Configuration validation
# Default settings
# Feature flags
```

**`metrics.py`** - Prometheus metrics
```python
# Metrics definitions
# Metrics collection
# Custom metrics
# Metrics endpoints
```

**`transcription_service.py`** - Core business logic
```python
# Audio transcription orchestration
# Model interaction
# Result processing
# Error handling
```

### Test Suite (`tests/`)

```
tests/
├── __init__.py                   # Test package initialization
├── test_api.py                   # API endpoint tests
├── test_transcription.py         # Transcription service tests
├── test_models.py                # Model tests
├── test_validation.py            # Validation tests
├── test_metrics.py               # Metrics tests
├── test_performance.py           # Performance tests
├── test_integration.py           # Integration tests
├── test_docker.py                # Docker tests
├── conftest.py                   # Pytest configuration
├── fixtures/                     # Test fixtures
│   ├── audio/                    # Test audio files
│   ├── models/                   # Test model files
│   └── config/                   # Test configuration
└── mocks/                        # Mock objects
    ├── mock_models.py            # Model mocks
    └── mock_services.py          # Service mocks
```

**Key Test Files:**

**`test_api.py`** - API endpoint testing
```python
# Health check tests
# Transcription endpoint tests
# Error handling tests
# Authentication tests
```

**`test_transcription.py`** - Core logic testing
```python
# Transcription service tests
# Audio processing tests
# Model interaction tests
# Result processing tests
```

**`test_performance.py`** - Performance testing
```python
# Response time tests
# Memory usage tests
# Load testing
# Benchmarking
```

## 🔗 Submodules Structure (`submodules/`)

```
submodules/
└── SenseVoiceSmall-RKNN2/        # Original model repository
    ├── sensevoice_rknn.py        # Main model interface
    ├── convert_rknn.py           # Model conversion utilities
    ├── sense-voice-frontend.rknn # Frontend model (RKNN format)
    ├── sense-voice-encoder.rknn  # Encoder model (RKNN format)
    ├── sense-voice-vad.rknn      # VAD model (RKNN format)
    ├── requirements.txt          # Model dependencies
    ├── README.md                 # Model documentation
    └── examples/                 # Usage examples
        ├── transcribe_example.py
        └── batch_example.py
```

**Key Submodule Files:**

**`sensevoice_rknn.py`** - Model interface
```python
# RKNN model loading
# Inference execution
# Model configuration
# Error handling
```

**`convert_rknn.py`** - Model conversion
```python
# Model format conversion
# RKNN optimization
# Model validation
# Conversion utilities
```

## 📚 Documentation Structure (`docs/`)

```
docs/
├── wiki/                         # GitHub wiki documentation
│   ├── README.md                 # Documentation index
│   ├── Quick-Start-Guide.md      # Quick start guide
│   ├── Installation-Guide.md     # Installation instructions
│   ├── Docker-Setup.md           # Docker configuration
│   ├── api-reference.md          # API documentation
│   ├── model-features.md         # Model features
│   ├── performance.md            # Performance guide
│   ├── Development-Guide.md      # Development setup
│   ├── testing.md                # Testing guide
│   ├── Deployment.md             # Deployment guide
│   ├── Troubleshooting.md        # Troubleshooting
│   ├── Contributing.md           # Contribution guidelines
│   ├── Security-Guide.md         # Security guide
│   ├── Architecture.md           # System architecture
│   ├── Monitoring.md             # Monitoring setup
│   └── Project-Structure.md      # This file
├── api/                          # API documentation
│   ├── openapi.yaml              # OpenAPI specification
│   └── postman_collection.json   # Postman collection
└── diagrams/                     # Architecture diagrams
    ├── system-architecture.png
    ├── data-flow.png
    └── deployment-diagram.png
```

## 🛠️ Scripts Structure (`scripts/`)

```
scripts/
├── setup.sh                      # Initial setup script
├── dev-setup.sh                  # Development environment setup
├── run-dev.sh                    # Development server runner
├── test-runner.sh                # Test execution script
├── build.sh                      # Build script
├── deploy.sh                     # Deployment script
├── backup.sh                     # Backup script
├── restore.sh                    # Restore script
├── health-check.sh               # Health check script
├── setup-monitoring.sh           # Monitoring setup
├── performance-test.sh           # Performance testing
├── security-scan.sh              # Security scanning
└── cleanup.sh                    # Cleanup script
```

**Key Scripts:**

**`setup.sh`** - Initial project setup
```bash
# Clone repository with submodules
# Install dependencies
# Set up environment
# Run initial tests
```

**`dev-setup.sh`** - Development environment
```bash
# Create virtual environment
# Install development dependencies
# Set up pre-commit hooks
# Configure IDE settings
```

**`deploy.sh`** - Production deployment
```bash
# Build Docker images
# Deploy to production
# Health checks
# Rollback procedures
```

## 🐳 Docker Configuration

### Dockerfile Structure

```dockerfile
# Multi-stage Dockerfile
FROM arm64v8/python:3.12-slim as builder
# Build stage for dependencies

FROM arm64v8/python:3.12-slim
# Production stage
# Copy application code
# Set up runtime environment
# Configure health checks
```

### Docker Compose Files

**`docker-compose.yml`** - Base configuration
```yaml
# Main service definition
# Volume mounts
# Environment variables
# Health checks
```

**`docker-compose.prod.yml`** - Production configuration
```yaml
# Production optimizations
# Resource limits
# Monitoring services
# Security settings
```

**`docker-compose.dev.yml`** - Development configuration
```yaml
# Development tools
# Debug settings
# Hot reload
# Development services
```

## 📊 Monitoring Configuration (`monitoring/`)

```
monitoring/
├── prometheus/
│   ├── prometheus.yml            # Prometheus configuration
│   ├── alerts.yml                # Alert rules
│   └── recording_rules.yml       # Recording rules
├── grafana/
│   ├── dashboards/               # Grafana dashboards
│   │   ├── sensevoice-main.json
│   │   ├── sensevoice-performance.json
│   │   └── sensevoice-system.json
│   └── datasources/              # Data source configuration
│       └── prometheus.yml
├── alertmanager/
│   └── alertmanager.yml          # Alert manager configuration
└── node-exporter/
    └── node-exporter.yml         # Node exporter configuration
```

## 🌐 Nginx Configuration (`nginx/`)

```
nginx/
├── nginx.conf                    # Main Nginx configuration
├── ssl/                          # SSL certificates
│   ├── cert.pem                  # SSL certificate
│   └── key.pem                   # SSL private key
├── conf.d/                       # Additional configurations
│   ├── sensevoice.conf           # SenseVoice API configuration
│   └── security.conf             # Security headers
└── logs/                         # Nginx logs
    ├── access.log
    └── error.log
```

## 🎵 Audio Files (`audio/`)

```
audio/
├── samples/                      # Sample audio files
│   ├── test_en.wav               # English test audio
│   ├── test_zh.wav               # Chinese test audio
│   ├── test_ja.wav               # Japanese test audio
│   ├── test_ko.wav               # Korean test audio
│   └── test_yue.wav              # Cantonese test audio
├── benchmarks/                   # Benchmark audio files
│   ├── short_audio.wav           # Short audio for testing
│   ├── long_audio.wav            # Long audio for testing
│   └── noisy_audio.wav           # Noisy audio for testing
└── examples/                     # Example audio files
    ├── conversation.wav          # Conversation example
    ├── presentation.wav          # Presentation example
    └── interview.wav             # Interview example
```

## 🔧 Configuration Files

### Environment Files

**`.env`** - Environment variables
```bash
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
MAX_FILE_SIZE=104857600
MAX_BATCH_SIZE=10
REQUEST_TIMEOUT=300

# Monitoring
ENABLE_METRICS=true
METRICS_PORT=8080
```

**`.env.example`** - Template file
```bash
# Copy this file to .env and modify as needed
SPEECH_SCALE=0.5
PYTHONUNBUFFERED=1
# ... other variables
```

### Python Dependencies

**`requirements.txt`** - Production dependencies
```
flask>=2.3.0
numpy>=1.24.0
scipy>=1.10.0
librosa>=0.10.0
prometheus-client>=0.17.0
psutil>=5.9.0
werkzeug>=2.3.0
```

**`requirements-dev.txt`** - Development dependencies
```
pytest>=7.0.0
pytest-cov>=4.0.0
pytest-mock>=3.10.0
black>=22.0.0
flake8>=5.0.0
mypy>=1.0.0
pre-commit>=2.20.0
bandit>=1.7.0
```

## 🔒 Security Files

### Git Configuration

**`.gitignore`** - Git ignore rules
```
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
.env

# IDE
.vscode/
.idea/
*.swp
*.swo

# Logs
*.log
logs/

# Docker
.dockerignore

# OS
.DS_Store
Thumbs.db
```

**`.gitmodules`** - Git submodules
```
[submodule "submodules/SenseVoiceSmall-RKNN2"]
    path = submodules/SenseVoiceSmall-RKNN2
    url = https://github.com/original-repo/SenseVoiceSmall-RKNN2.git
```

## 📋 File Naming Conventions

### Python Files
- **snake_case** for all Python files and functions
- **PascalCase** for classes
- **UPPER_CASE** for constants

### Configuration Files
- **kebab-case** for configuration files
- **camelCase** for JSON/YAML keys
- **UPPER_CASE** for environment variables

### Documentation Files
- **Pascal-Case** for documentation files
- **kebab-case** for URLs and links
- **snake_case** for internal references

## 🔄 Development Workflow

### File Organization Principles

1. **Separation of Concerns** - Each module has a specific responsibility
2. **Dependency Management** - Clear dependency hierarchy
3. **Configuration Externalization** - Environment-based configuration
4. **Test Coverage** - Comprehensive test structure
5. **Documentation** - Inline and external documentation

### Code Organization

1. **API Layer** - HTTP handling and validation
2. **Service Layer** - Business logic and orchestration
3. **Model Layer** - AI model interaction
4. **Utility Layer** - Helper functions and utilities
5. **Configuration Layer** - Settings and environment management

## 🔗 Related Documentation

- [Architecture](Architecture.md) - System architecture overview
- [Development Guide](Development-Guide.md) - Development setup
- [API Reference](api-reference.md) - API documentation
- [Testing Guide](testing.md) - Testing structure
- [Deployment Guide](Deployment.md) - Deployment structure 