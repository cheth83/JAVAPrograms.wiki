## 1. Performance & Scalability
API response times. <br>
Load balancers <br>
Event-driven scaling (Kafka, pub/sub) <br>

## 2. Reliability & Availability
High availability architecture (active-active) <br>
Zero-downtime deployments <br>
SLAs, SLOs, SLIs <br>

## 3. Security
Authentication & authorization (OAuth, JWT, OPA etc.) <br>
Secure coding practices (input validation, sanitization) <br>
Secrets management (Vault, Azure Key Vault etc.) <br>
Encryption in transit and at rest <br>

## 4. Maintainability & Code Quality
Code review standards <br>
Automated testing pipeline <br>
Clean architecture, modular design <br>
Readability, testability <br>

## 5. Observability
Logging – structured logs, correlation IDs <br>
Metrics – request rates, latency, error rate <br>
Tracing – distributed tracing (Jaeger, OpenTelemetry) <br>
Dashboards & alerts <br>
Root cause analysis (RCA) culture <br>


### SLAs, SLOs, SLIs
#### SLI — Service Level Indicator
Definition: A quantitative metric that indicates how well a service is performing. <br>
Think of SLIs as measurements: <br>
Latency (e.g., 95th percentile response time) <br>
Availability (uptime %) <br>
Error rate <br>
Throughput <br>
Durability (e.g., data loss rate) <br>

Examples: <br>
“99.9% of requests return HTTP 200.” <br>
“p95 latency of checkout API should be under 300ms.” <br>

Interview Tip: <br>
Say that SLIs come from logs, metrics systems (CloudWatch, Prometheus), or traces. <br>

#### SLO — Service Level Objective
Definition:A target/goal defined for an SLI. <br>
It is an internal, engineering-driven objective used for reliability. <br>
Examples: <br>
“Checkout API should have 99.95% availability per quarter.” <br>
“p95 latency < 300ms for peak hours.” <br>

SLOs create error budgets: 
If SLO = 99.9% uptime → error budget is 0.1% downtime allowed. <br>
Without a good SLO: Teams over-engineer OR ignore reliability. <br>

#### SLA — Service Level Agreement
Definition:A formal contract with customers or internal business stakeholders. Carries penalties if violated.
Examples: <br>
“If our payments service is down more than 0.5% per quarter, we refund fees to partners.” <br>
“We guarantee 99.9% uptime for enterprise customers.” <br>

Key point: <br>
SLAs are business-level and legal; SLOs are engineering-level. <br>


### Threat modeling using STRIDE
Threat modeling is a structured process for identifying and mitigating potential security threats in a system before they occur. <br>
It helps engineering teams answer: <br>
What can go wrong? <br>
How serious is it? <br>
What should we do to prevent it? <br>

STRIDE is the most commonly used framework for classifying threats. <br>
Spoofing: Pretending to be someone else <br>
Tampering: Modifying data or code <br>
Repudiation: Denying actions without proof <br>
Information Disclosure: Unauthorized data exposure <br>
Denial of Service (DoS): Making service unavailable <br>
Elevation of Privilege: Gaining unauthorized access level <br>

