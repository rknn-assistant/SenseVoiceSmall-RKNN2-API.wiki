# Security Guide

This guide covers security best practices, authentication, and security considerations for SenseVoiceSmall-RKNN2-API.

## 🔒 Security Overview

### Security Principles

**Defense in Depth:**
- Multiple layers of security controls
- Network, application, and data security
- Regular security assessments

**Least Privilege:**
- Minimal required permissions
- Principle of least access
- Regular permission reviews

**Security by Design:**
- Security built into architecture
- Secure coding practices
- Regular security updates

## 🛡️ Network Security

### Firewall Configuration

```bash
# UFW firewall setup
sudo ufw enable
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Essential services
sudo ufw allow ssh
sudo ufw allow 80/tcp   # HTTP
sudo ufw allow 443/tcp  # HTTPS

# API access (restrict to specific IPs)
sudo ufw allow from 192.168.1.0/24 to any port 8080
sudo ufw allow from 10.0.0.0/8 to any port 8080

# Monitoring ports (internal only)
sudo ufw allow from 127.0.0.1 to any port 9090  # Prometheus
sudo ufw allow from 127.0.0.1 to any port 3000  # Grafana

# Status check
sudo ufw status verbose
```

### Network Segmentation

```yaml
# docker-compose.security.yml
version: '3.8'

networks:
  public:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
  private:
    driver: bridge
    internal: true
    ipam:
      config:
        - subnet: 172.21.0.0/16
  monitoring:
    driver: bridge
    internal: true
    ipam:
      config:
        - subnet: 172.22.0.0/16

services:
  nginx:
    networks:
      - public
    ports:
      - "80:80"
      - "443:443"

  sensevoice:
    networks:
      - private
    expose:
      - "8080"

  prometheus:
    networks:
      - monitoring
    expose:
      - "9090"

  grafana:
    networks:
      - monitoring
    expose:
      - "3000"
```

### SSL/TLS Configuration

```nginx
# nginx/ssl.conf
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384;
ssl_prefer_server_ciphers off;
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
ssl_stapling on;
ssl_stapling_verify on;

# Security headers
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload";
add_header X-Frame-Options DENY;
add_header X-Content-Type-Options nosniff;
add_header X-XSS-Protection "1; mode=block";
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';";
add_header Referrer-Policy "strict-origin-when-cross-origin";
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()";
```

## 🔐 Authentication & Authorization

### API Key Authentication

```python
# api/auth.py
import os
import hashlib
import hmac
from functools import wraps
from flask import request, jsonify

API_KEYS = {
    'client1': 'sk-1234567890abcdef',
    'client2': 'sk-0987654321fedcba'
}

def require_api_key(f):
    @wraps(f)
    def decorated_function(*args, **kwargs):
        api_key = request.headers.get('X-API-Key')
        if not api_key:
            return jsonify({'error': 'API key required'}), 401
        
        if api_key not in API_KEYS.values():
            return jsonify({'error': 'Invalid API key'}), 401
        
        return f(*args, **kwargs)
    return decorated_function

@app.route('/transcribe', methods=['POST'])
@require_api_key
def transcribe():
    # Implementation
    pass
```

### Rate Limiting

```python
# api/rate_limit.py
from flask import request, jsonify
from functools import wraps
import time
import redis

redis_client = redis.Redis(host='localhost', port=6379, db=0)

def rate_limit(requests_per_minute=60):
    def decorator(f):
        @wraps(f)
        def decorated_function(*args, **kwargs):
            client_ip = request.remote_addr
            key = f"rate_limit:{client_ip}"
            
            # Check current requests
            current = redis_client.get(key)
            if current and int(current) >= requests_per_minute:
                return jsonify({'error': 'Rate limit exceeded'}), 429
            
            # Increment counter
            pipe = redis_client.pipeline()
            pipe.incr(key)
            pipe.expire(key, 60)
            pipe.execute()
            
            return f(*args, **kwargs)
        return decorated_function
    return decorator

@app.route('/transcribe', methods=['POST'])
@rate_limit(requests_per_minute=30)
def transcribe():
    # Implementation
    pass
```

### JWT Authentication

