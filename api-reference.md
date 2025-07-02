# API Reference

The SenseVoiceSmall-RKNN2-API provides a comprehensive REST API for speech-to-text transcription with advanced features like emotion detection and language identification.

## 🔗 Base URL

```
http://localhost:8080
```

## 📋 API Endpoints Overview

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | System health check |
| `/transcribe` | POST | Single audio transcription |
| `/transcribe/batch` | POST | Batch audio transcription |
| `/languages` | GET | Supported languages |
| `/config` | GET | API configuration |
| `/metrics` | GET | Prometheus metrics |

## 🔍 Health Check

### GET `/health`

Check the health status of the API and system resources.

**Response:**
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

**Status Codes:**
- `200` - System healthy
- `503` - System unhealthy (models not loaded, etc.)

## 🎤 Single Transcription

### POST `/transcribe`

Transcribe a single audio file with optional features.

**Request:**
```bash
curl -X POST http://localhost:8080/transcribe \
  -F "audio=@audio.wav" \
  -F "language=en" \
  -F "enable_emotion_detection=true" \
  -F "enable_language_detection=true"
```

**Form Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `audio` | File | Required | Audio file (WAV, FLAC, MP3, OGG) |
| `language` | String | `auto` | Language code or `auto` for detection |
| `enable_emotion_detection` | Boolean | `true` | Enable emotion detection |
| `enable_language_detection` | Boolean | `true` | Enable language detection |
| `use_itn` | Boolean | `false` | Enable inverse text normalization |
| `speech_scale` | Float | `0.5` | Input data scaling ratio |

**Response:**
```json
{
  "success": true,
  "results": [
    {
      "text": "Hello world",
      "language": "en",
      "emotion": "NEUTRAL",
      "start_time": 0.0,
      "end_time": 1.0,
      "processing_time": 0.1
    }
  ],
  "total_segments": 1,
  "total_processing_time": 0.5
}
```

**Error Response:**
```json
{
  "error": "No audio file provided"
}
```

## 📦 Batch Transcription

### POST `/transcribe/batch`

Process multiple audio files concurrently.

**Request:**
```bash
curl -X POST http://localhost:8080/transcribe/batch \
  -F "audio_files=@file1.wav" \
  -F "audio_files=@file2.wav" \
  -F "language=en"
```

**Form Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `audio_files` | File[] | Required | Multiple audio files |
| `language` | String | `auto` | Language code or `auto` |
| `enable_emotion_detection` | Boolean | `true` | Enable emotion detection |
| `enable_language_detection` | Boolean | `true` | Enable language detection |
| `use_itn` | Boolean | `false` | Enable inverse text normalization |
| `speech_scale` | Float | `0.5` | Input data scaling ratio |

**Response:**
```json
{
  "success": true,
  "batch_results": [
    {
      "filename": "file1.wav",
      "success": true,
      "results": [
        {
          "text": "Hello world",
          "language": "en",
          "emotion": "NEUTRAL",
          "start_time": 0.0,
          "end_time": 1.0,
          "processing_time": 0.1
        }
      ]
    },
    {
      "filename": "file2.wav",
      "success": true,
      "results": [
        {
          "text": "Goodbye world",
          "language": "en",
          "emotion": "SAD",
          "start_time": 0.0,
          "end_time": 1.0,
          "processing_time": 0.1
        }
      ]
    }
  ],
  "total_files": 2,
  "successful_files": 2,
  "total_processing_time": 1.2
}
```

## 🌍 Supported Languages

### GET `/languages`

Get list of supported languages and their codes.

**Response:**
```json
{
  "languages": ["auto", "zh", "en", "yue", "ja", "ko"],
  "language_codes": {
    "auto": 0,
    "zh": 3,
    "en": 4,
    "yue": 7,
    "ja": 11,
    "ko": 12
  }
}
```

## ⚙️ Configuration

### GET `/config`

Get current API configuration and feature flags.

