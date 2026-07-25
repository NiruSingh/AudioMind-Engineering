# Design Trade-offs

Every engineering decision involves trade-offs.

AudioMind was built under a unique set of constraints:

- Everything must run locally.
- User privacy cannot be compromised.
- The application should work on everyday Android phones.
- AI inference must remain responsive despite limited CPU and memory resources.

Rather than optimizing for benchmark scores or model size, the architecture prioritizes reliability, usability, and privacy.

This document discusses the major design trade-offs made during development.

---

# Privacy vs Model Capability

## Decision

Run all AI models on-device.

## Benefit

- Complete privacy
- Works offline
- Zero cloud dependency
- No infrastructure costs
- No internet latency

## Trade-off

Running locally limits the size of models that can realistically execute on mobile hardware.

Compared to cloud-hosted LLMs, on-device models:

- have fewer parameters
- possess less world knowledge
- generate shorter responses
- require aggressive optimization

## Why This Trade-off Was Worth It

For AudioMind, protecting user recordings was more important than achieving the absolute highest model quality.

The application is intended for users handling potentially sensitive conversations such as meetings, lectures, legal discussions, or personal notes, where privacy is often more valuable than marginal improvements in language generation.

---

# Small Models vs Large Models

## Decision

Use quantized mobile-friendly models.

Current models:

- Whisper: `base q5`
- LLM: `Qwen2.5 0.5B q4`

## Benefits

- Faster loading
- Lower memory usage
- Lower storage requirements
- Better battery efficiency
- Compatible with mid-range Android devices

## Trade-off

Smaller models generally provide:

- lower reasoning capability
- reduced contextual understanding
- lower generation quality than much larger cloud models

## Why This Trade-off Was Worth It

The goal of AudioMind is practical productivity rather than replacing frontier language models.

Choosing smaller models allows the application to deliver a reliable experience across a much larger range of devices.

---

# FTS5 vs Vector Search

## Decision

Use SQLite FTS5 with BM25 ranking.

## Alternative

Embedding-based semantic search.

## Benefits

FTS5 provides:

- Native SQLite integration
- Extremely fast lookup
- Very low memory usage
- Small storage footprint
- No additional AI model required

## Trade-off

Lexical search cannot understand semantic similarity as well as embedding-based retrieval.

For example,

```
Professor

vs

Teacher
```

may not match as effectively without semantic embeddings.

## Why This Trade-off Was Worth It

AudioMind retrieves information from a single user's transcripts rather than millions of documents.

For this use case:

- transcript vocabulary is relatively constrained
- retrieval speed is critical
- mobile resources are limited

FTS5 delivers an excellent balance between performance, simplicity, and resource consumption.

---

# Retrieval-Augmented Generation vs Full Transcript

## Decision

Retrieve only relevant transcript blocks before invoking the language model.

## Alternative

Provide the complete transcript as context.

## Benefits

- Smaller prompts
- Faster inference
- Lower RAM usage
- Reduced CPU usage
- More focused answers

## Trade-off

Relevant information may occasionally exist outside the retrieved transcript blocks.

Retrieval quality therefore directly influences answer quality.

## Why This Trade-off Was Worth It

Processing entire transcripts for every question would become increasingly expensive as recordings grow longer.

Retrieval-first scales significantly better while remaining practical on mobile hardware.

---

# Streaming Transcription vs Batch Processing

## Decision

Process audio incrementally while recording.

## Alternative

Record the entire session first and transcribe afterwards.

## Benefits

- Near real-time transcription
- Immediate feedback
- Lower memory consumption
- Better user experience

## Trade-off

Streaming introduces additional complexity:

- audio chunk management
- incremental inference
- synchronization
- partial transcript handling

## Why This Trade-off Was Worth It

Users expect to see progress while recording.

Waiting until the end of a one-hour recording before displaying any transcript would significantly reduce the application's usefulness.

---

# Chunk-Based Processing vs Loading Entire Audio

## Decision

Divide recordings into manageable chunks.

## Benefits

