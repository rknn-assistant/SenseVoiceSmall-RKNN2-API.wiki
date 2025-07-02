# Architecture Guide

This guide covers the system architecture, design decisions, and component interactions for SenseVoiceSmall-RKNN2-API.

## 🏗️ System Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Applications                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │   Web App   │  │ Mobile App  │  │   CLI Tool  │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Load Balancer                           │
│                    (Nginx / HAProxy)                           │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    SenseVoice API Layer                        │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    Flask Application                        │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │ │
│  │  │   Routes    │  │ Middleware  │  │   Metrics   │        │ │
│  │  └─────────────┘  └─────────────┘  └─────────────┘        │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Core Processing Layer                        │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                Transcription Service                        │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │ │
│  │  │ Audio Proc  │  │ Model Mgmt  │  │ Result Proc │        │ │
│  │  └─────────────┘  └─────────────┘  └─────────────┘        │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Model Layer (RKNN2)                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │  Frontend   │  │  Encoder    │  │    VAD      │            │
│  │   Model     │  │   Model     │  │   Model     │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Hardware Layer                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │    CPU      │  │    RAM      │  │   RKNN2     │            │
│  │  (ARM64)    │  │   (4GB+)    │  │   NPU       │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
└─────────────────────────────────────────────────────────────────┘
```

## 🔧 Component Architecture

### 1. API Layer (Flask Application)

**Responsibilities:**
- HTTP request/response handling
- Input validation and sanitization
- Authentication and authorization
- Rate limiting
- Metrics collection
- Error handling

**Key Components:**
```python
# api/app.py
class SenseVoiceAPI:
    def __init__(self):
        self.transcription_service = TranscriptionService()
        self.metrics_collector = MetricsCollector()
        self.rate_limiter = RateLimiter()
    
    def setup_routes(self):
        # Health check
        self.app.route('/health')(self.health_check)
        
        # Transcription endpoints
        self.app.route('/transcribe', methods=['POST'])(self.transcribe)
        self.app.route('/transcribe/batch', methods=['POST'])(self.transcribe_batch)
        
        # Configuration endpoints
        self.app.route('/languages')(self.get_languages)
        self.app.route('/config')(self.get_config)
        
        # Metrics endpoint
        self.app.route('/metrics')(self.get_metrics)
```

### 2. Core Processing Layer

**Transcription Service:**
```python
# api/transcription_service.py
class TranscriptionService:
    def __init__(self):
        self.model_manager = ModelManager()
        self.audio_processor = AudioProcessor()
        self.result_processor = ResultProcessor()
    
    def transcribe_audio(self, audio_data, config):
        # 1. Audio preprocessing
        processed_audio = self.audio_processor.process(audio_data)
        
        # 2. Model inference
        raw_results = self.model_manager.infer(processed_audio, config)
        
        # 3. Post-processing
        final_results = self.result_processor.process(raw_results, config)
        
        return final_results
```

**Audio Processor:**
```python
# api/audio_processor.py
class AudioProcessor:
    def process(self, audio_data):
        # Convert to required format (16kHz, 16-bit, mono)
        # Apply noise reduction
        # Segment audio using VAD
        # Return processed segments
        pass
```

**Model Manager:**
```python
# api/model_manager.py
class ModelManager:
    def __init__(self):
        self.frontend_model = None
        self.encoder_model = None
        self.vad_model = None
        self.load_models()
    
    def load_models(self):
        # Load RKNN models
        # Initialize RKNN2 runtime
        # Set up model configurations
        pass
    
    def infer(self, audio_segments, config):
        # Run inference on each segment
        # Apply language and emotion detection
        # Return raw results
        pass