**Response:**
```json
{
  "features": {
    "emotion_detection": true,
    "language_detection": true,
    "speaker_diarization": false,
    "inverse_text_normalization": true
  },
  "supported_formats": ["wav", "flac", "mp3", "ogg"],
  "max_file_size_mb": 100,
  "max_batch_size": 10
}
```

## 📊 Metrics

### GET `/metrics`

Get Prometheus metrics for monitoring.

**Response:**
```
# HELP sensevoice_requests_total Total requests
# TYPE sensevoice_requests_total counter
sensevoice_requests_total{endpoint="/health",method="GET"} 15

# HELP sensevoice_request_duration_seconds Request latency
# TYPE sensevoice_request_duration_seconds histogram
sensevoice_request_duration_seconds_bucket{endpoint="/transcribe",le="0.1"} 5
sensevoice_request_duration_seconds_bucket{endpoint="/transcribe",le="0.5"} 12

# HELP sensevoice_transcription_duration_seconds Transcription processing time
# TYPE sensevoice_transcription_duration_seconds histogram
sensevoice_transcription_duration_seconds_bucket{le="0.1"} 3
sensevoice_transcription_duration_seconds_bucket{le="0.5"} 8

# HELP sensevoice_audio_duration_seconds Audio duration processed
# TYPE sensevoice_audio_duration_seconds histogram
sensevoice_audio_duration_seconds_bucket{le="10"} 5
sensevoice_audio_duration_seconds_bucket{le="30"} 12

# HELP sensevoice_active_requests Number of active requests
# TYPE sensevoice_active_requests gauge
sensevoice_active_requests 2

# HELP sensevoice_model_load_time_seconds Model loading time
# TYPE sensevoice_model_load_time_seconds histogram
sensevoice_model_load_time_seconds_bucket{le="1"} 1
sensevoice_model_load_time_seconds_bucket{le="5"} 1
```

## 🔧 Language Codes

| Language | Code | Description |
|----------|------|-------------|
| `auto` | 0 | Automatic language detection |
| `zh` | 3 | Chinese (Mandarin) |
| `en` | 4 | English |
| `yue` | 7 | Cantonese |
| `ja` | 11 | Japanese |
| `ko` | 12 | Korean |

## 😊 Emotion Types

| Emotion | Description |
|---------|-------------|
| `NEUTRAL` | Neutral speech |
| `SAD` | Sad or melancholic |
| `HAPPY` | Happy or joyful |
| `ANGRY` | Angry or frustrated |
| `FEAR` | Fearful or anxious |
| `SURPRISE` | Surprised or shocked |

## 📝 Request Examples

### Python Example
```python
import requests
import json

# Single transcription
def transcribe_audio(file_path, language='auto', enable_emotion=True):
    with open(file_path, 'rb') as f:
        response = requests.post('http://localhost:8080/transcribe', 
            files={'audio': f},
            data={
                'language': language,
                'enable_emotion_detection': str(enable_emotion).lower(),
                'enable_language_detection': 'true'
            }
        )
        return response.json()

# Usage
result = transcribe_audio('audio.wav', language='en')
print(f"Transcribed text: {result['results'][0]['text']}")
print(f"Language: {result['results'][0]['language']}")
print(f"Emotion: {result['results'][0]['emotion']}")

# Batch transcription
def transcribe_batch(file_paths, language='auto'):
    files = [('audio_files', open(path, 'rb')) for path in file_paths]
    response = requests.post('http://localhost:8080/transcribe/batch',
        files=files,
        data={'language': language}
    )
    return response.json()

# Usage
results = transcribe_batch(['file1.wav', 'file2.wav'])
for result in results['batch_results']:
    print(f"File: {result['filename']}")
    print(f"Text: {result['results'][0]['text']}")
```