- Supports long recordings
- Predictable memory usage
- Better responsiveness
- Lower risk of application crashes

## Trade-off

Chunking requires:

- careful boundary management
- incremental transcript assembly
- additional processing logic

## Why This Trade-off Was Worth It

Modern smartphones can easily record hours of audio.

Loading such recordings entirely into memory would not scale reliably across devices.

---

# Model Orchestrator vs Parallel Inference

## Decision

Allow only one AI model to execute at any given time.

## Alternative

Run Whisper and the language model simultaneously.

## Benefits

- Lower RAM usage
- Better stability
- Predictable performance
- Reduced risk of memory exhaustion

## Trade-off

Certain operations must wait until the currently running model completes.

For example, question answering cannot begin while speech recognition is actively using model resources.

## Why This Trade-off Was Worth It

Maintaining application stability across a wide range of Android devices was considered more important than maximizing parallel execution.

---

# Play Asset Delivery vs Bundled Models

## Decision

Deliver AI models using Google Play Asset Delivery.

## Alternative

Bundle all models inside the APK.

## Benefits

- Smaller initial download
- Faster installation
- Better user experience
- Large models downloaded only when required

## Trade-off

First-time use of certain AI features requires downloading additional assets.

Users may also encounter network restrictions during the initial setup.

## Why This Trade-off Was Worth It

Bundling all models into the application would dramatically increase installation size for every user, including those who may never use advanced AI features.

---

# Offline Architecture vs Cloud Synchronization

## Decision

Keep all recordings and transcripts exclusively on the device.

## Alternative

Synchronize user data across devices through cloud storage.

## Benefits

- Maximum privacy
- Zero server infrastructure
- Offline operation
- No recurring hosting costs

## Trade-off

Users cannot automatically access recordings from multiple devices.

There is also no automatic cloud backup.

## Why This Trade-off Was Worth It

AudioMind is intentionally designed as a local-first application.

The primary objective is protecting user privacy rather than enabling cross-device synchronization.

---

# One-Time Purchase vs Subscription

## Decision

Offer a one-time Pro upgrade.

## Alternative

Monthly or annual subscription.

## Benefits

- Simple pricing
- Lifetime access
- No recurring charges for users
- Aligns with the absence of ongoing cloud inference costs

## Trade-off

Revenue is received only once per customer rather than continuously.

Future development must therefore rely on attracting new users or optional upgrades.

## Why This Trade-off Was Worth It

Since inference is performed entirely on-device, the application does not incur per-request AI costs that typically justify subscription pricing.

A one-time purchase better reflects the product's operating model.

---

# Mid-Range Device Support vs Flagship Optimization

## Decision

Optimize for reliable performance on mainstream Android devices.

## Alternative

Target only flagship devices with larger models and more aggressive features.

## Benefits

- Broader device compatibility
- Larger potential user base
- Better accessibility
- More predictable user experience

## Trade-off

The application cannot assume high-end CPUs, large memory capacity, or dedicated AI accelerators.

This limits the size and complexity of models that can be deployed.

## Why This Trade-off Was Worth It

A privacy-focused productivity application should be usable by as many Android users as possible rather than being restricted to premium devices.

---

# Simplicity vs Maximum AI Capability

Throughout development, many opportunities existed to introduce additional AI components such as:

- embedding models
- vector databases
- semantic retrieval pipelines
- cloud fallback
- multiple concurrent language models

While these approaches may improve specific benchmarks, they also increase complexity, memory usage, and maintenance overhead.

AudioMind instead prioritizes a simple, maintainable architecture where every component serves a clear purpose.

---

# Design Philosophy

The guiding principle behind AudioMind can be summarized as:

> **Choose the simplest architecture that satisfies the product goals while respecting the constraints of mobile hardware and user privacy.**

Many decisions intentionally sacrifice theoretical maximum AI capability in favor of reliability, responsiveness, and trustworthiness.

The resulting architecture is not designed to compete with cloud-scale AI platforms. Instead, it demonstrates that practical, privacy-preserving AI applications can be built to run entirely on everyday smartphones.