```

### 3. Model Layer (RKNN2)

**Model Components:**
```
submodules/SenseVoiceSmall-RKNN2/
├── sense-voice-frontend.rknn    # Feature extraction
├── sense-voice-encoder.rknn     # Main transcription model
├── sense-voice-vad.rknn         # Voice activity detection
└── sensevoice_rknn.py          # Model interface
```

**Model Interface:**
```python
# submodules/SenseVoiceSmall-RKNN2/sensevoice_rknn.py
class SenseVoiceRKNN:
    def __init__(self):
        self.frontend_rknn = None
        self.encoder_rknn = None
        self.vad_rknn = None
    
    def load_models(self):
        # Load RKNN models
        # Initialize RKNN2 runtime
        # Set up inference contexts
        pass
    
    def transcribe(self, audio_data, config):
        # 1. VAD processing
        segments = self.vad_rknn.process(audio_data)
        
        # 2. Feature extraction
        features = self.frontend_rknn.extract_features(segments)
        
        # 3. Encoder inference
        results = self.encoder_rknn.infer(features, config)
        
        return results
```

## 🔄 Data Flow

### 1. Single Transcription Flow

```
Client Request
    │
    ▼
┌─────────────────┐
│   Input Validation │
│   - File format   │
│   - File size     │
│   - Parameters    │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│  Audio Processing │
│  - Format conversion │
│  - Sample rate adjustment │
│  - Channel conversion │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│   VAD Processing │
│  - Speech detection │
│  - Silence removal │
│  - Segmentation │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│  Feature Extraction │
│  - MFCC computation │
│  - Normalization │
│  - Batch preparation │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│  Model Inference │
│  - Encoder processing │
│  - Language detection │
│  - Emotion detection │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│ Post-processing │
│  - Text formatting │
│  - ITN application │
│  - Confidence scoring │
└─────────────────┘
    │
    ▼
Client Response
```

### 2. Batch Processing Flow

```
Multiple Files
    │
    ▼
┌─────────────────┐
│  Thread Pool    │
│  - Concurrent processing │
│  - Resource management │
│  - Error handling │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│  Individual     │
│  Processing     │
│  (per file)     │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│  Result         │
│  Aggregation    │
│  - Combine results │
│  - Error reporting │
└─────────────────┘
    │
    ▼
Batch Response
```

## 🎯 Design Decisions

### 1. RKNN2 Acceleration

**Decision:** Use RKNN2 NPU for model inference
**Rationale:**
- Significant performance improvement (10.8x real-time)
- Optimized for RK3588 hardware
- Reduced CPU usage and power consumption
- Real-time processing capability

**Trade-offs:**
- Hardware dependency (RK3588 required)
- Limited portability to other platforms
- Complex model conversion process

### 2. Flask Framework

**Decision:** Use Flask for API implementation
**Rationale:**
- Lightweight and fast
- Easy to extend and customize
- Good ecosystem for production deployment
- Simple request/response handling

**Trade-offs:**
- Manual setup for production features
- Less opinionated than Django
- Requires additional middleware for advanced features

### 3. Thread Pool for Batch Processing

**Decision:** Use ThreadPoolExecutor for concurrent processing
**Rationale:**
- Efficient resource utilization
- Controlled concurrency (4 workers)
- Simple implementation and debugging
- Good for I/O-bound operations

**Trade-offs:**
- Limited by Python GIL for CPU-bound tasks
- Memory overhead per thread
- Potential for resource contention

### 4. Prometheus Metrics

**Decision:** Use Prometheus for monitoring
**Rationale:**
- Industry standard for metrics collection
- Pull-based model (low overhead)
- Rich ecosystem of tools
- Good integration with containerized deployments

**Trade-offs:**
- Additional complexity in setup
- Requires separate monitoring infrastructure
- Learning curve for metrics design

## 🔧 Configuration Management

### Environment-Based Configuration

```python
# api/config.py
class Config:
    # Model settings
    MODEL_PATH = os.getenv('MODEL_PATH', '/opt/sensevoice/submodules/SenseVoiceSmall-RKNN2')
    SPEECH_SCALE = float(os.getenv('SPEECH_SCALE', '0.5'))
    DEVICE_ID = int(os.getenv('DEVICE_ID', '-1'))
    
    # API settings
    MAX_FILE_SIZE = int(os.getenv('MAX_FILE_SIZE', '104857600'))  # 100MB
    MAX_BATCH_SIZE = int(os.getenv('MAX_BATCH_SIZE', '10'))
    REQUEST_TIMEOUT = int(os.getenv('REQUEST_TIMEOUT', '300'))
    
    # Performance settings
    THREAD_POOL_SIZE = int(os.getenv('THREAD_POOL_SIZE', '4'))
    ENABLE_CACHE = os.getenv('ENABLE_CACHE', 'true').lower() == 'true'