### JavaScript/Node.js Example
```javascript
const FormData = require('form-data');
const fs = require('fs');

// Single transcription
async function transcribeAudio(filePath, language = 'auto', enableEmotion = true) {
    const formData = new FormData();
    formData.append('audio', fs.createReadStream(filePath));
    formData.append('language', language);
    formData.append('enable_emotion_detection', enableEmotion.toString());
    formData.append('enable_language_detection', 'true');

    const response = await fetch('http://localhost:8080/transcribe', {
        method: 'POST',
        body: formData
    });
    
    return await response.json();
}

// Usage
transcribeAudio('audio.wav', 'en')
    .then(result => {
        console.log('Transcribed text:', result.results[0].text);
        console.log('Language:', result.results[0].language);
        console.log('Emotion:', result.results[0].emotion);
    })
    .catch(error => console.error('Error:', error));

// Batch transcription
async function transcribeBatch(filePaths, language = 'auto') {
    const formData = new FormData();
    
    filePaths.forEach(filePath => {
        formData.append('audio_files', fs.createReadStream(filePath));
    });
    
    formData.append('language', language);

    const response = await fetch('http://localhost:8080/transcribe/batch', {
        method: 'POST',
        body: formData
    });
    
    return await response.json();
}
```

### cURL Examples
```bash
# Single transcription
curl -X POST http://localhost:8080/transcribe \
  -F "audio=@audio.wav" \
  -F "language=en" \
  -F "enable_emotion_detection=true" \
  -F "enable_language_detection=true"

# Batch transcription
curl -X POST http://localhost:8080/transcribe/batch \
  -F "audio_files=@file1.wav" \
  -F "audio_files=@file2.wav" \
  -F "language=en"

# Health check
curl http://localhost:8080/health

# Get supported languages
curl http://localhost:8080/languages

# Get metrics
curl http://localhost:8080/metrics
```

### Go Example
```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "io"
    "mime/multipart"
    "net/http"
    "os"
)

type TranscriptionResult struct {
    Success bool `json:"success"`
    Results []struct {
        Text     string  `json:"text"`
        Language string  `json:"language"`
        Emotion  string  `json:"emotion"`
    } `json:"results"`
}

func transcribeAudio(filePath, language string) (*TranscriptionResult, error) {
    file, err := os.Open(filePath)
    if err != nil {
        return nil, err
    }
    defer file.Close()

    var buf bytes.Buffer
    writer := multipart.NewWriter(&buf)
    
    part, err := writer.CreateFormFile("audio", filePath)
    if err != nil {
        return nil, err
    }
    
    _, err = io.Copy(part, file)
    if err != nil {
        return nil, err
    }
    
    writer.WriteField("language", language)
    writer.WriteField("enable_emotion_detection", "true")
    writer.Close()

    resp, err := http.Post("http://localhost:8080/transcribe", writer.FormDataContentType(), &buf)
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()

    var result TranscriptionResult
    err = json.NewDecoder(resp.Body).Decode(&result)
    return &result, err
}

func main() {
    result, err := transcribeAudio("audio.wav", "en")
    if err != nil {
        fmt.Printf("Error: %v\n", err)
        return
    }
    
    fmt.Printf("Transcribed text: %s\n", result.Results[0].Text)
    fmt.Printf("Language: %s\n", result.Results[0].Language)
    fmt.Printf("Emotion: %s\n", result.Results[0].Emotion)
}
```

