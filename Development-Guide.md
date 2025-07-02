# Development Guide

This guide covers setting up a development environment, coding standards, and contribution guidelines for SenseVoiceSmall-RKNN2-API.

## 🛠️ Development Environment Setup

### Prerequisites

**System Requirements:**
- **OS**: Linux (Ubuntu 20.04+ recommended)
- **Architecture**: ARM64 (for RK3588 development)
- **Python**: 3.8+
- **Git**: 2.20+ with submodule support
- **Docker**: 20.10+ (optional, for containerized development)

**Hardware Requirements:**
- **CPU**: ARM64 processor (RK3588 for full testing)
- **Memory**: 4GB+ RAM
- **Storage**: 2GB+ free space
- **Network**: Internet connection

### Initial Setup

```bash
# Clone repository with submodules
git clone --recursive https://github.com/your-username/SenseVoiceSmall-RKNN2-API.git
cd SenseVoiceSmall-RKNN2-API

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install development dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Install pre-commit hooks
pre-commit install

# Verify setup
python3 -m pytest tests/ -v
```

### Development Dependencies

```bash
# requirements-dev.txt
pytest>=7.0.0
pytest-cov>=4.0.0
pytest-mock>=3.10.0
black>=22.0.0
flake8>=5.0.0
mypy>=1.0.0
pre-commit>=2.20.0
```

### IDE Configuration

**VS Code Setup:**
```json
// .vscode/settings.json
{
    "python.defaultInterpreterPath": "./venv/bin/python",
    "python.linting.enabled": true,
    "python.linting.flake8Enabled": true,
    "python.formatting.provider": "black",
    "python.testing.pytestEnabled": true,
    "python.testing.pytestArgs": ["tests/"],
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
        "source.organizeImports": true
    }
}
```

**PyCharm Setup:**
1. Open project in PyCharm
2. Configure Python interpreter to `venv/bin/python`
3. Enable pytest integration
4. Configure code style to use Black
5. Enable type checking with mypy

## 📁 Project Structure

```
SenseVoiceSmall-RKNN2-API/
├── api/                    # API application code
│   ├── app.py             # Main Flask application
│   ├── metrics.py         # Prometheus metrics
│   └── __init__.py
├── tests/                 # Test suite
│   ├── test_api.py        # API tests
│   ├── test_docker.py     # Docker tests
│   └── __init__.py
├── submodules/            # Git submodules
│   └── SenseVoiceSmall-RKNN2/  # Original model
├── docs/                  # Documentation
│   └── wiki/              # GitHub wiki
├── scripts/               # Utility scripts
├── audio/                 # Sample audio files
├── models/                # Model files
├── Dockerfile             # Docker configuration
├── docker-compose.yml     # Docker Compose
├── requirements.txt       # Python dependencies
├── requirements-dev.txt   # Development dependencies
├── run_tests.py          # Test runner
└── README.md             # Project documentation
```

## 🔧 Development Workflow

### Git Workflow

```bash
# Create feature branch
git checkout -b feature/new-feature

# Make changes
# ... edit files ...

# Stage changes
git add .

# Commit with conventional commit message
git commit -m "feat: add new transcription endpoint"

# Push to remote
git push origin feature/new-feature

# Create pull request
# ... via GitHub web interface ...
```

### Conventional Commits

**Commit Message Format:**
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Test changes
- `chore`: Build/tooling changes

**Examples:**
```bash
git commit -m "feat(api): add batch transcription endpoint"
git commit -m "fix(metrics): resolve Prometheus duplicate registration"
git commit -m "docs: update API reference with new endpoints"
```

### Pre-commit Hooks

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.4.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files

  - repo: https://github.com/psf/black
    rev: 23.3.0
    hooks:
      - id: black

  - repo: https://github.com/pycqa/flake8
    rev: 6.0.0
    hooks:
      - id: flake8
        args: [--max-line-length=88]

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.3.0
    hooks:
      - id: mypy
        additional_dependencies: [types-requests]
