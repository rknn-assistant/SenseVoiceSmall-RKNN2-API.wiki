# Model Features

The SenseVoiceSmall-RKNN2 model provides advanced speech-to-text capabilities with multi-modal features optimized for RKNN2 acceleration.

## 🎯 Core Features

### 🗣️ Speech Recognition (ASR)

**Multi-language Support:**
- **Chinese (Mandarin)** - `zh`
- **English** - `en`
- **Japanese** - `ja`
- **Korean** - `ko`
- **Cantonese** - `yue`
- **Automatic Language Detection** - `auto`

**Technical Specifications:**
- **Model Architecture**: Transformer-based encoder-decoder
- **Input Format**: 16kHz, 16-bit, mono audio
- **Output Format**: Text with timestamps
- **Processing Speed**: ~10.8x real-time (RTF: 0.093)
- **Accuracy**: High accuracy across supported languages

**Example Output:**
```
[Channel 0] [0.78s - 3.3s] <|en|><|NEUTRAL|><|Speech|><|woitn|>november the 10th wednesday
[Channel 0] [3.58s - 4.89s] <|en|><|NEUTRAL|><|Speech|><|woitn|>nine pm
```

### 😊 Emotion Detection (SER)

**Supported Emotions:**
- **NEUTRAL** - Neutral or calm speech
- **SAD** - Sad, melancholic, or depressed
- **HAPPY** - Happy, joyful, or excited
- **ANGRY** - Angry, frustrated, or aggressive
- **FEAR** - Fearful, anxious, or scared
- **SURPRISE** - Surprised, shocked, or amazed

**Technical Details:**
- **Detection Method**: End-to-end neural network
- **Accuracy**: High accuracy for clear emotional expressions
- **Real-time**: Emotion detected per speech segment
- **Output Format**: Emotion label with confidence

**Example:**
```
Text: "I must find out"
Emotion: SAD
Confidence: 0.85
```

### 🌍 Language Identification (LID)

**Automatic Language Detection:**
- **Real-time Detection**: Identifies language during processing
- **Multi-language Support**: All supported languages
- **Confidence Scoring**: Provides confidence for detected language
- **Fallback**: Uses specified language if auto-detection fails

**Language Codes:**
| Language | Code | Description |
|----------|------|-------------|
| `auto` | 0 | Automatic detection |
| `zh` | 3 | Chinese (Mandarin) |
| `en` | 4 | English |
| `yue` | 7 | Cantonese |
| `ja` | 11 | Japanese |
| `ko` | 12 | Korean |

### 🔊 Voice Activity Detection (VAD)

**Features:**
- **Segment Detection**: Automatically segments speech from silence
- **Noise Filtering**: Reduces background noise impact
- **Real-time Processing**: Processes audio in real-time
- **Configurable Sensitivity**: Adjustable detection thresholds

**Benefits:**
- Improved transcription accuracy
- Reduced processing time
- Better handling of long audio files
- Automatic silence removal

## 🔧 Advanced Features

### 📝 Inverse Text Normalization (ITN)

**Purpose:** Converts spoken text to written form

**Examples:**
- "twenty three" → "23"
- "nine pm" → "9 PM"
- "november tenth" → "November 10th"

**Usage:**
```bash
curl -X POST http://localhost:8080/transcribe \
  -F "audio=@audio.wav" \
  -F "use_itn=true"
```

### 🎚️ Speech Scale Configuration

**Purpose:** Adjust input data scaling to prevent overflow errors

**Default Value:** 0.5
**Range:** 0.1 - 1.0

**Usage:**
```bash
curl -X POST http://localhost:8080/transcribe \
  -F "audio=@audio.wav" \
  -F "speech_scale=0.3"
```

### 🎯 Speaker Diarization (Planned)

**Status:** Not yet implemented
**Future Feature:** Identify and separate different speakers

## 📊 Model Architecture

### 🧠 Neural Network Components

**1. Frontend (Feature Extraction):**
- **Input**: Raw audio waveform
- **Output**: Mel-frequency cepstral coefficients (MFCC)
- **Model**: WavFrontend with MVN normalization

**2. Encoder:**
- **Architecture**: Transformer encoder
- **Input**: Audio features
- **Output**: Encoded representations
- **Optimization**: RKNN2 acceleration