### Java Example
```java
import java.io.File;
import java.io.IOException;
import okhttp3.*;

public class SenseVoiceClient {
    private final OkHttpClient client = new OkHttpClient();
    private final String baseUrl = "http://localhost:8080";

    public String transcribeAudio(String filePath, String language) throws IOException {
        File audioFile = new File(filePath);
        
        RequestBody requestBody = new MultipartBody.Builder()
            .setType(MultipartBody.FORM)
            .addFormDataPart("audio", audioFile.getName(),
                RequestBody.create(MediaType.parse("audio/wav"), audioFile))
            .addFormDataPart("language", language)
            .addFormDataPart("enable_emotion_detection", "true")
            .build();

        Request request = new Request.Builder()
            .url(baseUrl + "/transcribe")
            .post(requestBody)
            .build();

        try (Response response = client.newCall(request).execute()) {
            return response.body().string();
        }
    }

    public static void main(String[] args) {
        SenseVoiceClient client = new SenseVoiceClient();
        try {
            String result = client.transcribeAudio("audio.wav", "en");
            System.out.println("Transcription result: " + result);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

## ⚠️ Error Handling

### Common Error Codes

| Status Code | Error | Description |
|-------------|-------|-------------|
| `400` | `No audio file provided` | Missing audio file |
| `400` | `No audio file selected` | Empty file upload |
| `400` | `No audio files provided` | Missing files in batch |
| `500` | Various | Internal server error |

### Error Response Format
```json
{
  "error": "Error description"
}
```

## 🔒 Rate Limiting

Currently, no rate limiting is implemented. Consider implementing rate limiting for production deployments.

## 📈 Performance Notes

- **Processing Speed**: ~10.8x real-time (RTF: 0.093)
- **Concurrent Requests**: Limited by thread pool (4 workers)
- **File Size Limit**: 100MB per file
- **Batch Size Limit**: 10 files per batch
- **Timeout**: 5 minutes per file in batch processing

## 🔗 Integration Examples

### Real-world Integration Scenarios

**1. Call Center Analytics**
```python
import requests
import json
from datetime import datetime

class CallCenterAnalytics:
    def __init__(self, api_url):
        self.api_url = api_url
    
    def analyze_call(self, audio_file, call_id):
        """Analyze a call center conversation."""
        result = self.transcribe_audio(audio_file)
        
        analysis = {
            'call_id': call_id,
            'timestamp': datetime.now().isoformat(),
            'transcription': result['results'][0]['text'],
            'language': result['results'][0]['language'],
            'emotion': result['results'][0]['emotion'],
            'duration': result['results'][0]['end_time'] - result['results'][0]['start_time'],
            'processing_time': result['total_processing_time']
        }
        
        return analysis
    
    def transcribe_audio(self, audio_file):
        with open(audio_file, 'rb') as f:
            response = requests.post(f'{self.api_url}/transcribe',
                files={'audio': f},
                data={'enable_emotion_detection': 'true'}
            )
            return response.json()

# Usage
analytics = CallCenterAnalytics('http://localhost:8080')
call_analysis = analytics.analyze_call('call_001.wav', 'CALL_001')
print(json.dumps(call_analysis, indent=2))
```

**2. Multi-language Content Processing**
```python
import os
import requests
from pathlib import Path

class MultiLanguageProcessor:
    def __init__(self, api_url):
        self.api_url = api_url
    
    def process_directory(self, directory_path):
        """Process all audio files in a directory."""
        results = {}
        
        for audio_file in Path(directory_path).glob('*.wav'):
            try:
                result = self.transcribe_audio(str(audio_file))
                results[audio_file.name] = {
                    'success': result['success'],
                    'text': result['results'][0]['text'],
                    'language': result['results'][0]['language'],
                    'emotion': result['results'][0]['emotion']
                }
            except Exception as e:
                results[audio_file.name] = {
                    'success': False,
                    'error': str(e)
                }
        
        return results
    
    def transcribe_audio(self, audio_file):
        with open(audio_file, 'rb') as f:
            response = requests.post(f'{self.api_url}/transcribe',
                files={'audio': f},
                data={'language': 'auto'}
            )
            return response.json()

# Usage
processor = MultiLanguageProcessor('http://localhost:8080')
results = processor.process_directory('./audio_files/')
for filename, result in results.items():
    print(f"{filename}: {result['language']} - {result['text'][:50]}...")
```

**3. Real-time Transcription Service**
```python
import asyncio
import aiohttp
import json
from typing import List

