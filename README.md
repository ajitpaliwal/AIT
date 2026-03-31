# ⚡ ATI Platform — Autonomous Test Intelligence

> **The first self-healing, AI-powered QA architect for Java/Spring Boot projects.**  
> ATI goes beyond code generation — it continuously learns from production behaviour,  
> predicts bugs before they ship, and autonomously evolves your test suite.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                      ATI Platform                                │
│                                                                   │
│  ┌─────────────────┐   ┌──────────────────┐  ┌───────────────┐  │
│  │  React Frontend  │   │  Spring Boot API  │  │  ATI Agent    │  │
│  │  (Dashboard)     │◄──│  (Java 21)        │◄─│  (-javaagent) │  │
│  └─────────────────┘   └──────────────────┘  └───────────────┘  │
│                               │  │                                │
│          ┌────────────────────┘  └──────────────────┐            │
│          ▼                                           ▼            │
│  ┌──────────────────┐                    ┌─────────────────────┐ │
│  │ Code Intelligence │                    │  Claude AI Service  │ │
│  │ Engine (JavaParser│                    │  (Anthropic API)    │ │
│  │ + AST + Graph)    │                    │  - Test generation  │ │
│  └──────────────────┘                    │  - Bug prediction   │ │
│          │                                │  - Edge case detect │ │
│          ▼                                └─────────────────────┘ │
│  ┌──────────────────┐   ┌──────────────────────────────────────┐ │
│  │  Risk Scoring    │   │        GitHub Integration             │ │
│  │  Engine          │   │  - Webhook receiver (PR events)       │ │
│  │  (4-factor score)│   │  - JWT App auth                       │ │
│  └──────────────────┘   │  - PR comments + commit status        │ │
│          │               └──────────────────────────────────────┘ │
│          ▼                                                         │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  Data Layer: PostgreSQL + Redis + OpenTelemetry Collector    │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## Project Structure

```
ati-platform/
├── settings.gradle                      # Gradle multi-module root
├── build.gradle                         # Shared build config (Java 21)
├── docker-compose.yml                   # Full dev stack
├── .github/workflows/ci.yml             # CI/CD pipeline
│
├── ati-backend/                         # Spring Boot 3.2 backend
│   ├── build.gradle                     # Dependencies + JaCoCo + PIT config
│   ├── Dockerfile
│   └── src/main/java/com/ati/
│       ├── ATIPlatformApplication.java  # Entry point
│       ├── config/
│       │   ├── ATIProperties.java       # Typed config binding
│       │   └── SecurityConfig.java
│       ├── engine/
│       │   ├── CodeIntelligenceEngine.java  # AST analysis (JavaParser)
│       │   └── RiskScoringEngine.java       # 4-factor risk scoring
│       ├── service/
│       │   ├── ClaudeAIService.java         # Claude API integration
│       │   ├── PrReviewService.java         # PR analysis pipeline
│       │   ├── ProjectScanService.java      # JGit + full/incremental scans
│       │   ├── GitHubApiService.java        # GitHub App JWT auth + API
│       │   └── RuntimeTelemetryService.java # OTel traffic capture
│       ├── controller/
│       │   └── Controllers.java             # REST APIs (Risk, Tests, Telemetry, Coverage)
│       ├── webhook/
│       │   └── GitHubWebhookController.java # Webhook HMAC verification + dispatch
│       └── model/
│           └── Entities.java                # JPA entities
│
└── ati-agent/                           # Java instrumentation agent
    ├── build.gradle                     # Fat JAR with premain manifest
    └── src/main/java/com/ati/agent/
        └── ATIJavaAgent.java            # ByteBuddy + OTel agent
```

---

## Quick Start

