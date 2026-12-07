# AudioMind
### Private, Offline AI for Voice Notes, Meetings & Knowledge

<p align="center">
  <img src="images/logo.png" alt="AudioMind Logo" width="160"/>
</p>

<p align="center">
  <b>Transcribe • Summarize • Ask Questions</b><br>
  <i>Fully offline & private</i>
</p>

---

## Overview

AudioMind is a privacy-first Android application that transforms spoken conversations into searchable knowledge—entirely on-device.

Unlike cloud-based AI assistants, AudioMind performs speech recognition, summarization, and question answering locally using on-device AI models. Your recordings never leave your phone.

Whether you're recording a lecture, meeting, interview, brainstorming session, or personal notes, AudioMind helps you capture information, understand it, and retrieve it later without sacrificing privacy.

---

## Get AudioMind

AudioMind is available on Google Play.

<a href="https://play.google.com/store/apps/details?id=com.niranjan.audiomind">
  **Download AudioMind from Google Play**
</a>

---

## Demo

A quick walkthrough of AudioMind's core features, including offline transcription, AI summaries, and question answering.

▶️ **https://www.youtube.com/shorts/8TbZwHJfu3A**

---

## Screenshots

| Transcription | Summary | Question Answering |
|---------------|----------|--------------------|
| *<a href="images/transcript.png"><img src="images/transcript.png" width="200"></a>* | *<a href="images/summary.png"><img src="images/summary.png" width="200"></a>* | *<a href="images/ask.png"><img src="images/ask.png" width="200"></a>* |

---

## Why AudioMind?

Most AI note-taking applications depend on cloud services.

That means:

- Uploading sensitive recordings to remote servers
- Internet connectivity is mandatory
- Ongoing subscription costs
- Privacy concerns for professionals handling confidential information

AudioMind was built around a different philosophy:

> **Your voice should belong only to you.**

Everything runs directly on your Android device.

No cloud.

No accounts.

No tracking.

No subscriptions.

---

## Key Features

### 🎙️ Live Recording

Record meetings, lectures, interviews or personal thoughts.

Audio is transcribed continuously while recording, allowing users to view transcripts almost in real time.

---

### 📁 Import Existing Audio

Already have a recording?

Simply import it into AudioMind.

Long recordings are processed efficiently using chunked transcription, making hour-long recordings practical on mobile devices.

---

### 📝 On-Device Transcription

Powered by **whisper.cpp**, AudioMind produces accurate speech-to-text completely offline.

Features:

- High quality transcription
- Timestamped transcript blocks
- No internet required
- No data leaves the device

---

### ✨ AI Summarization

Long conversations become concise summaries.

Instead of reading thousands of words, users receive structured summaries highlighting the important points.

Everything is generated locally using an on-device language model.

---

### 💬 Ask Questions

Every transcript becomes searchable knowledge.

Instead of manually searching through long conversations, users can simply ask:

- *What decisions were made?*
- *What assignments did I receive?*
- *When is the deadline?*
- *What did the professor say about Chapter 5?*

AudioMind retrieves the relevant transcript sections and generates answers entirely on-device.

---

### 🔍 Fast Local Search

AudioMind stores transcripts in a local Room database with **SQLite FTS5** full-text indexing.

Benefits:

- Extremely fast lookup
- Offline search
- BM25 ranking
- Low memory usage
- No vector database required

---

### 🔒 Privacy by Design

Privacy is not an optional feature.

It is the primary design principle.

AudioMind never uploads:

- Audio
- Transcripts
- AI prompts
- AI responses
- Personal data

Everything remains on your device.

---

## How It Works

```text
                Record / Import Audio
                         │
                         ▼
                 MediaRecorder
                         │
                         ▼
                Audio Chunk Pipeline
                         │
                         ▼
                  whisper.cpp
                         │
                         ▼
                 Transcript Storage
               (Room + SQLite FTS5)
                         │
         ┌───────────────┴──────────────┐
         ▼                              ▼
   AI Summarization              Question Answering
         │                              │
         └───────────────┬──────────────┘
                         ▼
                     llama.cpp
                         │
                         ▼
                       Results
```

---

## Architecture Highlights

AudioMind is built as a production Android application using modern Android architecture.

Highlights include:

- Jetpack Compose UI
- MVVM architecture
- Room Database
- SQLite FTS5 search
- whisper.cpp integration
- llama.cpp integration
- Android NDK
- JNI bridge
- Play Asset Delivery
- Google Play Billing
- Model Orchestrator
- Session Gate for concurrency control

---

## Model Orchestrator

Running multiple large AI models simultaneously on a mobile device can quickly exhaust available memory.

AudioMind introduces a **Model Orchestrator** that guarantees:

- Only one AI model occupies memory at a time
- Whisper and the language model never execute concurrently
- Stable inference on mid-range Android devices
- Reduced memory pressure
- Predictable application behavior

This design allows AudioMind to run advanced AI workloads on everyday smartphones without requiring flagship hardware.

---

## Performance

### Live Recording

- Near real-time transcription
- Approximately 2–3 second latency

### Imported Audio

- Processes significantly faster than real time
- Approximately **10 minutes** for a **1-hour recording** (device dependent)

---

## AI Models

| Component | Model |
|-----------|-------|
| Speech Recognition | Whisper base q5 |
| Language Model | Qwen2.5 0.5B q4 |
| Retrieval | SQLite FTS5 + BM25 |

---

## Technology Stack

### Android

- Kotlin
- Jetpack Compose
- Android NDK
- JNI
- Room Database
- SQLite FTS5
- MediaRecorder
- Play Asset Delivery
- Google Play Billing

### AI

- whisper.cpp
- llama.cpp
- Quantized GGML models

---

## Supported Workflow

```text
Record Audio
      │
      ▼
Transcribe
      │
      ▼
Store Transcript
      │
      ▼
Summarize
      │
      ▼
Ask Questions
```

---

## Roadmap

- Translation support
- Improved multilingual transcription
- Smarter semantic retrieval
- Cross-session knowledge search
- Additional on-device language models
- Performance optimizations

---

## Project Status

🚧 **Production Ready (Closed Testing)**

AudioMind is currently available through Google Play Closed Testing while final validation and user feedback are being collected before public release.

---

## Why This Project Matters

AudioMind demonstrates engineering across several domains:

- Android application development
- On-device AI inference
- Systems programming (JNI / NDK)
- Mobile performance optimization
- Information retrieval
- Privacy-first application design
- Commercial product development

---

## Privacy

AudioMind is designed with a privacy-first architecture. All speech recognition, summarization, and question answering are performed entirely on-device, and user recordings are never transmitted to external servers.

For the complete privacy policy, please visit:
https://sites.google.com/view/audiomind/privacypolicy
