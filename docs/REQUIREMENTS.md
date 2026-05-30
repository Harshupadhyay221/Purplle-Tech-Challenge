# Store Intelligence Platform

### Software Requirements Specification (SRS)

Version: 1.0

Author: Harsh

Project: Retail Store Intelligence System

---

# 1. Introduction

## 1.1 Purpose

This document defines the functional and non-functional requirements for the Store Intelligence Platform.

The objective of the system is to transform raw CCTV footage from physical retail stores into actionable business intelligence by detecting customer behavior, generating structured events, computing operational metrics, identifying anomalies, and exposing insights through a production-ready API and dashboard.

The platform aims to improve the accuracy and usability of the following business KPI:

**North Star Metric**

```text
Offline Store Conversion Rate

Conversion Rate =
Visitors Who Completed Purchase
--------------------------------
Total Unique Visitors
```

---

## 1.2 Scope

The system shall:

* Process raw CCTV footage.
* Detect and track visitors.
* Identify customer movement across store zones.
* Detect entry and exit events.
* Identify visitor re-entry.
* Exclude staff members from customer analytics.
* Generate structured behavioral events.
* Correlate visitor sessions with POS transactions.
* Compute real-time store metrics.
* Detect operational anomalies.
* Expose analytics through REST APIs.
* Provide a live dashboard displaying operational metrics.

---

## 1.3 Stakeholders

### Business Stakeholders

* Store Operations Team
* Regional Managers
* Retail Analytics Team
* Executive Leadership

### Technical Stakeholders

* Data Engineers
* Backend Engineers
* ML Engineers
* DevOps Engineers

---

# 2. Business Objectives

The system shall answer the following business questions:

| Business Question                      | Expected Output        |
| -------------------------------------- | ---------------------- |
| How many customers visited today?      | Unique Visitor Count   |
| How many customers purchased?          | Conversion Rate        |
| Which zones receive maximum attention? | Heatmap Analytics      |
| Which zones have low engagement?       | Dead Zone Detection    |
| Are billing queues increasing?         | Queue Spike Alerts     |
| Is conversion declining?               | Conversion Drop Alerts |
| Are any store feeds stale?             | Health Monitoring      |

---

# 3. System Overview

The system consists of five major components:

```text
Raw CCTV Clips
        │
        ▼
Detection Layer
        │
        ▼
Event Generation Layer
        │
        ▼
Event Streaming Layer
        │
        ▼
Intelligence API
        │
        ▼
Dashboard & Monitoring
```

---

# 4. Functional Requirements

## FR-1 Visitor Detection

### Description

The system shall detect all visible persons appearing in CCTV footage.

### Inputs

* Video Frames

### Outputs

* Bounding Box Coordinates
* Detection Confidence

### Acceptance Criteria

* Person detections must contain confidence scores.
* Low confidence detections must not be silently discarded.

---

## FR-2 Visitor Tracking

### Description

The system shall assign a unique tracking identifier to every detected visitor.

### Acceptance Criteria

* Tracking ID shall remain stable across consecutive frames.
* Multiple visitors entering simultaneously shall receive unique identifiers.

---

## FR-3 Entry Detection

### Description

The system shall detect inbound movement across the store entry boundary.

### Acceptance Criteria

* ENTRY event generated once per visit.
* New visitor session created.

---

## FR-4 Exit Detection

### Description

The system shall detect outbound movement across the store entry boundary.

### Acceptance Criteria

* EXIT event generated.
* Visitor session marked complete.

---

## FR-5 Re-entry Detection

### Description

The system shall identify returning visitors after a previous exit.

### Acceptance Criteria

* REENTRY event generated.
* Duplicate visitor counting avoided.

---

## FR-6 Zone Tracking

### Description

The system shall detect visitor movement between store zones.

### Acceptance Criteria

* ZONE_ENTER event generated.
* ZONE_EXIT event generated.
* Zone association derived from store layout definitions.

---

## FR-7 Dwell Time Tracking

### Description

The system shall measure visitor time spent in zones.

### Acceptance Criteria

* ZONE_DWELL event emitted every 30 seconds.
* Dwell duration stored in milliseconds.

---

## FR-8 Queue Detection

### Description

The system shall estimate billing queue depth.

### Acceptance Criteria

* Queue depth calculated in real time.
* BILLING_QUEUE_JOIN event emitted when applicable.

