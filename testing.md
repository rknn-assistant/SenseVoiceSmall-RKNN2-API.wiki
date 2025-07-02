# Testing Guide

This guide covers the comprehensive testing strategy for the SenseVoiceSmall-RKNN2-API, including unit tests, integration tests, performance tests, and test automation.

## 🧪 Testing Overview

### 📊 Test Coverage

**Current Test Status:**
- **Total Tests**: 32 tests
- **Passing**: 26 tests ✅
- **Skipped**: 6 tests (Docker-related)
- **Failing**: 0 tests ✅
- **Coverage**: Comprehensive API and infrastructure testing

### 🎯 Testing Strategy

**Test Categories:**
1. **Unit Tests** - Individual component testing
2. **Integration Tests** - API endpoint testing
3. **Performance Tests** - Speed and resource testing
4. **Infrastructure Tests** - Docker and deployment testing
5. **End-to-End Tests** - Complete workflow testing

## 🚀 Quick Start Testing

### 🏃‍♂️ Run All Tests

```bash
# Run all tests with verbose output
python3 -m pytest tests/ -v

# Run tests with coverage
python3 -m pytest tests/ --cov=api --cov-report=html

# Run specific test file
python3 -m pytest tests/test_api.py -v

# Run specific test class
python3 -m pytest tests/test_api.py::TestAPIEndpoints -v
```

### 🎯 Test Runner Script

```bash
# Use the provided test runner
python3 run_tests.py

# Run with specific options
python3 run_tests.py --verbose --coverage
```

## 📋 Test Structure

### 📁 Test Organization

```
tests/
├── test_api.py          # API endpoint tests
├── test_docker.py       # Docker and infrastructure tests
└── __init__.py          # Test package initialization
```

### 🧩 Test Categories

**API Tests (`test_api.py`):**
- `TestTranscriptionConfig` - Configuration testing
- `TestTranscriptionResult` - Result format testing
- `TestAPIEndpoints` - Endpoint functionality testing
- `TestAPIIntegration` - Integration testing
- `TestPerformance` - Performance testing

**Infrastructure Tests (`test_docker.py`):**
- `TestDockerBuild` - Docker build testing
- `TestDockerCompose` - Docker Compose testing
- `TestDockerAPI` - Docker API testing
- `TestSubmoduleFunctionality` - Git submodule testing
- `TestRequirements` - Dependencies testing

## 🔧 Unit Tests

### 📝 Configuration Tests

**TestTranscriptionConfig:**
```python
def test_default_config(self):
    """Test default configuration values."""
    config = TranscriptionConfig()
    self.assertEqual(config.language, "auto")
    self.assertFalse(config.use_itn)
    self.assertTrue(config.enable_emotion_detection)
    self.assertTrue(config.enable_language_detection)
    self.assertFalse(config.enable_speaker_diarization)
    self.assertEqual(config.speech_scale, 0.5)

def test_custom_config(self):
    """Test custom configuration values."""
    config = TranscriptionConfig(
        language="en",
        use_itn=True,
        enable_emotion_detection=False,
        speech_scale=0.3
    )
    self.assertEqual(config.language, "en")
    self.assertTrue(config.use_itn)
    self.assertFalse(config.enable_emotion_detection)
    self.assertEqual(config.speech_scale, 0.3)
```

### 📊 Result Format Tests

**TestTranscriptionResult:**
```python
def test_basic_result(self):
    """Test basic result structure."""
    result = TranscriptionResult(text="Hello world")
    self.assertEqual(result.text, "Hello world")
    self.assertIsNone(result.language)
    self.assertIsNone(result.emotion)

def test_full_result(self):
    """Test complete result structure."""
    result = TranscriptionResult(
        text="Hello world",
        language="en",
        emotion="NEUTRAL",
        confidence=0.95,
        start_time=0.0,
        end_time=1.0,
        processing_time=0.1
    )
    self.assertEqual(result.text, "Hello world")
    self.assertEqual(result.language, "en")
    self.assertEqual(result.emotion, "NEUTRAL")
    self.assertEqual(result.confidence, 0.95)
```

## 🔗 Integration Tests

### 🌐 API Endpoint Tests

**Health Check:**
```python
def test_health_endpoint(self):
    """Test health check endpoint."""
    response = self.client.get('/health')
    self.assertEqual(response.status_code, 200)
    
    data = json.loads(response.data)
    self.assertIn('status', data)
    self.assertIn('models_loaded', data)
    self.assertIn('system', data)
    self.assertEqual(data['status'], 'healthy')
```