### Prerequisites
- Docker + Docker Compose
- Java 21 (for local development)
- A Claude API key (get one at [console.anthropic.com](https://console.anthropic.com))
- A GitHub App (for PR review features)

### 1. Clone and configure

```bash
git clone https://github.com/your-org/ati-platform.git
cd ati-platform

# Set required secrets
export CLAUDE_API_KEY=sk-ant-...
export GITHUB_APP_ID=123456
export GITHUB_WEBHOOK_SECRET=your-webhook-secret
export GITHUB_INSTALLATION_ID=987654
# Place your GitHub App private key at:
# docker/github-app-private-key.pem
```

### 2. Start the full stack

```bash
docker-compose up -d
```

Services started:
| Service | URL |
|---------|-----|
| ATI Backend API | http://localhost:8080/api |
| ATI Frontend    | http://localhost:3000 |
| Grafana         | http://localhost:3001 (admin/admin) |
| Prometheus      | http://localhost:9090 |
| PostgreSQL      | localhost:5432 |
| Redis           | localhost:6379 |

### 3. Local development (without Docker)

```bash
# Start only infrastructure
docker-compose up -d postgres redis otel-collector

# Run backend
cd ati-platform
./gradlew :ati-backend:bootRun \
  -Dspring.profiles.active=local \
  -DCLAUDE_API_KEY=$CLAUDE_API_KEY
```

---

## Configuration

All config lives in `ati-backend/src/main/resources/application.yml`.  
Key sections:

```yaml
ati:
  claude:
    api-key: ${CLAUDE_API_KEY}          # Required for AI features
    model: claude-sonnet-4-20250514

  github:
    app-id: ${GITHUB_APP_ID}
    webhook-secret: ${GITHUB_WEBHOOK_SECRET}

  risk:
    critical-threshold: 75              # Score ≥ 75 → CRITICAL
    complexity-weight: 0.30             # Adjust factor weights
    bug-history-weight: 0.30

  pr-review:
    comment-on-pr: true                 # Post analysis as PR comment
    block-merge-on-critical: false      # Optionally gate merges
```

---

## REST API Reference

### Risk Analysis
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/scan/{owner}/{repo}` | Trigger full project scan |
| `GET`  | `/api/risk/{owner}/{repo}/modules` | Get risk dashboard |

### Test Generation
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/tests/generate` | Generate tests for a class |
| `POST` | `/api/tests/regression` | Generate regression from prod failure |
| `POST` | `/api/tests/edge-cases` | Discover edge cases |

### Telemetry (for ATI Agent)
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/telemetry/ingest` | Batch ingest from Java agent |
| `GET`  | `/api/telemetry/summary` | Traffic heatmap |

### Coverage
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/coverage/jacoco` | Upload JaCoCo XML from CI |
| `POST` | `/api/coverage/pitest` | Upload PIT mutation XML from CI |
| `GET`  | `/api/coverage/{projectId}` | Get current coverage metrics |

---

## ATI Java Agent

Attach to any Java application to stream runtime telemetry back to ATI:

```bash
java \
  -javaagent:ati-agent-1.0.0.jar \
  -Dati.backend.url=http://your-ati-host/api \
  -Dati.project.id=payment-service \
  -Dati.instrument.packages=com.yourcompany \
  -jar payment-service.jar
```

The agent instruments:
- **Spring MVC** — captures all HTTP request/response metrics
- **HttpServlet** — fallback for non-Spring apps
- **Business classes** — execution timing, exception capture

Telemetry is batched and flushed every 10 seconds to minimise overhead (<1% CPU impact).

---

## GitHub App Setup

1. Go to **GitHub Settings → Developer settings → GitHub Apps → New GitHub App**
2. Set Webhook URL: `https://your-ati-host/api/webhook/github`
3. Set a Webhook Secret (put it in `GITHUB_WEBHOOK_SECRET`)
4. Required permissions:
   - **Pull requests**: Read & Write
   - **Contents**: Read
   - **Commit statuses**: Read & Write
   - **Metadata**: Read
5. Subscribe to events: `pull_request`, `push`, `installation`
6. Generate a private key and save as `docker/github-app-private-key.pem`
7. Install the app on your repositories

---

## Running Tests

```bash
# Unit tests only
./gradlew :ati-backend:test

# Tests + JaCoCo coverage report
./gradlew :ati-backend:jacocoTestReport
open ati-backend/build/reports/jacoco/html/index.html

# Full quality check: tests + coverage verification + PIT mutation testing
./gradlew :ati-backend:qualityCheck

# PIT report
open ati-backend/build/reports/pitest/index.html

# Build ATI Java Agent JAR
./gradlew :ati-agent:jar
ls ati-agent/build/libs/
```

---

## CI/CD Pipeline

The GitHub Actions workflow (`.github/workflows/ci.yml`) runs:

| Step | Trigger | Description |
|------|---------|-------------|
| Build & Unit Tests | Every PR + push | Compile + JUnit 5 + JaCoCo (70% threshold) |
| Coverage Gate | Every PR + push | Fails if coverage drops below 70% |
| PIT Mutation Testing | `main` branch only | Full mutation analysis (expensive) |
| Docker Build | `main` only | Push image to GHCR |
| Agent Build | Every PR + push | Build `ati-agent.jar` artifact |
| Nightly Mutation Scan | 2am UTC daily | Deep mutation coverage |

---

## Test Intelligence Score

ATI calculates a composite **Test Intelligence Score** (0–100):

```
Score = (Code Coverage × 0.25)
      + (Mutation Coverage × 0.30)    ← most important
      + (Edge Case Coverage × 0.20)
      + (Regression Safety × 0.25)
```

This becomes the industry benchmark metric — richer than coverage alone.

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Backend | Spring Boot 3.2, Java 21, Gradle |
| AST Analysis | JavaParser 3.25 + Symbol Solver |
| AI | Anthropic Claude API (claude-sonnet-4) |
| Coverage | JaCoCo 0.8.11 |
| Mutation Testing | PIT 1.15 (DEFAULTS + STRONGER mutators) |
| Version Control | JGit 6.8, GitHub App (JWT auth) |
| Runtime Capture | OpenTelemetry 1.36, ByteBuddy 1.14 |
| Database | PostgreSQL 16, Liquibase migrations |
| Cache | Redis 7 + Caffeine (L1+L2) |
| Resilience | Resilience4j (circuit breaker, retry, rate limiter) |
| Monitoring | Prometheus + Grafana |
| CI/CD | GitHub Actions |
| Containers | Docker + Docker Compose |