```python
# api/jwt_auth.py
import jwt
import datetime
from functools import wraps
from flask import request, jsonify

SECRET_KEY = os.environ.get('JWT_SECRET_KEY', 'your-secret-key')

def create_token(user_id, expires_in=3600):
    payload = {
        'user_id': user_id,
        'exp': datetime.datetime.utcnow() + datetime.timedelta(seconds=expires_in),
        'iat': datetime.datetime.utcnow()
    }
    return jwt.encode(payload, SECRET_KEY, algorithm='HS256')

def verify_token(token):
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=['HS256'])
        return payload['user_id']
    except jwt.ExpiredSignatureError:
        return None
    except jwt.InvalidTokenError:
        return None

def require_jwt(f):
    @wraps(f)
    def decorated_function(*args, **kwargs):
        token = request.headers.get('Authorization')
        if not token or not token.startswith('Bearer '):
            return jsonify({'error': 'JWT token required'}), 401
        
        token = token.split(' ')[1]
        user_id = verify_token(token)
        if not user_id:
            return jsonify({'error': 'Invalid or expired token'}), 401
        
        request.user_id = user_id
        return f(*args, **kwargs)
    return decorated_function
```

## 🔒 Application Security

### Input Validation

```python
# api/validation.py
import re
from werkzeug.utils import secure_filename
from flask import request, jsonify

ALLOWED_EXTENSIONS = {'wav', 'flac', 'mp3', 'ogg'}
MAX_FILE_SIZE = 100 * 1024 * 1024  # 100MB

def validate_audio_file(file):
    """Validate uploaded audio file."""
    if not file:
        return False, "No file provided"
    
    # Check file extension
    if not allowed_file(file.filename):
        return False, "File type not allowed"
    
    # Check file size
    if file.content_length > MAX_FILE_SIZE:
        return False, "File too large"
    
    # Check filename security
    filename = secure_filename(file.filename)
    if not filename:
        return False, "Invalid filename"
    
    return True, filename

def allowed_file(filename):
    return '.' in filename and \
           filename.rsplit('.', 1)[1].lower() in ALLOWED_EXTENSIONS

def validate_language(language):
    """Validate language parameter."""
    valid_languages = ['en', 'es', 'fr', 'de', 'it', 'pt', 'ru', 'zh', 'ja', 'ko']
    return language in valid_languages

@app.route('/transcribe', methods=['POST'])
def transcribe():
    if 'audio' not in request.files:
        return jsonify({'error': 'No audio file'}), 400
    
    file = request.files['audio']
    is_valid, result = validate_audio_file(file)
    
    if not is_valid:
        return jsonify({'error': result}), 400
    
    # Continue with processing
    pass
```

### SQL Injection Prevention

```python
# api/database.py
import sqlite3
from contextlib import contextmanager

@contextmanager
def get_db_connection():
    conn = sqlite3.connect('sensevoice.db')
    conn.row_factory = sqlite3.Row
    try:
        yield conn
    finally:
        conn.close()

def log_transcription(user_id, filename, duration, success):
    """Log transcription request safely."""
    with get_db_connection() as conn:
        cursor = conn.cursor()
        cursor.execute(
            "INSERT INTO transcriptions (user_id, filename, duration, success, timestamp) VALUES (?, ?, ?, ?, datetime('now'))",
            (user_id, filename, duration, success)
        )
        conn.commit()

def get_user_transcriptions(user_id, limit=10):
    """Get user transcriptions safely."""
    with get_db_connection() as conn:
        cursor = conn.cursor()
        cursor.execute(
            "SELECT * FROM transcriptions WHERE user_id = ? ORDER BY timestamp DESC LIMIT ?",
            (user_id, limit)
        )
        return cursor.fetchall()
```

### XSS Prevention

```python
# api/security.py
import html
import bleach

def sanitize_text(text):
    """Sanitize text to prevent XSS."""
    if not text:
        return ""
    
    # HTML escape
    text = html.escape(text)
    
    # Remove dangerous tags
    allowed_tags = ['p', 'br', 'strong', 'em']
    text = bleach.clean(text, tags=allowed_tags, strip=True)
    
    return text

def sanitize_filename(filename):
    """Sanitize filename to prevent path traversal."""
    import os
    filename = os.path.basename(filename)
    filename = re.sub(r'[^\w\-_\.]', '', filename)
    return filename
```

## 🔐 Data Security

### Encryption at Rest

```python
# api/encryption.py
from cryptography.fernet import Fernet
import base64
import os

class DataEncryption:
    def __init__(self):
        self.key = os.environ.get('ENCRYPTION_KEY')
        if not self.key:
            self.key = Fernet.generate_key()
            print(f"Generated new encryption key: {self.key.decode()}")
        self.cipher = Fernet(self.key)
    
    def encrypt_data(self, data):
        """Encrypt sensitive data."""
        if isinstance(data, str):
            data = data.encode()
        return self.cipher.encrypt(data)
    
    def decrypt_data(self, encrypted_data):
        """Decrypt sensitive data."""
        return self.cipher.decrypt(encrypted_data).decode()

# Usage
encryption = DataEncryption()
encrypted_text = encryption.encrypt_data("sensitive data")
decrypted_text = encryption.decrypt_data(encrypted_text)
```

