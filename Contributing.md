# Contributing Guide

This guide covers how to contribute to SenseVoiceSmall-RKNN2-API, including development setup, coding standards, and community guidelines.

## 🤝 How to Contribute

### Ways to Contribute

**Code Contributions:**
- Bug fixes and improvements
- New features and enhancements
- Performance optimizations
- Security improvements

**Documentation:**
- API documentation updates
- Tutorial and guide improvements
- Code comments and docstrings
- README and wiki updates

**Testing:**
- Unit test additions
- Integration test improvements
- Performance benchmarking
- Security testing

**Community:**
- Issue reporting and triaging
- Code reviews
- Community support
- Feature discussions

## 🛠️ Development Setup

### Prerequisites

```bash
# System requirements
- Python 3.8+
- Git 2.20+
- Docker 20.10+ (optional)
- ARM64 device for testing (recommended)

# Clone repository
git clone --recursive https://github.com/your-username/SenseVoiceSmall-RKNN2-API.git
cd SenseVoiceSmall-RKNN2-API

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Install pre-commit hooks
pre-commit install
```

### Development Environment

```bash
# Verify setup
python3 -m pytest tests/ -v

# Run linting
black api/ tests/
flake8 api/ tests/
mypy api/

# Run security checks
bandit -r api/
```

## 📋 Contribution Process

### 1. Issue Reporting

**Before creating an issue:**
- Check existing issues for duplicates
- Search documentation for solutions
- Verify the issue with latest version

**Issue template:**
```markdown
## Bug Report / Feature Request

**Description:**
Clear description of the issue or feature request.

**Steps to reproduce:**
1. Step 1
2. Step 2
3. Step 3

**Expected behavior:**
What you expected to happen.

**Actual behavior:**
What actually happened.

**Environment:**
- OS: [e.g., Ubuntu 20.04]
- Python version: [e.g., 3.8.10]
- SenseVoice version: [e.g., 1.0.0]
- Hardware: [e.g., RK3588]

**Additional context:**
Any other relevant information.
```

### 2. Fork and Clone

```bash
# Fork the repository on GitHub
# Clone your fork
git clone https://github.com/your-username/SenseVoiceSmall-RKNN2-API.git
cd SenseVoiceSmall-RKNN2-API

# Add upstream remote
git remote add upstream https://github.com/original-repo/SenseVoiceSmall-RKNN2-API.git

# Keep fork updated
git fetch upstream
git checkout main
git merge upstream/main
```

### 3. Create Feature Branch

```bash
# Create feature branch
git checkout -b feature/amazing-feature

# Or for bug fixes
git checkout -b fix/bug-description

# Or for documentation
git checkout -b docs/update-readme
```

### 4. Make Changes

**Follow coding standards:**
```python
# Use type hints
def transcribe_audio(
    self,
    audio_data: np.ndarray,
    sample_rate: int,
    config: Optional[TranscriptionConfig] = None,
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
    # Implementation
    pass
```

**Add tests:**
```python
# tests/test_new_feature.py
import unittest
from unittest.mock import patch
import numpy as np

class TestNewFeature(unittest.TestCase):
    def setUp(self):
        """Set up test environment."""
        self.app = app.test_client()
        self.app.testing = True
    
    def test_new_feature(self):
        """Test new feature functionality."""
        # Test implementation
        response = self.app.post('/new-endpoint', json={'data': 'test'})
        self.assertEqual(response.status_code, 200)
        
        data = json.loads(response.data)
        self.assertIn('result', data)
```

### 5. Commit Changes

```bash
# Stage changes
git add .

# Commit with conventional commit message
git commit -m "feat: add new transcription endpoint

- Add support for batch processing
- Implement rate limiting
- Add comprehensive error handling

Closes #123"
```

**Conventional Commit Format:**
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

### 6. Push and Create Pull Request

```bash
# Push to your fork
git push origin feature/amazing-feature

# Create pull request on GitHub
# Use pull request template
```

**Pull Request Template:**
```markdown
## Description
Brief description of changes.

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement
- [ ] Security enhancement

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] Performance testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] Tests added/updated
- [ ] No breaking changes (or documented)

## Related Issues
Closes #123
```

## 📝 Coding Standards

### Python Style Guide

**Follow PEP 8 with Black formatting:**
```python
# Good
def process_audio_data(
    audio_data: np.ndarray,
    sample_rate: int,
    config: AudioConfig,
) -> ProcessedAudio:
    """Process audio data with specified configuration."""
    start_time = time.time()
    
    try:
        # Process audio
        result = audio_processor.process(audio_data, config)
        return result
    finally:
        processing_time = time.time() - start_time
        logger.info(f"Audio processing completed in {processing_time:.2f}s")
```

