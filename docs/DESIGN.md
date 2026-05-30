# Store Intelligence Platform

## System Architecture & Design Decisions

Version: 1.0

Author: Harsh

---

# 1. Overview

The Store Intelligence Platform converts raw CCTV footage into real-time retail analytics.

The system is designed around a single business objective:

> Accurately measure and improve Offline Store Conversion Rate.

The platform processes video streams, generates structured behavioral events, correlates visitor activity with POS transactions, computes operational metrics, detects anomalies, and exposes insights through APIs and dashboards.

---

# 2. Design Goals

The architecture was designed to satisfy the following goals:

### Accuracy

* Reliable visitor counting
* Re-entry detection
* Staff exclusion
* Zone-level analytics

### Scalability

* Support multiple stores
* Support multiple camera feeds
* Independent service scaling

### Reliability

* Event deduplication
* Idempotent ingestion
* Graceful degradation

### Observability

* Structured logging
* Health monitoring
* Traceability of visitor sessions

### Maintainability

* Modular services
* Clear separation of concerns
* Testability

---

# 3. High-Level Architecture

```text
┌─────────────────────┐
│     CCTV Clips      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Detection Pipeline  │
│ YOLOv8 + ByteTrack  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Event Generator     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Redis Stream        │
│ Event Transport     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ FastAPI Service     │
│ Event Ingestion     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ PostgreSQL          │
│ Persistent Storage  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Metrics Engine      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Dashboard           │
└─────────────────────┘
```

---

# 4. Architectural Principles

## Event-Driven Design

The system is designed around events.

Instead of tightly coupling video processing and analytics:

```text
Video
 ↓
Events
 ↓
Analytics
```

This allows independent evolution of:

* Detection models
* Storage systems
* Metrics engines
* Dashboards

without changing other components.

---

## Session-Centric Analytics

The primary entity is not an event.

The primary entity is:

```text
Visitor Session
```

All metrics are computed at the session level.

Example:

```text
ENTRY
↓
SKINCARE
↓
BILLING
↓
PURCHASE
```

One visitor session.

This avoids event inflation and improves funnel accuracy.

---

# 5. Detection Layer Design

## Responsibilities

The Detection Layer is responsible for:

* Person detection
* Visitor tracking
* Entry detection
* Exit detection
* Zone detection
* Dwell tracking
* Staff identification
* Re-entry detection

---

## Detection Pipeline

```text
Video Frame
     ↓
YOLOv8
     ↓
ByteTrack
     ↓
Zone Mapping
     ↓
Event Generator
```

---

## Why YOLOv8?

### Alternatives Considered

| Model          | Pros                            | Cons                                      |
| -------------- | ------------------------------- | ----------------------------------------- |
| YOLOv8         | Fast, mature, excellent tooling | Slightly less accurate than larger models |
| YOLOv9         | Better accuracy                 | Less mature ecosystem                     |
| RT-DETR        | High accuracy                   | Slower inference                          |
| Grounding DINO | Flexible                        | Overkill for challenge                    |

### Decision

YOLOv8 selected because:

* Excellent speed
* Production adoption
* Easy deployment
* Strong retail surveillance performance

---

## Why ByteTrack?

### Alternatives Considered

| Tracker    | Pros                  | Cons                        |
| ---------- | --------------------- | --------------------------- |
| DeepSORT   | Appearance embeddings | Heavier                     |
| StrongSORT | Strong Re-ID          | More complex                |
| ByteTrack  | Fast and robust       | Limited appearance modeling |

### Decision

ByteTrack chosen because:

* Handles crowded scenes well
* Works effectively with YOLO detections
* Simpler deployment path

---

# 6. Re-Identification Strategy

## Problem

The challenge requires detecting:

```text
REENTRY
```

events.

A visitor may:

```text
Enter
↓
Exit
↓
Return
```

without being counted twice.

---

## Solution

Use OSNet embeddings.

Workflow:

```text
Visitor Exits
      ↓
Embedding Stored
      ↓
New Entry
      ↓
Similarity Search
      ↓
Match Found
      ↓
REENTRY Event
```

---

## Similarity Metric

Cosine Similarity

Threshold:

```text
0.80
```

Initial value determined through experimentation.

---

# 7. Zone Analytics Design

Store layouts define polygonal regions.

Example:

```json
{
  "zone": "SKINCARE",
  "polygon": [...]
}
```

Zone membership is determined using:

```python
cv2.pointPolygonTest()
```

Advantages:

* Fast
* Deterministic
* Easy to explain

---

# 8. Event Architecture

## Event Lifecycle

```text
Detection
↓
Validation
↓
Enrichment
↓
Emission
↓
Storage
↓
Analytics
```

---

## Event Schema Design Principles

### Immutable

Events cannot be modified after creation.

### Traceable

Every event contains:

* event_id
* visitor_id
* store_id
* timestamp

### Extensible

Metadata field supports future additions.

---

# 9. Data Storage Design

## Why PostgreSQL?

### Alternatives

| Storage    | Pros               | Cons                      |
| ---------- | ------------------ | ------------------------- |
| SQLite     | Simple             | Limited scalability       |
| PostgreSQL | Reliable, scalable | Slightly more setup       |
| MongoDB    | Flexible schema    | Complex analytics queries |

### Decision

PostgreSQL selected because:

* Strong relational modeling
* Efficient aggregations
* Production readiness

---

## Core Tables

### events

Stores all generated events.

### visitor_sessions

Stores session summaries.

### pos_transactions

Stores transaction data.

### metrics_snapshot

Stores computed metrics.

### anomalies

Stores active anomalies.

---

# 10. Event Streaming Design

## Why Redis Streams?

Alternatives:

| Option          | Pros        | Cons                   |
| --------------- | ----------- | ---------------------- |
| Direct API Call | Simple      | Tight coupling         |
| Redis Streams   | Lightweight | Additional component   |
| Kafka           | Scalable    | Overkill for challenge |

### Decision

Redis Streams selected because:

* Lightweight
* Easy Docker deployment
* Decouples producer and consumer

---

# 11. Metrics Computation

Metrics are derived from visitor sessions.

---

## Unique Visitors

```text
COUNT(DISTINCT visitor_id)
```

---

## Conversion Rate

```text
Converted Visitors
-------------------
Unique Visitors
```

---

## Average Dwell

```text
Total Dwell
-----------
Visitors
```

---

## Queue Depth

Computed from active visitors in billing zone.

---

## Abandonment Rate

```text
Visitors Leaving Billing Zone
Without Purchase
```

---

# 12. Anomaly Detection Design

Rule-based anomaly detection selected.

Reason:

* Transparent
* Explainable
* Reliable with limited historical data

---

## Queue Spike

Condition:

```text
Current Queue >
2 × Historical Average
```

---

## Conversion Drop

Condition:

```text
Today Conversion <
70% of 7-Day Average
```

---

## Dead Zone

Condition:

```text
No Visits In 30 Minutes
```

---

# 13. API Design

The API follows REST principles.

---

## POST /events/ingest

Purpose:

Event ingestion.

Characteristics:

* Idempotent
* Batch processing
* Partial success handling

---

## GET /metrics

Purpose:

Store KPIs.

---

## GET /funnel

Purpose:

Visitor conversion analysis.

---

## GET /heatmap

Purpose:

Zone popularity.

---

## GET /anomalies

Purpose:

Operational alerts.

---

## GET /health

Purpose:

Operational monitoring.

---

# 14. Logging Strategy

Structured JSON logging.

Example:

```json
{
  "trace_id": "abc123",
  "store_id": "STORE_BLR_002",
  "endpoint": "/metrics",
  "latency_ms": 41,
  "status_code": 200
}
```

Benefits:

* Searchability
* Monitoring
* Incident response

---

# 15. Failure Handling

## Database Down

Response:

```http
503 Service Unavailable
```

Structured error returned.

---

## Invalid Events

Rejected individually.

Valid events continue processing.

---

## Detection Confidence

Low confidence detections retained.

Confidence exposed to downstream systems.

---

# 16. Security Considerations

* Input validation via Pydantic
* No raw exceptions exposed
* UUID event identifiers
* Sanitized logs
* Read-only analytics endpoints

---

# 17. Testing Strategy

## Unit Tests

* Event generation
* Session creation
* Metrics calculations
* Anomaly detection

---

## Integration Tests

* Event ingestion
* Database persistence
* API endpoints

---

## Edge Cases

* Empty store
* All-staff clip
* Group entry
* Re-entry
* Zero purchases
* Queue buildup

---

# 18. Deployment Architecture

```text
Docker Compose
│
├── FastAPI
├── PostgreSQL
├── Redis
└── Streamlit Dashboard
```

Single command deployment:

```bash
docker compose up
```

---

# 19. AI-Assisted Decisions

## Decision 1

AI was used to compare:

* YOLOv8
* YOLOv9
* RT-DETR

Recommendation:

YOLOv8

Decision:

Accepted due to deployment simplicity.

---

## Decision 2

AI suggested MongoDB for event storage.

Decision:

Rejected.

Reason:

Analytics queries are aggregation-heavy and fit relational storage better.

---

## Decision 3

AI suggested Kafka for event transport.

Decision:

Rejected.

Reason:

Redis Streams provides sufficient throughput while reducing operational complexity.

---

# 20. Future Evolution

Potential future improvements:

* Kafka streaming
* Kubernetes deployment
* Multi-camera fusion
* Forecasting models
* Alert notifications
* Real-time recommendation engine
* Cloud-native architecture

---

End of Document