### Secure File Handling

```python
# api/file_security.py
import os
import hashlib
import tempfile
from werkzeug.utils import secure_filename

class SecureFileHandler:
    def __init__(self, upload_folder, max_size=100*1024*1024):
        self.upload_folder = upload_folder
        self.max_size = max_size
        self.allowed_extensions = {'wav', 'flac', 'mp3', 'ogg'}
    
    def save_file_securely(self, file):
        """Save uploaded file securely."""
        # Validate file
        if not self._is_valid_file(file):
            raise ValueError("Invalid file")
        
        # Generate secure filename
        filename = secure_filename(file.filename)
        timestamp = int(time.time())
        hash_suffix = hashlib.md5(f"{filename}{timestamp}".encode()).hexdigest()[:8]
        safe_filename = f"{timestamp}_{hash_suffix}_{filename}"
        
        # Save to temporary location first
        with tempfile.NamedTemporaryFile(delete=False) as temp_file:
            file.save(temp_file.name)
            
            # Verify file integrity
            if not self._verify_file_integrity(temp_file.name):
                os.unlink(temp_file.name)
                raise ValueError("File integrity check failed")
            
            # Move to final location
            final_path = os.path.join(self.upload_folder, safe_filename)
            os.rename(temp_file.name, final_path)
            
            return final_path
    
    def _is_valid_file(self, file):
        """Check if file is valid."""
        if not file or not file.filename:
            return False
        
        extension = file.filename.rsplit('.', 1)[1].lower()
        if extension not in self.allowed_extensions:
            return False
        
        if file.content_length > self.max_size:
            return False
        
        return True
    
    def _verify_file_integrity(self, file_path):
        """Verify file integrity."""
        try:
            # Check file size
            if os.path.getsize(file_path) > self.max_size:
                return False
            
            # Check file header
            with open(file_path, 'rb') as f:
                header = f.read(12)
                # Verify audio file headers
                if not any(header.startswith(sig) for sig in [b'RIFF', b'fLaC', b'ID3', b'OggS']):
                    return False
            
            return True
        except Exception:
            return False
```

## 🔍 Security Monitoring

### Security Logging

```python
# api/security_logging.py
import logging
import json
from datetime import datetime
from flask import request, g

class SecurityLogger:
    def __init__(self):
        self.logger = logging.getLogger('security')
        handler = logging.FileHandler('/var/log/sensevoice/security.log')
        formatter = logging.Formatter(
            '%(asctime)s %(levelname)s %(message)s'
        )
        handler.setFormatter(formatter)
        self.logger.addHandler(handler)
        self.logger.setLevel(logging.INFO)
    
    def log_request(self, request, response, duration):
        """Log security-relevant request information."""
        log_data = {
            'timestamp': datetime.utcnow().isoformat(),
            'ip_address': request.remote_addr,
            'user_agent': request.headers.get('User-Agent', ''),
            'method': request.method,
            'path': request.path,
            'status_code': response.status_code,
            'duration': duration,
            'content_length': request.content_length,
            'headers': dict(request.headers)
        }
        
        # Remove sensitive headers
        sensitive_headers = ['authorization', 'cookie', 'x-api-key']
        for header in sensitive_headers:
            log_data['headers'].pop(header.lower(), None)
        
        self.logger.info(json.dumps(log_data))
    
    def log_security_event(self, event_type, details):
        """Log security events."""
        log_data = {
            'timestamp': datetime.utcnow().isoformat(),
            'event_type': event_type,
            'ip_address': request.remote_addr,
            'details': details
        }
        self.logger.warning(json.dumps(log_data))

# Usage
security_logger = SecurityLogger()

@app.after_request
def log_request(response):
    duration = time.time() - g.start_time
    security_logger.log_request(request, response, duration)
    return response

@app.before_request
def start_timer():
    g.start_time = time.time()
```

### Intrusion Detection

