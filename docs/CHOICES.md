# Engineering Decision Record (EDR)

Project: Store Intelligence Platform

Author: Harsh

Version: 1.0

---

# Introduction

This document records major architectural and implementation decisions made during the development of the Store Intelligence Platform.

The purpose of this document is not only to explain what was chosen, but also to document:

* Alternatives evaluated
* AI recommendations received
* Trade-offs considered
* Final decisions
* Future implications

Each decision is evaluated against the project's primary business objective:

> Improve the accuracy and usefulness of Offline Store Conversion Rate.

---

# Decision 1: Detection Model Selection

## Problem Statement

The system must detect customers from anonymized CCTV footage under realistic retail conditions.

The challenge includes:

* Group entries
* Partial occlusions
* Crowded billing counters
* Different lighting conditions
* Re-entry detection support

A reliable person detector is therefore the foundation of the entire pipeline.

---

## Options Considered

### Option A: YOLOv8

Pros:

* Mature ecosystem
* Strong community support
* Excellent documentation
* Fast inference speed
* Easy deployment
* Strong retail surveillance performance

Cons:

* Slightly lower accuracy than some transformer-based models

---

### Option B: YOLOv9

Pros:

* Improved accuracy
* Better feature representation

Cons:

* Newer ecosystem
* Fewer production examples
* Less stable tooling

---

### Option C: RT-DETR

Pros:

* Excellent detection accuracy
* Strong performance under occlusion

Cons:

* Slower inference
* Higher compute requirements
* More difficult deployment

---

### Option D: Grounding DINO

Pros:

* Highly flexible
* Open-vocabulary detection

Cons:

* Unnecessary complexity
* Slower
* Not optimized for simple people detection

---

## AI Recommendation

An LLM was used to compare YOLOv8, YOLOv9, and RT-DETR for retail CCTV analytics.

AI recommendation:

```text
Use YOLOv8 unless extreme detection accuracy is required.
The deployment simplicity and ecosystem maturity outweigh
small accuracy improvements from newer architectures.
```

---

## My Evaluation

I agreed with the recommendation.

The challenge dataset is limited in size and duration.

The largest project risk is not raw detection accuracy.

The larger risks are:

* Re-entry handling
* Session construction
* Event quality
* Funnel accuracy

A detector that is easier to debug and explain is more valuable than one with marginally higher benchmark performance.

---

## Final Decision

Chosen Model:

```text
YOLOv8
```

Reason:

Best balance of:

* Accuracy
* Speed
* Community support
* Production readiness

---

## Future Upgrade Path

If large-scale deployment revealed significant failures under occlusion, I would evaluate:

```text
RT-DETR
```

as the next candidate.

---

# Decision 2: Event Schema Design

## Problem Statement

The entire platform operates on generated events.

Poor event design would create downstream issues in:

* Metrics computation
* Funnel analysis
* Anomaly detection
* Dashboard rendering

The schema therefore needed to support both current requirements and future extensibility.

---

## Options Considered

### Option A: Minimal Event Schema

Example:

```json
{
  "visitor_id": "123",
  "event_type": "ENTRY"
}
```

Pros:

* Simple

Cons:

* Insufficient context
* Difficult analytics
* Poor auditability

---

### Option B: Rich Event Schema

Includes:

* store_id
* camera_id
* visitor_id
* event_type
* timestamp
* confidence
* metadata

Pros:

* Flexible
* Analytics-friendly
* Traceable

Cons:

* Slightly larger payloads

---

## AI Recommendation

AI suggested a flexible metadata-based schema.

Example recommendation:

```json
{
  "event_id": "...",
  "event_type": "...",
  "metadata": {}
}
```

The recommendation emphasized future extensibility.

---

## My Evaluation

I agreed with the metadata strategy.

Retail analytics requirements evolve frequently.

Adding fields directly to the root schema for every future requirement would create schema drift.

A metadata field provides controlled extensibility without breaking existing consumers.

---

## Final Decision

Chosen Approach:

```text
Rich Event Schema with Metadata
```

Core fields:

* event_id
* store_id
* camera_id
* visitor_id
* timestamp
* confidence

Flexible fields:

```json
{
  "metadata": {}
}
```

---