**Single Transcription:**
```python
@patch('api.app.api_instance')
def test_transcribe_success(self, mock_api):
    """Test successful transcription."""
    # Mock the API instance
    mock_api.transcribe_audio.return_value = [
        TranscriptionResult(
            text="Hello world",
            language="en",
            emotion="NEUTRAL",
            start_time=0.0,
            end_time=1.0,
            processing_time=0.1
        )
    ]
    
    # Test transcription
    with open(self.temp_audio_file, 'rb') as f:
        response = self.client.post('/transcribe', data={
            'audio': (f, 'test.wav'),
            'language': 'en',
            'enable_emotion_detection': 'true'
        })
    
    self.assertEqual(response.status_code, 200)
    data = json.loads(response.data)
    self.assertTrue(data['success'])
    self.assertIn('results', data)
```

**Batch Transcription:**
```python
@patch('api.app.api_instance')
def test_batch_transcribe_success(self, mock_api):
    """Test successful batch transcription."""
    # Mock the API instance
    mock_api.transcribe_audio.return_value = [
        TranscriptionResult(
            text="Hello world",
            language="en",
            emotion="NEUTRAL",
            start_time=0.0,
            end_time=1.0,
            processing_time=0.1
        )
    ]
    
    # Test batch transcription
    response = self.client.post('/transcribe/batch', data={
        'audio_files': (open(self.temp_audio_file, 'rb'), 'test.wav'),
        'language': 'en',
        'enable_emotion_detection': 'true'
    })
    
    self.assertEqual(response.status_code, 200)
    data = json.loads(response.data)
    self.assertTrue(data['success'])
    self.assertEqual(data['total_files'], 1)
```

### 🔍 Error Handling Tests

**Missing File:**
```python
def test_transcribe_no_file(self):
    """Test transcription endpoint with no file."""
    response = self.client.post('/transcribe')
    self.assertEqual(response.status_code, 400)
    
    data = json.loads(response.data)
    self.assertIn('error', data)
    self.assertEqual(data['error'], 'No audio file provided')
```

**Empty File:**
```python
def test_transcribe_empty_file(self):
    """Test transcription endpoint with empty file."""
    response = self.client.post('/transcribe', data={
        'audio': (None, '')
    })
    self.assertEqual(response.status_code, 400)
    
    data = json.loads(response.data)
    self.assertIn('error', data)
    self.assertEqual(data['error'], 'No audio file selected')
```

## ⚡ Performance Tests

### 🏃‍♂️ Response Time Tests

**Health Endpoint Performance:**
```python
def test_health_response_time(self):
    """Test health endpoint response time."""
    start_time = time.time()
    response = self.app.get('/health')
    end_time = time.time()
    
    response_time = end_time - start_time
    self.assertLess(response_time, 1.0, f"Health endpoint took {response_time:.2f}s")
    self.assertEqual(response.status_code, 200)
```

**Metrics Endpoint Performance:**
```python
def test_metrics_response_time(self):
    """Test metrics endpoint response time."""
    start_time = time.time()
    response = self.app.get('/metrics')
    end_time = time.time()
    
    response_time = end_time - start_time
    self.assertLess(response_time, 0.1, f"Metrics endpoint took {response_time:.2f}s")
    self.assertEqual(response.status_code, 200)
```

### 📊 Load Testing

**Concurrent Request Testing:**
```python
import threading
import requests

def test_concurrent_requests():
    """Test handling of concurrent requests."""
    def make_request():
        response = requests.get('http://localhost:8080/health')
        return response.status_code
    
    # Create multiple threads
    threads = []
    for i in range(10):
        t = threading.Thread(target=make_request)
        threads.append(t)
        t.start()
    
    # Wait for all threads
    for t in threads:
        t.join()
```

## 🐳 Infrastructure Tests

### 🏗️ Docker Tests

**Dockerfile Validation:**
```python
def test_dockerfile_exists(self):
    """Test that Dockerfile exists."""
    self.assertTrue(os.path.exists('Dockerfile'))

def test_dockerfile_content(self):
    """Test Dockerfile content."""
    with open('Dockerfile', 'r') as f:
        content = f.read()
    
    # Check for required components
    self.assertIn('FROM', content)
    self.assertIn('COPY', content)
    self.assertIn('RUN', content)
    self.assertIn('CMD', content)
```

**Docker Compose Tests:**
```python
def test_docker_compose_exists(self):
    """Test that docker-compose.yml exists."""
    self.assertTrue(os.path.exists('docker-compose.yml'))

def test_docker_compose_content(self):
    """Test docker-compose.yml content."""
    with open('docker-compose.yml', 'r') as f:
        content = yaml.safe_load(f)
    
    # Check for required services
    self.assertIn('services', content)
    self.assertIn('sensevoice', content['services'])
```