```

## 📝 Coding Standards

### Python Style Guide

**Follow PEP 8 with Black formatting:**
```python
# Good
def transcribe_audio(
    self,
    audio_data: np.ndarray,
    sample_rate: int,
    config: TranscriptionConfig,
) -> List[TranscriptionResult]:
    """Transcribe audio data with specified configuration."""
    start_time = time.time()
    ACTIVE_REQUESTS.inc()
    
    try:
        results = []
        # ... implementation ...
        return results
    finally:
        ACTIVE_REQUESTS.dec()
```

**Type Hints:**
```python
from typing import List, Optional, Dict, Union

def process_audio(
    audio_data: np.ndarray,
    sample_rate: int,
    config: Optional[TranscriptionConfig] = None,
) -> Dict[str, Union[str, float]]:
    """Process audio with type hints."""
    pass
```

### API Design Standards

**RESTful Endpoints:**
```python
@app.route('/transcribe', methods=['POST'])
def transcribe():
    """Single audio transcription endpoint."""
    # Implementation

@app.route('/transcribe/batch', methods=['POST'])
def transcribe_batch():
    """Batch audio transcription endpoint."""
    # Implementation

@app.route('/health', methods=['GET'])
def health_check():
    """Health check endpoint."""
    # Implementation
```

**Error Handling:**
```python
@app.errorhandler(400)
def bad_request(error):
    return jsonify({'error': 'Bad request'}), 400

@app.errorhandler(500)
def internal_error(error):
    return jsonify({'error': 'Internal server error'}), 500
```

### Documentation Standards

**Docstrings:**
```python
def transcribe_audio(
    self,
    audio_data: np.ndarray,
    sample_rate: int,
    config: TranscriptionConfig,
) -> List[TranscriptionResult]:
    """Transcribe audio data with specified configuration.
    
    Args:
        audio_data: Raw audio data as numpy array
        sample_rate: Audio sample rate in Hz
        config: Transcription configuration
        
    Returns:
        List of transcription results
        
    Raises:
        ValueError: If audio data is invalid
        RuntimeError: If model inference fails
    """
    pass
```

## 🧪 Testing

### Test Structure

```python
# tests/test_api.py
import unittest
from unittest.mock import patch
import json
import tempfile
import os

class TestAPIEndpoints(unittest.TestCase):
    """Test API endpoint functionality."""
    
    def setUp(self):
        """Set up test environment."""
        self.app = app.test_client()
        self.app.testing = True
        
    def test_health_endpoint(self):
        """Test health check endpoint."""
        response = self.app.get('/health')
        self.assertEqual(response.status_code, 200)
        
        data = json.loads(response.data)
        self.assertIn('status', data)
        self.assertEqual(data['status'], 'healthy')
```

### Running Tests

```bash
# Run all tests
python3 -m pytest tests/ -v

# Run specific test file
python3 -m pytest tests/test_api.py -v

# Run with coverage
python3 -m pytest tests/ --cov=api --cov-report=html

# Run specific test class
python3 -m pytest tests/test_api.py::TestAPIEndpoints -v

# Run specific test method
python3 -m pytest tests/test_api.py::TestAPIEndpoints::test_health_endpoint -v
```

### Test Categories

**Unit Tests:**
- Individual function testing
- Mock external dependencies
- Fast execution

**Integration Tests:**
- API endpoint testing
- End-to-end workflows
- Real model interaction

**Performance Tests:**
- Response time testing
- Load testing
- Memory usage testing

## 🔧 Debugging

### Debug Configuration

**VS Code Debug Configuration:**
```json
// .vscode/launch.json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Flask",
            "type": "python",
            "request": "launch",
            "module": "flask",
            "env": {
                "FLASK_APP": "api/app.py",
                "FLASK_DEBUG": "1"
            },
            "args": [
                "run",
                "--host=0.0.0.0",
                "--port=8080"
            ],
            "jinja": true,
            "justMyCode": true
        }
    ]
}
```

### Logging Configuration

```python
import logging

