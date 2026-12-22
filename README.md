# DemoBank AI SDLC

> **WARNING: This application is intentionally vulnerable. It must only be used in a local or isolated demo environment. Do not deploy to production. Do not connect to real banks, payment systems, or customer data.**

A demo banking application built to showcase an AI-native SDLC using Claude Code, Harness Pipelines, Harness Worker Agents, Semgrep/SAST, and Kubernetes deployment remediation.

## What is this?

DemoBank AI SDLC is a deliberately imperfect Python (Flask) banking app that supports a live demo across 5 CI/CD phases:

1. **Shift Left** — Coding agent adds AI feature → PR triggers pipeline → Test Intelligence + Code Review Agent + SAST/SCA → Remediation Agent fixes vulns
2. **Supply Chain** — Docker build (3 images) → SBOM × 3 → SLSA × 3 → Artifact Signing × 3 → AIBOM with governance
3. **Deploy** — Supply chain verification → ITSM → Canary + CV → CAB Approval → Rolling deploy → Feature Flags progressive rollout → QA Tests
4. **Shield Right** — 3-vector attack chain → WAAP behavioral detection (N-S + E-W) → AI SRE incident response
5. **AI Posture** — AI Discovery → MCP Risk Score → AI Firewall → Worker/Expert Agent remediation

See [`docs/README.md`](docs/README.md) for the full 5-phase demo guide with act-by-act walkthroughs.

## Running Locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
python -m scripts.seed
python -m app.server
```

The app starts on http://localhost:3000.

## Running with Docker Compose

```bash
docker compose up --build
```

Starts all 3 services: DemoBank (:3000), MCP Financial Data (:5001), Mock OpenAI (:5002).

## Running Tests

```bash
pytest
```

Tests emit a JUnit XML report to `test-results/junit.xml` for Harness Test Intelligence.

## Running the Demo Semgrep Scan

Requires [Semgrep](https://semgrep.dev/docs/getting-started/) to be installed.

```bash
semgrep scan --config .semgrep.yml app/
```

Expected findings: SQL injection, command injection, reflected XSS, insecure CORS, prompt injection, PII leak, BOLA/IDOR.

## Building the Docker Image

```bash
docker build -t harnessbank-demo:latest .
docker run -p 3000:3000 harnessbank-demo:latest
```

## Deploying to Kubernetes

```bash
kubectl apply -f deploy/k8s/base/namespace.yaml
kubectl apply -f deploy/k8s/base/configmap.yaml
kubectl apply -f deploy/k8s/demobank/deployment.yaml
kubectl apply -f deploy/k8s/demobank/service.yaml
```

Note: The initial deployment will fail because the readiness probe points to `/healthz` instead of `/health`. This is intentional — the Manifest Remediator Agent demonstrates the fix.

## Project Structure

```
.
├── app/                  # Flask app (app.py, server.py, db.py, config.py, routes/, templates/, static/)
├── tests/                # pytest + Flask test client
├── scripts/              # seed.py, demo-reset.sh, attack-chain.sh, smoke-test.sh
├── services/
│   ├── mcp-financial-data/   # AI enrichment MCP service (Flask :5001)
│   └── mock-openai/          # LLM mock for demo isolation (Flask :5002)
├── deploy/               # K8s manifests, Traceable configs, Helm values
├── .harness/             # Pipeline YAML, services, environments, OPA policies
├── docs/                 # 5-phase demo guide (see docs/README.md)
│   ├── phase-1-shift-left/   # Acts 1-3: build, test, secure code
│   ├── phase-2-supply-chain/ # SBOM, SLSA, artifact signing, AIBOM
│   ├── phase-3-deploy/       # Act 4: canary, CV, feature flags
│   ├── phase-4-shield-right/ # Acts 5-6: attack chain, WAAP, AI SRE
│   ├── phase-5-ai-posture/   # Act 7: AI discovery, AI firewall
│   ├── ops/                  # Setup, reset, checklist, infra
│   ├── architecture/         # Architecture docs + diagrams
│   └── cosmos/               # Cosmos AI factory guides
├── requirements.txt      # Runtime dependencies
├── requirements-dev.txt  # Dev/test dependencies
├── pytest.ini            # pytest + JUnit report config for Harness TI
├── .semgrep.yml          # Deterministic demo Semgrep rules (7 vulns)
├── Dockerfile            # DemoBank image
├── docker-compose.yml    # Local 3-service stack
└── CHANGELOG.md
```

## Intentional Vulnerabilities (STATE 0)

| ID       | Type                  | Severity | Location                   |
|----------|-----------------------|----------|----------------------------|
| VULN-001 | SQL Injection         | ERROR    | app/routes/accounts.py     |
| VULN-002 | Command Injection     | ERROR    | app/routes/admin.py        |
| VULN-006 | Reflected XSS         | WARNING  | app/app.py                 |
| VULN-007 | Insecure CORS         | WARNING  | app/app.py                 |

Act 1 adds: VULN-008 (Prompt Injection), VULN-009 (PII Leak), VULN-010 (BOLA/IDOR).
See [`docs/phase-1-shift-left/vulnerability-catalog.md`](docs/phase-1-shift-left/vulnerability-catalog.md) for the full catalog.

## License

MIT
