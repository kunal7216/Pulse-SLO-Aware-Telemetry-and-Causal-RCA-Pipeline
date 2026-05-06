Pulse — SLO-Aware Telemetry and Causal RCA Pipeline
Pulse is a production-style observability and telemetry pipeline built to process logs, metrics, traces, and service events for distributed systems.
It focuses on SLO burn-rate alerting, Kafka-based telemetry ingestion, OpenTelemetry-style trace correlation, service dependency analysis, and causal root-cause analysis.
---
Table of Contents
Project Overview
Problem Statement
Core Idea
Key Features
Architecture
Telemetry Workflow
SLO Burn-Rate Alerting
Causal RCA
Incident Severity
Dashboard Metrics
Tech Stack
Project Structure
API Endpoints
Running Locally
Docker
Future Enhancements
Interview Talking Points
---
Project Overview
Pulse simulates how modern observability platforms detect and analyze production incidents. It processes service-level telemetry and identifies reliability issues such as:
Latency spikes
Error bursts
Throughput drops
Kafka lag
Dependency degradation
Availability risk
SLO violations
The project demonstrates backend platform engineering concepts commonly used in tools like Datadog, Grafana, New Relic, and internal SRE platforms.
---
Problem Statement
Distributed systems generate large volumes of telemetry. Traditional alerting often relies on static thresholds, which can create noisy alerts or miss real customer-impacting incidents.
Common challenges include:
Too many unrelated alerts
No clear root cause
No trace correlation
No service dependency mapping
No SLO-based prioritization
No visibility into incident propagation
Pulse addresses these problems by grouping telemetry signals, calculating severity, and producing causal RCA insights.
---
Core Idea
Pulse follows this principle:
> Observability is not only about collecting metrics; it is about converting telemetry into actionable incident intelligence.
The system ingests telemetry, analyzes service health, calculates SLO burn rate, detects anomalies, and identifies likely failure propagation paths.
---
Key Features
1. Telemetry Ingestion
Pulse processes telemetry events such as:
Logs
Metrics
Traces
Service events
Kafka lag signals
Dependency health reports
2. Kafka-Style Pipeline
The project uses a Kafka-style design for real-time event processing. Telemetry events are modeled as streaming inputs that can be processed independently and correlated later.
3. SLO Burn-Rate Alerting
SLO burn-rate logic helps prioritize incidents based on how quickly the error budget is being consumed.
4. Causal Root-Cause Analysis
Pulse correlates:
OpenTelemetry-style traces
Kafka lag
Logs
Metrics
Dependency signals
Incident timelines
to infer likely failure propagation.
5. Incident Severity Classification
Incidents are classified using:
Latency degradation
Error rate
Availability risk
Customer impact
Dependency failure
Kafka lag
6. Dashboard Metrics
Pulse exposes dashboard data for:
Total telemetry events
Detected incidents
Critical incidents
Average latency
Kafka lag
SLO status
---
Architecture
```text
Service Events / Logs / Metrics / Traces
              |
              v
      Telemetry Controller
              |
              v
      Telemetry Service
              |
    +---------+----------+
    |                    |
    v                    v
Anomaly Detector      SLO Engine
    |                    |
    +---------+----------+
              |
              v
      Causal RCA Engine
              |
              v
      Incident Repository
              |
              v
      Dashboard API
```
---
Telemetry Workflow
```text
1. Service emits telemetry event
2. Pulse stores the event
3. Analyzer checks latency, errors, throughput, and Kafka lag
4. SLO burn-rate engine calculates error-budget risk
5. RCA engine correlates service dependency signals
6. Incident is created or updated
7. Dashboard exposes operational status
```
---
SLO Burn-Rate Alerting
SLO burn-rate alerting determines how quickly a service is consuming its error budget.
Example:
```text
SLO Target: 99.9%
Error Budget: 0.1%
Current Error Rate: 2.0%
Burn Rate: High
Incident Priority: Critical
```
This is better than static threshold alerting because it connects incidents to reliability goals and user impact.
---
Causal RCA
Causal root-cause analysis attempts to identify the failure path.
Example:
```text
Kafka Lag Increased
        ↓
Consumer Processing Delayed
        ↓
Notification Service Latency Increased
        ↓
Checkout Timeout Rate Increased
```
Probable root cause:
```text
Kafka consumer backlog
```
---
Incident Severity
Severity is calculated using multiple signals:
Signal	Example
Latency	p95 latency increased
Error rate	5xx errors increased
Throughput	Requests dropped
Kafka lag	Consumer group lag high
Dependency health	Database or cache degraded
User impact	Checkout failure increased
---
Dashboard Metrics
Example dashboard response:
```json
{
  "totalEvents": 1200,
  "activeIncidents": 5,
  "criticalIncidents": 1,
  "averageLatencyMs": 230,
  "kafkaLag": 850,
  "sloStatus": "AT_RISK"
}
```
---
Tech Stack
Category	Technology
Language	Java 17
Backend	Spring Boot 3
Event Streaming Concept	Kafka
Database	H2 / PostgreSQL-ready
Observability	OpenTelemetry-style traces
Dashboard	Grafana-ready metrics
Persistence	Spring Data JPA
API Docs	Swagger / OpenAPI
DevOps	Docker, Docker Compose
---
Project Structure
```text
pulse-slo-telemetry-rca-pipeline/
├── pom.xml
├── Dockerfile
├── docker-compose.yml
├── README.md
├── .gitignore
└── src/main/
    ├── java/com/kunal/pulse/
    │   ├── PulseApplication.java
    │   ├── controller/
    │   ├── dto/
    │   ├── model/
    │   ├── repo/
    │   └── service/
    └── resources/
        └── application.properties
```
---
API Endpoints
Method	Endpoint	Description
POST	`/api/telemetry`	Ingest telemetry event
GET	`/api/telemetry`	List telemetry events
GET	`/api/incidents`	List detected incidents
GET	`/api/dashboard`	Dashboard metrics
---
Running Locally
```bash
git clone https://github.com/kunal7216/pulse-slo-telemetry-rca-pipeline.git
cd pulse-slo-telemetry-rca-pipeline
mvn spring-boot:run
```
Application URL:
```text
http://localhost:8080
```
Swagger:
```text
http://localhost:8080/swagger-ui.html
```
---
Example Telemetry Event
```bash
curl -X POST http://localhost:8080/api/telemetry \
  -H "Content-Type: application/json" \
  -d '{
    "serviceName": "checkout-service",
    "latencyMs": 780,
    "errorRate": 0.12,
    "throughput": 300,
    "kafkaLag": 900,
    "dependencyStatus": "DEGRADED",
    "traceId": "trace-123"
  }'
```
Expected behavior:
```text
Incident may be created if latency, error rate, or Kafka lag crosses risk thresholds.
```
---
Docker
```bash
mvn clean package
docker build -t pulse-slo-telemetry-rca-pipeline .
docker run -p 8080:8080 pulse-slo-telemetry-rca-pipeline
```
Or:
```bash
docker compose up --build
```
---
Future Enhancements
Real Kafka ingestion
Prometheus metrics
Grafana dashboards
Real OpenTelemetry SDK
PostgreSQL persistence
Service dependency graph UI
Alert deduplication
Adaptive sampling
RCA confidence score
Slack/email alert integration

Author
Kunal Kumar
