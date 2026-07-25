# AI Inference Pipeline

AudioMind transforms raw audio into searchable knowledge entirely on-device. Every stage of the pipeline executes locally without requiring internet connectivity or cloud services.

The inference pipeline is designed around three primary goals:

- **Privacy** — User data never leaves the device.
- **Efficiency** — Mobile resources are limited and must be used carefully.
- **Scalability** — Support recordings ranging from a few seconds to several hours.

---

# Pipeline Overview

```text
                  Audio Input
                       │
       ┌───────────────┴───────────────┐
       │                               │
       ▼                               ▼
 Live Recording                 Imported Audio
       │                               │
       └───────────────┬───────────────┘
                       ▼
              Audio Chunk Processing
                       │
                       ▼
                 whisper.cpp
                       │
                       ▼
              Transcript Generation
                       │
                       ▼
          Room Database + SQLite FTS5
               │                 │
               │                 │
               ▼                 ▼
         AI Summary         Question Answering
               │                 │
               └─────────┬───────┘
                         ▼
                     llama.cpp
                         │
                         ▼
                     Final Output
```

---

# Stage 1 — Audio Acquisition

AudioMind supports two different input methods.

## Live Recording

The application records audio directly from the device microphone using Android's `MediaRecorder`.

Instead of waiting until recording is complete, audio is captured continuously and divided into small chunks.

Benefits:

- Near real-time transcription
- Lower memory consumption
- Immediate user feedback
- Better responsiveness

Typical latency during live transcription is approximately **2–3 seconds**, depending on device performance.

---

## Imported Audio

Users can also import existing audio recordings.

Examples include:

- Lecture recordings
- Meeting recordings
- Interviews
- Podcasts
- Voice notes

Since the complete recording already exists, the application processes it significantly faster than real time.

A recording of approximately one hour can typically be transcribed in around **10 minutes**, although processing time varies by device.

---

# Stage 2 — Audio Chunk Processing

Rather than processing an entire recording at once, AudioMind divides audio into manageable chunks before transcription.

```text
Raw Audio

↓

Chunk 1

Chunk 2

Chunk 3

...

↓

Speech Recognition
```

This approach offers several advantages:

- Prevents excessive memory usage
- Supports long recordings
- Allows progressive transcription
- Improves application responsiveness

Chunked processing is especially important on mobile devices where RAM is significantly more constrained than desktop systems.

---

# Stage 3 — Speech Recognition

Each audio chunk is passed to **whisper.cpp** for speech-to-text conversion.

Current speech recognition model:

```
Whisper base q5
```

The model is quantized to reduce storage requirements and improve inference speed while maintaining transcription quality suitable for meetings, lectures, and voice notes.

```text
Audio Chunk

↓

whisper.cpp

↓

Transcript Block
```

Each generated transcript block includes:

- Transcribed text
- Timestamp information
- Session association

The transcript becomes immediately available to the rest of the application.

---

# Stage 4 — Transcript Storage

Generated transcript blocks are stored locally using Room.

```text
Transcript

↓

Room Database
```

Each recording is represented as a collection of transcript blocks rather than a single large text document.

This structure enables:

- Incremental updates
- Efficient editing
- Faster search
- Better scalability for long recordings

No transcript data is uploaded or synchronized with external services.

---

# Stage 5 — Search Index Construction

Once transcript blocks are stored, they are indexed using SQLite Full-Text Search (FTS5).

```text
Transcript

↓

SQLite FTS5 Index
```

The search index enables extremely fast retrieval of relevant transcript sections without requiring a vector database or embedding model.

Benefits include:

- Fast local search
- Low memory overhead
- Small storage footprint
- Native SQLite integration

---

# Stage 6 — AI Summarization

When the user requests a summary, the transcript is provided to the local language model.

```text
Transcript

↓

Prompt Construction

↓

llama.cpp

↓

Summary
```

The generated summary focuses on capturing the key ideas from the recording while reducing the amount of text the user needs to read.

Everything executes locally.

No transcript is transmitted outside the device.

---

# Stage 7 — Question Answering

Question answering follows a Retrieval-Augmented Generation (RAG) style workflow optimized for mobile devices.

Rather than providing the entire transcript to the language model, AudioMind first retrieves only the most relevant transcript sections.

```text
User Question

↓

SQLite FTS5 Search

↓

BM25 Ranking

↓

Relevant Transcript Blocks

↓

Prompt Builder

↓

llama.cpp

↓

Answer
```

This retrieval-first approach provides several benefits:

- Faster inference
- Lower memory usage
- Smaller prompts
- Better answer quality
- Reduced unnecessary context

---

# Retrieval Strategy

AudioMind uses SQLite FTS5 with BM25 ranking to identify the transcript blocks most relevant to the user's question.

Example:

```
Question:

"What homework was assigned?"

↓

FTS5 Search

↓

Relevant transcript sections

↓

Language Model

↓

Final answer
```

Only the retrieved transcript blocks are passed to the language model, minimizing computation while preserving answer accuracy.

---

# Language Model

Question answering and summarization are performed using **llama.cpp**.

Current language model:

```
Qwen2.5 0.5B q4
```

The model is optimized for execution on modern Android devices while remaining small enough to operate within mobile memory constraints.

---

# Model Orchestration

Mobile devices typically cannot execute multiple large AI models simultaneously without significant memory pressure.

AudioMind therefore introduces a dedicated Model Orchestrator.

Responsibilities include:

- Loading AI models when required
- Releasing memory after inference
- Ensuring only one model executes at a time
- Coordinating inference requests across the application

```text
          Request

             │

             ▼

     Model Orchestrator

      │             │

      ▼             ▼

 whisper.cpp   llama.cpp

      │             │

      └──────┬──────┘

             ▼

         Application
```

This design improves stability across a wide range of Android devices while keeping memory usage predictable.

---

# Session Management

AudioMind also employs a Session Gate to prevent conflicting operations.

Examples include:

- Preventing multiple recordings from running simultaneously
- Preventing question answering during active transcription
- Avoiding concurrent model execution

This simplifies concurrency management while reducing the likelihood of resource contention.

---

# End-to-End Flow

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

↓

SQLite FTS5
```

---

## Summarization

```text
Transcript

↓

Prompt Builder

↓

llama.cpp

↓

Summary
```

---

## Question Answering

```text
User Question

↓

SQLite FTS5

↓

BM25 Ranking

↓

Relevant Transcript Blocks

↓

Prompt Builder

↓

llama.cpp

↓

Answer
```

---

# Why This Pipeline?

The inference pipeline was designed specifically for mobile devices rather than desktop hardware or cloud infrastructure.

Key design objectives include:

- Fully offline operation
- Zero cloud dependency
- Efficient memory usage
- Support for long recordings
- Fast retrieval
- Privacy-preserving AI
- Production-ready Android deployment

By combining streaming transcription, local full-text retrieval, quantized AI models, and controlled model orchestration, AudioMind delivers an end-to-end AI workflow that operates entirely on the user's device while maintaining responsiveness and protecting user privacy.