---

## FR-9 Staff Identification

### Description

The system shall identify store employees.

### Acceptance Criteria

* Staff flagged using is_staff=true.
* Staff excluded from customer analytics.

---

## FR-10 Event Generation

### Description

The system shall emit structured events conforming to the defined schema.

### Acceptance Criteria

* Unique event_id.
* ISO-8601 timestamp.
* Schema validation passes.

---

## FR-11 Event Ingestion API

### Endpoint

```http
POST /events/ingest
```

### Requirements

* Accept batches up to 500 events.
* Validate payload.
* Deduplicate events.
* Persist valid events.
* Return structured validation errors.

### Acceptance Criteria

* Idempotent behavior.
* Duplicate events ignored.

---

## FR-12 Metrics API

### Endpoint

```http
GET /stores/{store_id}/metrics
```

### Outputs

* Unique Visitors
* Conversion Rate
* Average Dwell Time
* Queue Depth
* Abandonment Rate

---

## FR-13 Funnel Analytics API

### Endpoint

```http
GET /stores/{store_id}/funnel
```

### Outputs

```text
Entry
 ↓
Zone Visit
 ↓
Billing Queue
 ↓
Purchase
```

### Acceptance Criteria

* Session-based calculations.
* Re-entry deduplication supported.

---

## FR-14 Heatmap API

### Endpoint

```http
GET /stores/{store_id}/heatmap
```

### Outputs

* Zone Frequency
* Average Dwell
* Confidence Score

---

## FR-15 Anomaly Detection API

### Endpoint

```http
GET /stores/{store_id}/anomalies
```

### Supported Anomalies

* Queue Spike
* Conversion Drop
* Dead Zone

### Severity Levels

* INFO
* WARN
* CRITICAL

---

## FR-16 Health Endpoint

### Endpoint

```http
GET /health
```

### Outputs

* Service Status
* Last Event Timestamp
* Feed Health

---

# 5. Non-Functional Requirements

## NFR-1 Performance

* Event ingestion response < 500ms.
* Metrics endpoint response < 1 second.
* Dashboard refresh every 5 seconds.

---

## NFR-2 Reliability

* No data loss during ingestion.
* Duplicate event protection.
* Graceful recovery from service restarts.

---

## NFR-3 Scalability

System shall support:

* 40 stores.
* 3 cameras per store.
* 15 FPS footage.
* Concurrent event ingestion.

---

## NFR-4 Availability

Target availability:

```text
99.5%
```

during store operating hours.

---

## NFR-5 Security

* Input validation on all APIs.
* Structured error responses.
* No stack traces exposed to clients.

---

## NFR-6 Observability

Every request shall log:

* trace_id
* endpoint
* latency_ms
* status_code
* store_id

---

## NFR-7 Maintainability

* Modular architecture.
* Unit tests.
* Integration tests.
* Documentation for all public APIs.

---

# 6. Assumptions

* Cameras remain fixed.
* Store layouts are accurate.
* POS timestamps are reliable.
* Video timestamps are synchronized.
* Staff uniforms remain consistent.

---

# 7. Constraints

* Face recognition is prohibited.
* Customer identity is unavailable.
* Re-identification must use visual embeddings and tracking.
* System must operate using anonymized footage.

---

# 8. Acceptance Criteria

The project is considered complete when:

1. Detection pipeline generates valid events.
2. Events are successfully ingested.
3. Metrics API returns correct analytics.
4. Funnel calculations are accurate.
5. Health endpoint reports system status.
6. Docker Compose starts the entire platform.
7. Tests achieve minimum 70% statement coverage.
8. DESIGN.md and CHOICES.md are completed.
9. Dashboard displays live metrics.
10. All required challenge endpoints are functional.

---

# 9. Future Enhancements

* Multi-store aggregation
* Forecasting models
* Queue prediction
* Product affinity analysis
* Real-time alerting via Slack
* Camera failure detection
* Stream processing with Kafka
* Cloud deployment on Kubernetes

---

# 10. Success Metrics

| Metric                      | Target |
| --------------------------- | ------ |
| Entry Detection Accuracy    | >85%   |
| Re-entry Detection Accuracy | >75%   |
| Event Validation Success    | >99%   |
| API Availability            | >99.5% |
| Test Coverage               | >70%   |
| Dashboard Refresh Time      | <5 sec |

---

End of Document