class RealTimeTranscriptionService:
    def __init__(self, api_url):
        self.api_url = api_url
    
    async def transcribe_audio_chunks(self, audio_chunks: List[bytes]):
        """Transcribe multiple audio chunks concurrently."""
        async with aiohttp.ClientSession() as session:
            tasks = []
            for i, chunk in enumerate(audio_chunks):
                task = self.transcribe_chunk(session, chunk, i)
                tasks.append(task)
            
            results = await asyncio.gather(*tasks, return_exceptions=True)
            return results
    
    async def transcribe_chunk(self, session, audio_chunk, chunk_id):
        """Transcribe a single audio chunk."""
        data = aiohttp.FormData()
        data.add_field('audio', audio_chunk, filename=f'chunk_{chunk_id}.wav')
        data.add_field('language', 'auto')
        
        async with session.post(f'{self.api_url}/transcribe', data=data) as response:
            return await response.json()

# Usage
async def main():
    service = RealTimeTranscriptionService('http://localhost:8080')
    
    # Simulate audio chunks
    audio_chunks = [b'audio_chunk_1', b'audio_chunk_2', b'audio_chunk_3']
    
    results = await service.transcribe_audio_chunks(audio_chunks)
    for i, result in enumerate(results):
        print(f"Chunk {i}: {result['results'][0]['text']}")

asyncio.run(main())
```

**4. Emotion Analysis Dashboard**
```python
import requests
import pandas as pd
import matplotlib.pyplot as plt
from collections import Counter

class EmotionAnalysisDashboard:
    def __init__(self, api_url):
        self.api_url = api_url
        self.emotions_data = []
    
    def analyze_emotions(self, audio_files):
        """Analyze emotions in multiple audio files."""
        for audio_file in audio_files:
            result = self.transcribe_audio(audio_file)
            self.emotions_data.append({
                'file': audio_file,
                'emotion': result['results'][0]['emotion'],
                'language': result['results'][0]['language'],
                'confidence': result['results'][0].get('confidence', 0.0)
            })
        
        return self.generate_report()
    
    def transcribe_audio(self, audio_file):
        with open(audio_file, 'rb') as f:
            response = requests.post(f'{self.api_url}/transcribe',
                files={'audio': f},
                data={'enable_emotion_detection': 'true'}
            )
            return response.json()
    
    def generate_report(self):
        """Generate emotion analysis report."""
        df = pd.DataFrame(self.emotions_data)
        
        # Emotion distribution
        emotion_counts = Counter(df['emotion'])
        
        # Language distribution
        language_counts = Counter(df['language'])
        
        # Average confidence by emotion
        confidence_by_emotion = df.groupby('emotion')['confidence'].mean()
        
        return {
            'emotion_distribution': dict(emotion_counts),
            'language_distribution': dict(language_counts),
            'confidence_by_emotion': confidence_by_emotion.to_dict(),
            'total_files': len(df)
        }
    
    def plot_emotions(self, report):
        """Plot emotion distribution."""
        emotions = list(report['emotion_distribution'].keys())
        counts = list(report['emotion_distribution'].values())
        
        plt.figure(figsize=(10, 6))
        plt.bar(emotions, counts)
        plt.title('Emotion Distribution')
        plt.xlabel('Emotion')
        plt.ylabel('Count')
        plt.xticks(rotation=45)
        plt.tight_layout()
        plt.show()

# Usage
dashboard = EmotionAnalysisDashboard('http://localhost:8080')
audio_files = ['audio1.wav', 'audio2.wav', 'audio3.wav']
report = dashboard.analyze_emotions(audio_files)
dashboard.plot_emotions(report)
print(json.dumps(report, indent=2))
```

## 🔗 Related Documentation

- [Model Features](model-features.md) - Detailed feature descriptions
- [Performance Guide](performance.md) - Performance optimization
- [Monitoring](Monitoring.md) - Metrics and monitoring setup
- [Troubleshooting](Troubleshooting.md) - Common issues and solutions 