### 🔧 Submodule Tests

**Git Submodule Validation:**
```python
def test_submodule_exists(self):
    """Test that submodule exists."""
    submodule_path = 'submodules/SenseVoiceSmall-RKNN2'
    self.assertTrue(os.path.exists(submodule_path))

def test_submodule_files(self):
    """Test that submodule contains required files."""
    required_files = [
        'sensevoice_rknn.py',
        'convert_rknn.py',
        'sense-voice-encoder.rknn'
    ]
    
    for file in required_files:
        file_path = os.path.join('submodules/SenseVoiceSmall-RKNN2', file)
        self.assertTrue(os.path.exists(file_path), f"Missing file: {file}")
```

## 🎯 Test Automation

### 🤖 CI/CD Integration

**GitHub Actions Example:**
```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
      with:
        submodules: recursive
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.12'
    
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
        pip install pytest pytest-cov
    
    - name: Run tests
      run: |
        python3 -m pytest tests/ -v --cov=api --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage.xml
```

### 📊 Test Reporting

**Coverage Report:**
```bash
# Generate HTML coverage report
python3 -m pytest tests/ --cov=api --cov-report=html

# Generate XML coverage report
python3 -m pytest tests/ --cov=api --cov-report=xml

# Generate terminal coverage report
python3 -m pytest tests/ --cov=api --cov-report=term-missing
```

**Test Results Summary:**
```bash
# Run tests with summary
python3 -m pytest tests/ --tb=short

# Run tests with detailed output
python3 -m pytest tests/ -v -s

# Run tests and save results
python3 -m pytest tests/ --junitxml=test-results.xml
```

## 🔧 Test Configuration

### ⚙️ Pytest Configuration

**pytest.ini:**
```ini
[tool:pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts = -v --tb=short
markers =
    slow: marks tests as slow (deselect with '-m "not slow"')
    integration: marks tests as integration tests
    unit: marks tests as unit tests
```

### 🎯 Test Markers

**Using Test Markers:**
```python
import pytest

@pytest.mark.slow
def test_slow_performance():
    """This test is marked as slow."""
    pass

@pytest.mark.integration
def test_api_integration():
    """This test is marked as integration."""
    pass

@pytest.mark.unit
def test_unit_function():
    """This test is marked as unit."""
    pass
```

**Running Marked Tests:**
```bash
# Run only unit tests
python3 -m pytest tests/ -m unit

# Run only integration tests
python3 -m pytest tests/ -m integration

# Skip slow tests
python3 -m pytest tests/ -m "not slow"
```

## 🐛 Debugging Tests

### 🔍 Test Debugging

**Verbose Output:**
```bash
# Run with verbose output
python3 -m pytest tests/ -v -s

# Run specific test with debug
python3 -m pytest tests/test_api.py::TestAPIEndpoints::test_transcribe_success -v -s
```

**Test Isolation:**
```bash
# Run tests in isolation
python3 -m pytest tests/ --isolated

# Run with no cache
python3 -m pytest tests/ --cache-clear
```

### 📝 Test Logging

**Enable Test Logging:**
```python
import logging

# Configure logging for tests
logging.basicConfig(level=logging.DEBUG)

def test_with_logging():
    """Test with detailed logging."""
    logger = logging.getLogger(__name__)
    logger.debug("Starting test")
    # Test code here
    logger.debug("Test completed")
```

## 📋 Testing Best Practices

### ✅ Test Guidelines

1. **Test Naming**: Use descriptive test names
2. **Test Isolation**: Each test should be independent
3. **Mocking**: Use mocks for external dependencies
4. **Assertions**: Use specific assertions
5. **Coverage**: Aim for high test coverage
6. **Documentation**: Document complex test scenarios

### 🚫 Common Pitfalls

1. **Test Dependencies**: Avoid test interdependencies
2. **Hard-coded Values**: Use test data factories
3. **Slow Tests**: Mark slow tests appropriately
4. **Incomplete Assertions**: Test all relevant outcomes
5. **Missing Error Cases**: Test error scenarios

## 🔗 Related Documentation

- [API Reference](api-reference.md) - API documentation
- [Performance Guide](performance.md) - Performance testing
- [Development Guide](development.md) - Development setup
- [Troubleshooting](troubleshooting.md) - Common issues
- [Deployment](deployment.md) - Deployment testing 