# AudioMind Architecture

AudioMind is a privacy-first Android application that performs speech recognition, summarization, and question answering entirely on-device.

Unlike cloud-based AI assistants, AudioMind never uploads user recordings or transcripts to external servers. Every stage of the pipeline—from audio capture to AI inference—executes locally on the user's device.

---

# Design Goals

The architecture was designed around a few fundamental principles.

## Privacy First

The primary objective of AudioMind is ensuring user data never leaves the device.

This immediately eliminates:

- Cloud speech recognition
- Cloud LLM APIs
- Remote databases
- Server-side processing

Every architectural decision follows this principle.

---

## Offline by Default

Once the required AI models have been downloaded, the application operates completely offline.

Users can:

- Record audio
- Import recordings
- Generate transcripts
- Create summaries
- Ask questions

without requiring an internet connection.

---

## Production Ready

AudioMind is designed as a real mobile application rather than an AI demonstration.

Key considerations include:

- Memory management
- Long recording support
- Stable inference
- Responsive UI
- Background processing
- Commercial deployment through Google Play

---

# High-Level Architecture

```text
                        User
                          │
                          ▼
                 Jetpack Compose UI
                          │
                          ▼
                     ViewModels
                          │
                          ▼
                    Repository Layer
                          │
        ┌─────────────────┼──────────────────┐
        ▼                 ▼                  ▼
 Recording          Transcript DB      AI Inference
        │                 │                  │
        ▼                 ▼                  ▼
 MediaRecorder     Room + SQLite FTS5   whisper.cpp
                                           │
                                           ▼
                                      llama.cpp
```

The application follows a layered architecture that separates UI, business logic, storage, and AI inference.

---

# Architecture Layers

## Presentation Layer

The presentation layer is built using **Jetpack Compose**.

Responsibilities include:

- Recording controls
- Transcript viewer
- Summary viewer
- Question answering interface
- Session management
- Progress indicators
- Model download status

Business logic is intentionally kept outside the UI layer.

---

## ViewModel Layer

ViewModels coordinate communication between the UI and the underlying services.

Responsibilities include:

- Managing application state
- Handling recording lifecycle
- Triggering transcription
- Loading transcript history
- Generating summaries
- Processing user questions

This keeps the UI reactive while preventing direct access to repositories.

---

## Repository Layer

Repositories expose a clean interface to the rest of the application.

Major repositories include:

- Recording Repository
- Transcription Repository
- Transcript Repository
- Question Answer Repository
- Summary Repository

This abstraction makes the application easier to maintain and evolve while isolating platform-specific implementations.

---

# Audio Pipeline

AudioMind supports two input modes.

## Live Recording

```text
Microphone

↓

MediaRecorder

↓

Audio Chunks

↓

whisper.cpp

↓

Transcript Blocks

↓

Room Database
```

During recording, audio is captured continuously and processed incrementally.

Instead of waiting until recording finishes, transcription begins while recording is still in progress, resulting in near real-time transcription with approximately 2–3 seconds of latency.

---

## Imported Audio

```text
Audio File

↓

Chunk Processor

↓

whisper.cpp

↓

Transcript

↓

Database
```

Pre-recorded audio is processed significantly faster than real time.

Large recordings are divided into manageable chunks, allowing efficient processing without exhausting device memory.

---

# Storage Layer

AudioMind stores all information locally using Room.

Stored information includes:

- Session metadata
- Transcript blocks
- Recording information
- Summary data

No cloud synchronization is performed.

---

## Full Text Search

Transcript search is powered by SQLite FTS5.

```text
Transcript

↓

FTS5 Index

↓

BM25 Ranking

↓

Relevant Transcript Blocks
```

Using SQLite FTS5 provides:

- Fast local search
- Low memory usage
- Excellent performance on mobile devices
- Zero dependency on vector databases

This approach is well suited for transcript retrieval while keeping the application lightweight.

---

# AI Inference Pipeline

AudioMind uses two independent AI models.

## Speech Recognition

```text
Audio

↓

whisper.cpp

↓

Transcript
```

Speech recognition is performed using a quantized Whisper model.

Model:

```
Whisper base q5
```

The model is optimized for mobile execution while maintaining transcription quality.

---

## Question Answering

```text
User Question

↓

FTS5 Search

↓

Relevant Transcript Blocks

↓

Prompt Builder

↓

llama.cpp

↓

Answer
```

The application first retrieves the most relevant transcript sections before invoking the language model.

Only the relevant transcript blocks are passed to the LLM, reducing inference time while improving response quality.

Language Model:

```
Qwen2.5 0.5B q4
```

---

# Model Orchestrator

Mobile devices have limited memory.

Loading multiple large AI models simultaneously would significantly increase memory usage and reduce application stability.

AudioMind introduces a dedicated **Model Orchestrator**.

Responsibilities include:

- Ensuring only one model is active at a time
- Coordinating model loading and unloading
- Preventing concurrent inference sessions
- Reducing memory pressure
- Improving reliability across a wide range of Android devices

This allows AudioMind to operate reliably on both flagship and mid-range smartphones.

---

# Session Gate

In addition to model orchestration, AudioMind maintains a Session Gate.

The Session Gate guarantees:

- Only one transcription session runs at a time
- Recording sessions cannot interfere with question answering
- Concurrent AI operations are prevented
- Resource conflicts are avoided

This simplifies concurrency management while ensuring predictable application behavior.

---

# Native AI Integration

The AI models are integrated using Android NDK and JNI.

```text
Kotlin

↓

JNI

↓

Native C++

↓

whisper.cpp / llama.cpp
```

Using native inference provides:

- Better performance
- Lower overhead
- Direct integration with optimized inference libraries

---

# Model Delivery

Large AI models are not bundled directly into the APK.

Instead, AudioMind uses **Google Play Asset Delivery**.

Two delivery strategies are used.

### Install-Time Assets

Smaller assets required immediately after installation.

Example:

- Whisper model

### On-Demand Assets

Larger assets downloaded only when required.

Example:

- Qwen language model

This approach keeps the initial application download small while allowing advanced AI capabilities to be installed only when needed.

---

# Performance Considerations

Several architectural decisions were made specifically for mobile performance.

## Incremental Audio Processing

Audio is processed in chunks instead of loading entire recordings into memory.

Benefits:

- Lower RAM usage
- Better responsiveness
- Support for long recordings

---

## Quantized Models

Both AI models use quantized weights.

Benefits:

- Reduced storage
- Faster loading
- Lower memory usage
- Mobile-friendly inference

---

## Local Search

Question answering first retrieves relevant transcript sections using FTS5.

This significantly reduces the amount of context passed to the language model.

Benefits include:

- Faster inference
- Lower token count
- Reduced memory usage
- More focused responses

---

# Supported Devices

AudioMind was primarily developed on a Motorola Edge 30 and later validated across multiple Android devices from manufacturers including Redmi, Realme, Google Pixel, Nothing, Oppo, and Vivo.

The architecture is designed to scale across a wide range of modern Android hardware while remaining fully offline.

---

# Architecture Summary

The architecture of AudioMind is built around a simple idea:

> **Keep every stage of the AI pipeline on the user's device while delivering a production-quality experience.**

Achieving this required combining modern Android architecture with native AI inference, efficient local search, memory-aware model management, and privacy-first design principles.

The result is an application capable of transforming recorded conversations into searchable knowledge without requiring cloud infrastructure or compromising user privacy.