# Configure logging
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s %(levelname)s [%(filename)s:%(lineno)d] %(message)s'
)

logger = logging.getLogger(__name__)

# Use in code
logger.debug("Processing audio segment")
logger.info("Transcription completed")
logger.warning("Audio format not optimal")
logger.error("Model loading failed")
```

### Debug Tools

```python
# Python debugger
import pdb; pdb.set_trace()

# IPython debugger (if available)
import ipdb; ipdb.set_trace()

# Rich debugging
from rich import print
from rich.traceback import install
install()
```

## 🚀 Performance Development

### Profiling

```python
import cProfile
import pstats

def profile_function():
    """Profile a function."""
    profiler = cProfile.Profile()
    profiler.enable()
    
    # Function to profile
    result = transcribe_audio(audio_data, sample_rate, config)
    
    profiler.disable()
    stats = pstats.Stats(profiler)
    stats.sort_stats('cumulative')
    stats.print_stats(10)
    
    return result
```

### Memory Profiling

```python
import tracemalloc

def memory_profile():
    """Profile memory usage."""
    tracemalloc.start()
    
    # Code to profile
    result = transcribe_audio(audio_data, sample_rate, config)
    
    snapshot = tracemalloc.take_snapshot()
    top_stats = snapshot.statistics('lineno')
    
    print("[ Top 10 memory users ]")
    for stat in top_stats[:10]:
        print(stat)
    
    tracemalloc.stop()
    return result
```

## 🔧 Development Tools

### Code Quality Tools

```bash
# Format code with Black
black api/ tests/

# Check code style with flake8
flake8 api/ tests/

# Type checking with mypy
mypy api/

# Security scanning with bandit
bandit -r api/
```

### Development Scripts

```bash
# scripts/dev-setup.sh
#!/bin/bash
# Development environment setup

echo "Setting up development environment..."

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Install pre-commit hooks
pre-commit install

# Run initial tests
python3 -m pytest tests/ -v

echo "Development environment ready!"
```

```bash
# scripts/run-dev.sh
#!/bin/bash
# Run development server

source venv/bin/activate
export FLASK_APP=api/app.py
export FLASK_DEBUG=1
export SPEECH_SCALE=0.5

python3 -m flask run --host=0.0.0.0 --port=8080
```

## 🤝 Contributing

### Contribution Process

1. **Fork the repository**
2. **Create feature branch**: `git checkout -b feature/amazing-feature`
3. **Make changes**: Follow coding standards
4. **Add tests**: Ensure good test coverage
5. **Run tests**: `python3 -m pytest tests/ -v`
6. **Commit changes**: Use conventional commits
7. **Push to branch**: `git push origin feature/amazing-feature`
8. **Create pull request**: Provide detailed description

### Pull Request Guidelines

**Required Information:**
- Clear description of changes
- Link to related issues
- Test coverage information
- Performance impact assessment
- Breaking changes documentation

**Review Checklist:**
- [ ] Code follows style guidelines
- [ ] Tests pass and coverage is adequate
- [ ] Documentation is updated
- [ ] No breaking changes (or documented)
- [ ] Performance impact is acceptable

### Issue Reporting

**Bug Reports:**
- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- System information
- Error logs

**Feature Requests:**
- Clear description of the feature
- Use case and motivation
- Proposed implementation approach
- Impact assessment

## 🔗 Related Documentation

- [Testing Guide](Testing-Guide) - Comprehensive testing documentation
- [API Reference](API-Reference) - API documentation
- [Performance Guide](Performance-Guide) - Performance optimization
- [Contributing](Contributing) - Contribution guidelines
- [Architecture](Architecture) - System architecture 