```python
# api/intrusion_detection.py
import re
from collections import defaultdict
import time

class IntrusionDetector:
    def __init__(self):
        self.failed_attempts = defaultdict(list)
        self.suspicious_patterns = [
            r'\.\./',  # Path traversal
            r'<script',  # XSS
            r'union\s+select',  # SQL injection
            r'exec\s*\(',  # Command injection
        ]
        self.max_failed_attempts = 5
        self.block_duration = 300  # 5 minutes
    
    def check_request(self, request):
        """Check request for suspicious activity."""
        # Check for suspicious patterns
        for pattern in self.suspicious_patterns:
            if re.search(pattern, str(request.data), re.IGNORECASE):
                return False, "Suspicious pattern detected"
        
        # Check for excessive failed attempts
        client_ip = request.remote_addr
        current_time = time.time()
        
        # Clean old attempts
        self.failed_attempts[client_ip] = [
            attempt for attempt in self.failed_attempts[client_ip]
            if current_time - attempt < self.block_duration
        ]
        
        # Check if client is blocked
        if len(self.failed_attempts[client_ip]) >= self.max_failed_attempts:
            return False, "Too many failed attempts"
        
        return True, "Request allowed"
    
    def record_failed_attempt(self, client_ip):
        """Record a failed authentication attempt."""
        self.failed_attempts[client_ip].append(time.time())

# Usage
intrusion_detector = IntrusionDetector()

@app.before_request
def check_security():
    is_allowed, reason = intrusion_detector.check_request(request)
    if not is_allowed:
        security_logger.log_security_event('blocked_request', reason)
        return jsonify({'error': 'Request blocked'}), 403
```

## 🔧 Security Configuration

### Environment Variables

```bash
# .env.security
# Security settings
JWT_SECRET_KEY=your-super-secret-jwt-key-here
ENCRYPTION_KEY=your-encryption-key-here
API_KEYS=sk-1234567890abcdef,sk-0987654321fedcba

# Rate limiting
RATE_LIMIT_REQUESTS_PER_MINUTE=60
RATE_LIMIT_BURST_SIZE=20

# File upload
MAX_FILE_SIZE=104857600
ALLOWED_EXTENSIONS=wav,flac,mp3,ogg

# Session security
SESSION_COOKIE_SECURE=true
SESSION_COOKIE_HTTPONLY=true
SESSION_COOKIE_SAMESITE=strict

# CORS settings
CORS_ORIGINS=https://yourdomain.com,https://api.yourdomain.com
```

### Security Headers

```python
# api/security_headers.py
from flask import Flask

def configure_security_headers(app):
    """Configure security headers."""
    
    @app.after_request
    def add_security_headers(response):
        response.headers['X-Content-Type-Options'] = 'nosniff'
        response.headers['X-Frame-Options'] = 'DENY'
        response.headers['X-XSS-Protection'] = '1; mode=block'
        response.headers['Strict-Transport-Security'] = 'max-age=31536000; includeSubDomains; preload'
        response.headers['Content-Security-Policy'] = "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';"
        response.headers['Referrer-Policy'] = 'strict-origin-when-cross-origin'
        response.headers['Permissions-Policy'] = 'geolocation=(), microphone=(), camera=()'
        return response

# Usage
configure_security_headers(app)
```

## 🔍 Security Testing

### Security Test Suite

```python
# tests/test_security.py
import unittest
import json
from api.app import app

class SecurityTestCase(unittest.TestCase):
    def setUp(self):
        self.app = app.test_client()
        self.app.testing = True
    
    def test_sql_injection_prevention(self):
        """Test SQL injection prevention."""
        payload = "'; DROP TABLE users; --"
        response = self.app.post('/transcribe', data={'text': payload})
        self.assertNotIn('error', response.data.decode())
    
    def test_xss_prevention(self):
        """Test XSS prevention."""
        payload = "<script>alert('xss')</script>"
        response = self.app.post('/transcribe', data={'text': payload})
        self.assertNotIn('<script>', response.data.decode())
    
    def test_path_traversal_prevention(self):
        """Test path traversal prevention."""
        payload = "../../../etc/passwd"
        response = self.app.post('/transcribe', data={'filename': payload})
        self.assertNotIn('root:', response.data.decode())
    
    def test_rate_limiting(self):
        """Test rate limiting."""
        for _ in range(65):  # Exceed rate limit
            response = self.app.post('/transcribe', data={'text': 'test'})
        
        self.assertEqual(response.status_code, 429)
    
    def test_authentication_required(self):
        """Test authentication requirement."""
        response = self.app.post('/transcribe', data={'text': 'test'})
        self.assertEqual(response.status_code, 401)

if __name__ == '__main__':
    unittest.main()
```

## 🔗 Related Documentation

- [Installation Guide](Installation-Guide) - Secure installation
- [Deployment Guide](Deployment-Guide) - Production security
- [Troubleshooting](Troubleshooting) - Security issues
- [API Reference](API-Reference) - Security endpoints
- [Development Guide](Development-Guide) - Secure development 