**Type Hints:**
```python
from typing import List, Optional, Dict, Union, Tuple

def transcribe_batch(
    audio_files: List[str],
    config: Optional[TranscriptionConfig] = None,
) -> Dict[str, Union[str, float]]:
    """Transcribe multiple audio files."""
    pass
```

### API Design Standards

**RESTful Endpoints:**
```python
@app.route('/api/v1/transcribe', methods=['POST'])
def transcribe():
    """Single audio transcription endpoint."""
    pass

@app.route('/api/v1/transcribe/batch', methods=['POST'])
def transcribe_batch():
    """Batch audio transcription endpoint."""
    pass

@app.route('/api/v1/health', methods=['GET'])
def health_check():
    """Health check endpoint."""
    pass
```

**Error Handling:**
```python
@app.errorhandler(400)
def bad_request(error):
    return jsonify({
        'error': 'Bad request',
        'message': str(error),
        'status_code': 400
    }), 400

@app.errorhandler(500)
def internal_error(error):
    return jsonify({
        'error': 'Internal server error',
        'message': 'An unexpected error occurred',
        'status_code': 500
    }), 500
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
    
    This function processes audio data using the SenseVoice model and returns
    transcription results with confidence scores and timing information.
    
    Args:
        audio_data: Raw audio data as numpy array with shape (samples,)
        sample_rate: Audio sample rate in Hz (must be 16000)
        config: Transcription configuration object
        
    Returns:
        List of TranscriptionResult objects containing:
        - text: Transcribed text
        - confidence: Confidence score (0.0 to 1.0)
        - start_time: Start time in seconds
        - end_time: End time in seconds
        
    Raises:
        ValueError: If audio_data is None or sample_rate is invalid
        RuntimeError: If model inference fails
        MemoryError: If insufficient memory for processing
        
    Example:
        >>> config = TranscriptionConfig(language='en')
        >>> results = transcribe_audio(audio_data, 16000, config)
        >>> print(results[0].text)
        'Hello world'
    """
    pass
```

## 🧪 Testing Guidelines

### Test Structure

```python
# tests/test_api.py
import unittest
from unittest.mock import patch, MagicMock
import json
import tempfile
import os

class TestAPIEndpoints(unittest.TestCase):
    """Test API endpoint functionality."""
    
    def setUp(self):
        """Set up test environment."""
        self.app = app.test_client()
        self.app.testing = True
        
        # Create test data
        self.test_audio_data = self._create_test_audio()
    
    def tearDown(self):
        """Clean up test environment."""
        # Clean up test files
        pass
    
    def test_health_endpoint(self):
        """Test health check endpoint."""
        response = self.app.get('/health')
        self.assertEqual(response.status_code, 200)
        
        data = json.loads(response.data)
        self.assertIn('status', data)
        self.assertEqual(data['status'], 'healthy')
    
    def test_transcribe_endpoint_success(self):
        """Test successful transcription."""
        with patch('api.transcription.TranscriptionService') as mock_service:
            mock_service.return_value.transcribe.return_value = [
                TranscriptionResult(text="Hello world", confidence=0.95)
            ]
            
            response = self.app.post(
                '/transcribe',
                data={'audio': (self.test_audio_data, 'test.wav')}
            )
            
            self.assertEqual(response.status_code, 200)
            data = json.loads(response.data)
            self.assertIn('transcription', data)
    
    def test_transcribe_endpoint_invalid_file(self):
        """Test transcription with invalid file."""
        response = self.app.post(
            '/transcribe',
            data={'audio': (b'invalid', 'test.txt')}
        )
        
        self.assertEqual(response.status_code, 400)
        data = json.loads(response.data)
        self.assertIn('error', data)
    
    def _create_test_audio(self):
        """Create test audio data."""
        # Implementation for creating test audio
        pass
```

### Test Categories

**Unit Tests:**
- Individual function testing
- Mock external dependencies
- Fast execution (< 1 second)
- High coverage (> 90%)

**Integration Tests:**
- API endpoint testing
- End-to-end workflows
- Real model interaction
- Database operations

**Performance Tests:**
- Response time testing
- Memory usage testing
- Load testing
- Benchmarking

### Running Tests

```bash
# Run all tests
python3 -m pytest tests/ -v

# Run specific test file
python3 -m pytest tests/test_api.py -v

# Run with coverage
python3 -m pytest tests/ --cov=api --cov-report=html

# Run performance tests
python3 -m pytest tests/test_performance.py -v

# Run security tests
python3 -m pytest tests/test_security.py -v
```