```

### Configuration Validation

```python
def validate_config():
    """Validate configuration settings."""
    errors = []
    
    # Check model path
    if not os.path.exists(Config.MODEL_PATH):
        errors.append(f"Model path does not exist: {Config.MODEL_PATH}")
    
    # Check speech scale range
    if not 0.1 <= Config.SPEECH_SCALE <= 1.0:
        errors.append(f"Speech scale must be between 0.1 and 1.0: {Config.SPEECH_SCALE}")
    
    # Check batch size
    if Config.MAX_BATCH_SIZE < 1 or Config.MAX_BATCH_SIZE > 20:
        errors.append(f"Max batch size must be between 1 and 20: {Config.MAX_BATCH_SIZE}")
    
    if errors:
        raise ValueError(f"Configuration errors: {'; '.join(errors)}")
```

## 🔒 Security Architecture

### Security Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                    Security Layers                              │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    Network Security                         │ │
│  │  - Firewall rules                                          │ │
│  │  - SSL/TLS encryption                                      │ │
│  │  - Rate limiting                                           │ │
│  └─────────────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    Application Security                     │ │
│  │  - Input validation                                        │ │
│  │  - Authentication                                          │ │
│  │  - Authorization                                           │ │
│  └─────────────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    Data Security                            │ │
│  │  - File upload validation                                  │ │
│  │  - Secure file handling                                    │ │
│  │  - Data encryption                                         │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### Security Components

**Input Validation:**
```python
def validate_audio_file(file):
    """Validate uploaded audio file."""
    # File type validation
    # File size validation
    # Filename sanitization
    # Content validation
    pass
```

**Authentication:**
```python
def require_api_key(f):
    """API key authentication decorator."""
    @wraps(f)
    def decorated_function(*args, **kwargs):
        # Validate API key
        # Check permissions
        # Log access
        pass
    return decorated_function
```

## 📊 Performance Architecture

### Performance Optimization

**Model Loading:**
- Models loaded once at startup
- Shared across all requests
- Memory-efficient loading

**Concurrent Processing:**
- Thread pool for batch processing
- Configurable worker count
- Resource monitoring

**Caching:**
- Model output caching
- Configuration caching
- Result caching for repeated requests

### Performance Monitoring

**Metrics Collection:**
```python
# api/metrics.py
class MetricsCollector:
    def __init__(self):
        self.request_counter = Counter('sensevoice_requests_total', 'Total requests')
        self.request_duration = Histogram('sensevoice_request_duration_seconds', 'Request latency')
        self.transcription_duration = Histogram('sensevoice_transcription_duration_seconds', 'Transcription time')
        self.active_requests = Gauge('sensevoice_active_requests', 'Active requests')
```

## 🔄 Deployment Architecture

### Container Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Docker Host                                  │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    Nginx Container                          │ │
│  │  - Load balancing                                          │ │
│  │  - SSL termination                                         │ │
│  │  - Rate limiting                                           │ │
│  └─────────────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                SenseVoice API Container                     │ │
│  │  - Flask application                                       │ │
│  │  - Model inference                                         │ │
│  │  - Metrics collection                                      │ │
│  └─────────────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                  Prometheus Container                       │ │
│  │  - Metrics collection                                      │ │
│  │  - Alerting                                                │ │
│  │  - Data storage                                            │ │
│  └─────────────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                   Grafana Container                         │ │
│  │  - Dashboard visualization                                 │ │
│  │  - Alert management                                        │ │
│  │  - User interface                                          │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

## 🔗 Related Documentation

- [API Reference](api-reference.md) - API endpoints and usage
- [Model Features](model-features.md) - Model capabilities and features
- [Performance Guide](performance.md) - Performance optimization
- [Deployment Guide](Deployment.md) - Production deployment
- [Development Guide](Development-Guide.md) - Development setup 