**3. Decoder:**
- **Architecture**: Transformer decoder
- **Input**: Encoded features + language/emotion tokens
- **Output**: Text with metadata

**4. VAD Model:**
- **Architecture**: FSMN (Feedforward Sequential Memory Network)
- **Purpose**: Voice activity detection
- **Output**: Speech segments with timestamps

### 🔄 Processing Pipeline

```
Audio Input → VAD Segmentation → Feature Extraction → 
Encoder → Decoder → Post-processing → Output
```

**Detailed Steps:**
1. **Audio Loading**: Load and preprocess audio file
2. **VAD Processing**: Detect speech segments
3. **Feature Extraction**: Convert audio to MFCC features
4. **Language/Emotion Detection**: Identify language and emotion
5. **Transcription**: Generate text for each segment
6. **Post-processing**: Apply ITN and formatting
7. **Output**: Return structured results

## 📈 Performance Characteristics

### ⚡ Speed Metrics

| Metric | Value | Description |
|--------|-------|-------------|
| **Real-time Factor (RTF)** | 0.093 | 9.3% of real-time |
| **Processing Speed** | 10.8x | 10.8x faster than real-time |
| **Encoder Inference** | ~0.29s | Per segment processing time |
| **Model Loading** | ~1.83s | Initial model loading time |
| **Memory Usage** | ~1.1GB | Peak memory consumption |

### 🎯 Accuracy Metrics

**Speech Recognition:**
- **English**: High accuracy (>95% for clear speech)
- **Chinese**: High accuracy (>90% for clear speech)
- **Japanese**: High accuracy (>90% for clear speech)
- **Korean**: High accuracy (>90% for clear speech)
- **Cantonese**: High accuracy (>90% for clear speech)

**Emotion Detection:**
- **Overall Accuracy**: ~85% for clear emotional expressions
- **Best Performance**: NEUTRAL, SAD, HAPPY emotions
- **Challenging**: Subtle emotional variations

### 🔧 Hardware Optimization

**RKNN2 Acceleration:**
- **Target Platform**: RK3588 and compatible RKNN2 devices
- **Optimization**: Model quantized and optimized for RKNN2
- **Performance**: Significantly faster than CPU-only inference
- **Memory**: Optimized memory usage for embedded systems

## 📋 Supported Audio Formats

### 🎵 Input Formats

| Format | Extension | Support Level | Notes |
|--------|-----------|---------------|-------|
| **WAV** | `.wav` | ✅ Full | Recommended format |
| **FLAC** | `.flac` | ✅ Full | Lossless compression |
| **MP3** | `.mp3` | ✅ Full | Lossy compression |
| **OGG** | `.ogg` | ✅ Full | Open source format |

### 🎚️ Audio Requirements

**Optimal Specifications:**
- **Sample Rate**: 16kHz (auto-converted if different)
- **Bit Depth**: 16-bit
- **Channels**: Mono (auto-converted if stereo)
- **Duration**: 1 second to 10 minutes (recommended)

**Conversion Command:**
```bash
ffmpeg -i input.mp3 -f wav -acodec pcm_s16le -ac 1 -ar 16000 output.wav
```

## 🔧 Configuration Options

### 🎛️ API Configuration

**TranscriptionConfig Parameters:**
```python
@dataclass
class TranscriptionConfig:
    language: str = "auto"                    # Language code
    use_itn: bool = False                     # Inverse text normalization
    enable_emotion_detection: bool = True     # Emotion detection
    enable_language_detection: bool = True    # Language detection
    enable_speaker_diarization: bool = False  # Speaker diarization (future)
    speech_scale: float = 0.5                 # Input scaling
```

### 🔄 Batch Processing

**Features:**
- **Concurrent Processing**: Up to 4 files simultaneously
- **Thread Pool**: Configurable worker threads
- **Timeout**: 5-minute timeout per file
- **Error Handling**: Graceful failure handling

**Limits:**
- **Max Batch Size**: 10 files per request
- **Max File Size**: 100MB per file
- **Total Processing Time**: Varies by audio length

## 🔗 Related Documentation

- [API Reference](api-reference.md) - Complete API documentation
- [Performance Guide](performance.md) - Performance optimization tips
- [Quick Start Guide](quick-start.md) - Getting started with the model
- [Troubleshooting](troubleshooting.md) - Common issues and solutions 