## Why This Matters

Future requirements such as:

* Queue wait time
* Product interaction tracking
* Camera quality indicators

can be added without changing the event contract.

---

# Decision 3: Event Transport Architecture

## Problem Statement

The detection pipeline generates events while the analytics API consumes them.

A transport mechanism is required between producer and consumer.

---

## Options Considered

### Option A: Direct HTTP Calls

```text
Detection Pipeline
        ↓
FastAPI
```

Pros:

* Very simple

Cons:

* Tight coupling
* Detection stops if API fails
* No buffering

---

### Option B: Redis Streams

```text
Detection Pipeline
        ↓
Redis Streams
        ↓
FastAPI Consumer
```

Pros:

* Lightweight
* Easy setup
* Event buffering
* Decoupled architecture

Cons:

* Additional component

---

### Option C: Apache Kafka

Pros:

* Enterprise scale
* Strong durability
* Replay capability

Cons:

* Operational complexity
* Overkill for challenge scope

---

## AI Recommendation

AI suggested Kafka due to event-driven architecture best practices.

---

## My Evaluation

I intentionally rejected the recommendation.

The challenge workload is:

```text
5 stores
3 cameras
20 minute clips
```

Kafka introduces operational complexity without solving a real bottleneck in this context.

Redis Streams provides the architectural benefits of asynchronous processing while keeping deployment simple.

---

## Final Decision

Chosen Solution:

```text
Redis Streams
```

Reason:

* Lightweight
* Easy Docker deployment
* Supports buffering
* Supports replay
* Easier local development

---

## Future Upgrade Path

If deployment expanded to:

```text
40+ stores
continuous streaming
high event throughput
```

I would migrate to:

```text
Apache Kafka
```

---

# Decision 4: PostgreSQL vs SQLite

## Problem Statement

The system requires:

* Event storage
* Session storage
* Metrics computation
* Aggregations

A storage engine was required.

---

## Options Considered

### SQLite

Pros:

* Simple
* Embedded
* No setup

Cons:

* Limited concurrency
* Limited scalability

---

### PostgreSQL

Pros:

* Strong analytics support
* Mature indexing
* Concurrent access
* Production proven

Cons:

* Additional setup

---

## AI Recommendation

AI suggested SQLite for simplicity.

---

## My Evaluation

I rejected the recommendation.

The challenge simulates a production environment.

I wanted architecture that could reasonably support:

```text
40 stores
```

without redesign.

---

## Final Decision

Chosen Database:

```text
PostgreSQL
```

---

# Decision 5: Rule-Based vs ML-Based Anomaly Detection

## Problem Statement

The system must detect:

* Queue spikes
* Conversion drops
* Dead zones

---

## Options Considered

### Statistical Models

Pros:

* Adaptive

Cons:

* Requires historical data
* More difficult to explain

---

### ML-Based Detection

Pros:

* Potentially powerful

Cons:

* Requires training data
* Difficult to validate

---

### Rule-Based Detection

Pros:

* Explainable
* Predictable
* Easy to test

Cons:

* Less adaptive

---

## AI Recommendation

AI suggested starting with rule-based detection.

---

## My Evaluation

I agreed.

The challenge dataset is small and does not justify a machine learning anomaly system.

Operational teams also prefer alerts that can be explained.

---

## Final Decision

Rule-based anomaly detection.

Examples:

```text
Queue Depth >
2 × Historical Average
```

```text
Conversion Rate <
70% of 7-Day Average
```

```text
No Zone Visits
For 30 Minutes
```

---

# Lessons Learned

The most important realization during design was that the challenge is not primarily a computer vision problem.

It is an event-driven analytics problem.

Detection quality is important, but the business value emerges only after:

* Session construction
* Event generation
* POS correlation
* Metrics computation
* Funnel analysis

This insight influenced every major design decision.

---

# AI Usage Summary

AI was used for:

* Model comparisons
* Architecture brainstorming
* Event schema review
* Technology trade-off analysis
* Test case generation

AI recommendations were not accepted blindly.

Several recommendations (Kafka, SQLite) were intentionally rejected after evaluating project constraints and business requirements.

The final architecture reflects engineering judgment rather than AI output alone.

---

End of Document