## 🔍 Code Review Process

### Review Checklist

**Code Quality:**
- [ ] Code follows style guidelines
- [ ] Type hints are used appropriately
- [ ] Error handling is comprehensive
- [ ] Logging is appropriate
- [ ] No hardcoded values

**Testing:**
- [ ] Unit tests are included
- [ ] Integration tests are included
- [ ] Tests pass consistently
- [ ] Test coverage is adequate
- [ ] Edge cases are covered

**Documentation:**
- [ ] Docstrings are complete
- [ ] README is updated if needed
- [ ] API documentation is updated
- [ ] Comments explain complex logic

**Security:**
- [ ] Input validation is implemented
- [ ] No security vulnerabilities
- [ ] Sensitive data is handled properly
- [ ] Authentication/authorization is correct

**Performance:**
- [ ] No performance regressions
- [ ] Memory usage is reasonable
- [ ] Database queries are optimized
- [ ] Caching is used appropriately

### Review Comments

**Good review comments:**
```markdown
Great work! A few suggestions:

1. **Security**: Consider adding input validation for the filename parameter to prevent path traversal attacks.

2. **Performance**: The current implementation loads the entire file into memory. For large files, consider streaming.

3. **Error Handling**: Add specific error handling for the case when the model fails to load.

4. **Testing**: Add a test case for the edge case when audio_data is empty.

5. **Documentation**: The docstring could be more detailed about the expected format of audio_data.

Overall, this is a solid implementation. The code is clean and well-structured.
```

## 🚀 Release Process

### Version Management

**Semantic Versioning:**
- MAJOR.MINOR.PATCH
- MAJOR: Breaking changes
- MINOR: New features, backward compatible
- PATCH: Bug fixes, backward compatible

**Release Checklist:**
- [ ] All tests pass
- [ ] Documentation is updated
- [ ] Changelog is updated
- [ ] Version is bumped
- [ ] Release notes are written
- [ ] Docker images are built
- [ ] GitHub release is created

### Changelog Format

```markdown
# Changelog

## [1.2.0] - 2024-01-15

### Added
- New batch transcription endpoint
- Support for additional audio formats
- Prometheus metrics integration

### Changed
- Improved error handling for invalid audio files
- Updated API response format

### Fixed
- Memory leak in long-running processes
- Incorrect confidence scores for short audio

### Security
- Added input validation for file uploads
- Fixed potential path traversal vulnerability
```

## 🤝 Community Guidelines

### Code of Conduct

**Be Respectful:**
- Treat all contributors with respect
- Use inclusive language
- Be patient with newcomers
- Provide constructive feedback

**Be Collaborative:**
- Help others learn and grow
- Share knowledge and resources
- Participate in discussions
- Mentor new contributors

**Be Professional:**
- Follow project guidelines
- Respond to issues and PRs promptly
- Maintain high code quality
- Respect project decisions

### Communication

**GitHub Issues:**
- Use clear, descriptive titles
- Provide sufficient context
- Respond to follow-up questions
- Close issues when resolved

**Pull Requests:**
- Write clear descriptions
- Reference related issues
- Respond to review comments
- Keep PRs focused and small

**Discussions:**
- Be open to different perspectives
- Provide evidence for claims
- Stay on topic
- Respect differing opinions

## 🔗 Resources

### Documentation
- [API Reference](API-Reference) - Complete API documentation
- [Development Guide](Development-Guide) - Development setup
- [Testing Guide](Testing-Guide) - Testing best practices
- [Performance Guide](Performance-Guide) - Performance optimization

### Tools
- [Black](https://black.readthedocs.io/) - Code formatting
- [Flake8](https://flake8.pycqa.org/) - Linting
- [MyPy](https://mypy.readthedocs.io/) - Type checking
- [Pytest](https://docs.pytest.org/) - Testing framework

### Community
- [GitHub Issues](https://github.com/your-repo/issues) - Bug reports and feature requests
- [GitHub Discussions](https://github.com/your-repo/discussions) - Community discussions
- [Contributor Guidelines](https://github.com/your-repo/blob/main/CONTRIBUTING.md) - This guide

## 📞 Getting Help

**Before asking for help:**
1. Check the documentation
2. Search existing issues
3. Try to reproduce the problem
4. Provide minimal reproduction steps

**When asking for help:**
- Be specific about the problem
- Include error messages and logs
- Describe your environment
- Show what you've tried

**Where to get help:**
- GitHub Issues for bugs and feature requests
- GitHub Discussions for general questions
- Documentation for usage questions
- Code reviews for implementation help

Thank you for contributing to SenseVoiceSmall-RKNN2-API! 🎉 