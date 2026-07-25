# Engineering Decisions

Building an AI application for mobile devices is fundamentally different from building one in the cloud.

Cloud systems can assume abundant memory, powerful CPUs/GPUs, and virtually unlimited storage. Mobile devices offer none of those guarantees.

AudioMind was designed under a different set of constraints:

- Everything must execute locally.
- User privacy is non-negotiable.
- Mid-range Android devices should be able to run the application reliably.
- The user experience should feel like a production application rather than a technology demonstration.

This document explains the major engineering decisions behind the architecture.

---

# Privacy First Instead of Cloud First

## Decision

Run the complete AI pipeline locally on the user's device.

## Alternatives Considered

- Cloud speech recognition
- Cloud-hosted LLM APIs
- Server-side transcript storage

## Why We Chose Local AI

Many AI note-taking applications upload recordings to cloud services for processing.

Although cloud inference provides larger models and greater compute resources, it introduces several drawbacks:

- Sensitive conversations leave the user's device.
- Internet connectivity becomes mandatory.
- Ongoing infrastructure costs increase with usage.
- User trust depends on external data handling policies.

AudioMind was designed around a different philosophy.

**If a recording never leaves the device, it never needs to be trusted to anyone else.**

This single decision influenced almost every architectural choice made throughout the application.

---

# Why whisper.cpp?

## Decision

Use **whisper.cpp** for on-device speech recognition.

## Alternatives Considered

- Cloud Speech APIs
- Full PyTorch Whisper
- Other mobile speech recognition engines

## Why whisper.cpp

whisper.cpp provides a mature C/C++ implementation of OpenAI's Whisper models optimized for CPU inference.

Advantages include:

- Excellent transcription quality
- Offline execution
- Cross-platform support
- Efficient quantized models
- Native Android compatibility through JNI

Most importantly, it enables production-quality speech recognition without requiring cloud infrastructure.

---

# Why llama.cpp?

## Decision

Use **llama.cpp** for local language model inference.

## Alternatives Considered

- Cloud-hosted LLM APIs
- TensorFlow Lite language models
- Custom inference runtimes

## Why llama.cpp

The project required a mature inference engine capable of running quantized language models entirely on mobile hardware.

llama.cpp provides:

- Native C++ performance
- Broad model compatibility
- Efficient CPU inference
- Active community support
- Proven deployment across multiple platforms

It allowed the application to perform summarization and question answering while remaining completely offline.

---

# Why Quantized Models?

## Decision

Deploy quantized AI models instead of full precision models.

Current models:

- Whisper: `base q5`
- LLM: `Qwen2.5 0.5B q4`

## Why

Mobile devices have limited RAM and storage.

Running full precision models would significantly increase:

- Storage requirements
- Loading time
- Memory consumption
- Inference latency

Quantization provides a practical balance between model quality and resource usage, making on-device AI feasible on modern smartphones.

---

# Why JNI Instead of Pure Kotlin?

## Decision

Integrate AI models through the Android Native Development Kit (NDK) using JNI.

## Alternatives Considered

- Pure Kotlin implementation
- External inference service
- Custom Java bindings

## Why

Both whisper.cpp and llama.cpp are native C++ libraries.

JNI allows the Android application to interact directly with these libraries while preserving their optimized inference performance.

Benefits include:

- Minimal overhead
- Native execution speed
- Direct access to optimized AI libraries
- Better memory management

This approach also avoids reimplementing complex inference logic within the Android application itself.

---

# Why SQLite FTS5 Instead of Vector Search?

## Decision

Use SQLite FTS5 with BM25 ranking for transcript retrieval.

## Alternatives Considered

- Embedding models
- Vector databases
- Approximate nearest neighbor search

## Why

Unlike large-scale RAG systems, AudioMind operates entirely on a single user's transcripts stored locally.

Using embeddings would require:

- Additional embedding models
- Increased inference time
- Larger storage requirements
- More memory consumption
- Additional indexing complexity

SQLite FTS5 already provides fast lexical search with BM25 ranking while integrating directly into the local database.

For transcript retrieval on mobile devices, this approach offered a much better trade-off between simplicity, speed, and resource usage.

---

# Why Retrieval Before Generation?

## Decision

Retrieve relevant transcript sections before invoking the language model.

## Alternative

Provide the entire transcript to the language model.

## Why

Long recordings may contain tens of thousands of words.

Passing the complete transcript to the language model would:

- Increase inference time
- Consume more memory
- Waste processing on irrelevant information
- Reduce response quality

Instead, AudioMind first retrieves the most relevant transcript blocks and only includes those in the prompt.

This significantly improves efficiency while producing more focused answers.

---

# Why Stream Audio Instead of Processing Everything at Once?

## Decision

Process recordings incrementally using audio chunks.

## Alternative

Wait until recording completes before transcription.

## Why

Processing recordings incrementally provides several advantages:

- Near real-time transcription
- Lower peak memory usage
- Better responsiveness
- Support for very long recordings

Chunk-based processing also reduces the risk of failures caused by loading large audio files into memory.

---

# Why Build a Model Orchestrator?

## Decision

Introduce a dedicated Model Orchestrator responsible for AI model lifecycle management.

## Problem

Mobile devices typically cannot keep multiple large AI models loaded simultaneously without increasing memory pressure.

Running Whisper and the language model together would significantly increase RAM usage and reduce application stability.

## Solution

The Model Orchestrator guarantees:

- Only one AI model is active at a time.
- Models are loaded only when required.
- Resources are released after inference.
- Memory usage remains predictable.

This design improves stability across a wide range of Android devices without sacrificing functionality.

---

# Why Introduce a Session Gate?

## Decision

Prevent concurrent AI operations through a centralized Session Gate.

## Why

Without coordination, users could potentially trigger conflicting operations such as:

- Multiple recording sessions
- Simultaneous transcription requests
- Question answering during active transcription

Restricting the application to a single active AI session greatly simplifies concurrency management and avoids resource contention.

---

# Why Play Asset Delivery?

## Decision

Deliver AI models using Google Play Asset Delivery.

## Alternatives Considered

- Bundle models inside the APK
- Download models from a custom server

## Why

AI models are significantly larger than typical application assets.

Bundling all models directly into the application would dramatically increase download size.

Using Play Asset Delivery provides several advantages:

- Smaller initial installation
- Reliable downloads through Google Play
- Automatic asset management
- On-demand delivery of optional models

The Whisper model is delivered during installation, while the larger language model is downloaded only when the user requires AI-powered features.

---

# Why Android First?

## Decision

Develop the application exclusively for Android initially.

## Why

Android provides:

- Native NDK support
- Mature AI integration tooling
- Flexible storage APIs
- Play Asset Delivery
- Google Play Billing

It also allows rapid iteration across a wide range of hardware configurations before considering expansion to other platforms.

---

# Guiding Philosophy

Many of the decisions described above were driven by a single principle:

> **Design for the constraints of the device, not the capabilities of the cloud.**

Rather than attempting to replicate cloud infrastructure on a smartphone, AudioMind embraces mobile-first engineering.

The result is an application capable of performing speech recognition, summarization, and retrieval-based question answering entirely offline while remaining practical, responsive, and respectful of user privacy.