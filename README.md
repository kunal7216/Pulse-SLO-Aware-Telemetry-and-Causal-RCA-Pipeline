# Pulse — SLO-Aware Telemetry and Causal RCA Pipeline

Pulse simulates a Kafka-style observability pipeline that ingests service telemetry, calculates SLO burn rate, detects incidents, and produces causal RCA hints.

Run: `mvn spring-boot:run`  
Swagger: http://localhost:8080/swagger-ui.html

```bash
curl -X POST http://localhost:8080/api/telemetry -H "Content-Type: application/json" -d '{"serviceName":"checkout","latencyMs":800,"errorRate":8.5,"kafkaLag":1200,"dependency":"payment-db"}'
curl http://localhost:8080/api/incidents
curl http://localhost:8080/api/dashboard
```
