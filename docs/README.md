---
type: index
status: active
last_updated: 2026-12-08
canonical: true
---

# Harness Autonomous SDLC — DemoBank End-to-End Demo

> **North Star:** AI coding agents write code at machine speed. Harness governs, secures, deploys, and protects it — from PR to production and beyond.

**App:** DemoBank — Flask banking app with intentional vulnerabilities + AI Chat Assistant
**Modality:** 100% from IDE — zero context switching
**Products:** Software Delivery Agent · Security Testing Agent · Runtime Protection Agent · AI SRE · Worker Agents · Expert Agents
**Pipeline:** `AI_SDLC_DemoBank_HC` — 5 stages: CI Build → Deploy DemoBank → Deploy MCP → Deploy MockOpenAI → QA Tests

---

## Demo Flow — 5 Phases

```
SHIFT LEFT                                                             SHIELD RIGHT
┌───────────────────────────────────────────────────────────────────┐  ┌───────────────────────────────────────┐
│ PHASE 1            PHASE 2             PHASE 3                    │  │ PHASE 4              PHASE 5          │
│ PR trigger →       Build 3 images →    Verify chain →             │→ │ Attack 3 vectors →   AI Discovery →   │
│ Build/Lint →       SBOM ×3 →           ITSM + Canary →            │  │ WAAP detection →     MCP Risk Score → │
│ TI + AI Evals →    SLSA ×3 →           CV + CAB Approval →        │  │ AI SRE response      AI Firewall →    │
│ Code Review +      Artifact Sign ×3 →  Rolling + FF rollout →     │  │                      Remediation fix  │
│ Unit Test Gen →    AIBOM + Gov →       QA + Newman traffic        │  │                      Worker+Expert    │
│ SAST/SCA →         AI SRE notify                                  │  │                                       │
│ Remediate                                                         │  │                                       │
└───────────────────────────────────────────────────────────────────┘  └───────────────────────────────────────┘
```

---

### Phase 1 — Shift Left: Build, Test, Secure Code
**Pipeline:** CI stage → StepGroup `PR Validation` (condition: `trigger.event == "PR"`)
**Acts:** 1 (inner loop coding), 2 (pipeline + review), 3 (security scan + remediation)

A developer builds an AI banking assistant using a coding agent. The PR auto-triggers the pipeline. Two parallel tracks execute:

**Track A — Build Validation:**
1. Build and Lint (pip install + py_compile)
2. Test Intelligence (pytest, `intelligenceMode: true` — only relevant tests) + AI Quality Gate (AiEval)

**Track B — Worker Agents + Security (parallel):**
- **Worker Agents:** Code Review (`code_reviewer`) + Unit Test Generator (`ca_code_unit_test_generator`) run in parallel
- **Security Scanning:** Gitleaks (secrets) + Harness SCA + Semgrep SAST run in parallel → Security Remediator (`security_analyzer`) triggers on HIGH findings

All agent-generated changes are committed and pushed via `Apply Fixes` step.

**Key message:** "The agent that writes the code cannot validate it."

| Doc | Purpose |
|-----|---------|
| [act-1-inner-loop.md](phase-1-shift-left/act-1-inner-loop.md) | Inner loop — coding agent builds feature |
| [act-2-pipeline-review.md](phase-1-shift-left/act-2-pipeline-review.md) | Pipeline auto-trigger, Test Intelligence, Code Review |
| [act-3-security-scan.md](phase-1-shift-left/act-3-security-scan.md) | SAST/SCA scan, triage, remediation |
| [vulnerability-catalog.md](phase-1-shift-left/vulnerability-catalog.md) | VULN-001 through VULN-010 reference |
| [prompts/](phase-1-shift-left/prompts/) | Execution prompt cards for Acts 1-3 |

---

### Phase 2 — Supply Chain: Build, Sign, Attest
**Pipeline:** CI stage → StepGroup `Build and Supply Chain` (condition: `branch == defaultBranch`)
**Acts:** Transition between Act 3 and Act 4 (embedded in pipeline stages)

After PR merge to default branch, the pipeline builds 3 Docker images, generates supply chain evidence for each, and produces an AIBOM:

1. **Extract Jira ID** from commit message
2. **Docker Build** — 3 images in parallel: `harnessbank-demo`, `mcp-financial-data`, `mock-openai`
3. **Supply Chain** — 9 steps in parallel (3 per image):
   - SBOM (`SscaOrchestration`, CycloneDX via cdxgen)
   - SLSA attestation (`provenance`, keyless signing)
   - Artifact Signing (`SscaArtifactSigning`, keyless)
4. **AIBOM** — AI Bill of Materials for MCP Financial Data (`SscaAibomOrchestration` with `AIBOM_Governance` policy enforcement)
5. **AI SRE Build Notification** — webhook notifies AI SRE of new build

**Key message:** "Every artifact is signed, scanned, and attested before it can deploy."

| Doc | Purpose |
|-----|---------|
| [supply-chain-gates.md](phase-2-supply-chain/supply-chain-gates.md) | SBOM, SLSA, artifact signing, AIBOM reference |
| [samples/aibom-demobank.json](samples/aibom-demobank.json) | Sample AIBOM output |
| [samples/slsa-provenance.json](samples/slsa-provenance.json) | Sample SLSA provenance |

---

### Phase 3 — Deploy: Governed Delivery + QA
**Pipeline:** Deploy DemoBank + Deploy MCP Financial Data + Deploy MockOpenAI + QA Tests stages
**Acts:** 4 (deploy gobernado)

Three services deploy with progressive governance. DemoBank gets the full treatment:

**Deploy DemoBank:**
1. **Supply Chain Verification** — SBOM Enforcement + SLSA Verification + Artifact Verification (parallel) + ITSM ticket → In Progress (Jira)
2. **Canary** — K8s canary (count: 2) → Portal healthcheck → AI Continuous Verification (5 min, sensitivity: LOW) → Canary delete
3. **CAB Approval** — Jira approval gate (wait for Approved/Done)
4. **Rolling Deploy** → ITSM → Done + AI SRE Deploy Notification
5. **Rollback** (on failure): Canary delete → ITSM → Rejected → Trigger `Kubernetes_Remediation` pipeline (webhook to `ca_manifest_remediation_v2`) → Rolling rollback

**Deploy MCP Financial Data:**
1. Supply Chain Verification (same 3 gates)
2. Rolling Deploy
3. **Feature Flags** progressive rollout: QA_Testers → Beta_Users → GA 90/10 → Full 100/0 (flags: `ai_chat_enabled`, `ai_chat_backend`)

**QA Tests (post-deploy):**
1. **Playwright** UI alignment test
2. **QA UI Analyzer** (`qa_ui_analyzer` agent — conditional on defects)
3. **AI Live Validation** (AiEval)
4. **Newman** N-S traffic generation (10 cycles × 35 requests — creates Traceable baseline for Phase 4)

**Key message:** "Governance is not a gate you pass once — it's the pipeline itself."

| Doc | Purpose |
|-----|---------|
| [act-4-deploy-gobernado.md](phase-3-deploy/act-4-deploy-gobernado.md) | Canary, CV, OPA, manifest remediation |
| [prompts/](phase-3-deploy/prompts/) | Execution prompt card for Act 4 |

---

### Phase 4 — Shield Right: Attack + Detect + Respond
**Pipeline:** Manual execution (scripts/attack-chain.sh or live demo)
**Acts:** 5 (attack chain), 6 (AI SRE response)

An AI-powered attacker executes a 3-vector attack chain: prompt injection → BOLA/IDOR → PII exfiltration. Each request returns 200 OK — a WAF sees nothing. The Runtime Protection Agent detects the behavioral pattern across N-S and E-W traffic (baseline from Newman traffic in Phase 3), correlates sessions, and blocks. AI SRE creates an incident, executes runbooks, and traces blast radius via SBOM.

**Key message:** "A WAF sees HTTP requests. WAAP sees attack chains."

| Doc | Purpose |
|-----|---------|
| [act-5-attack-chain.md](phase-4-shield-right/act-5-attack-chain.md) | 3-vector attack, WAAP behavioral detection |
| [act-6-incident-response.md](phase-4-shield-right/act-6-incident-response.md) | AI SRE, Remediation Tracker, SBOM blast radius |
| [la-caida-del-agente.md](phase-4-shield-right/la-caida-del-agente.md) | Rogue AI agent demo — "La Caída del Agente" |
| [traceable-config.md](phase-4-shield-right/traceable-config.md) | Traceable/WAAP configuration reference |
| [ai-sre-setup.md](phase-4-shield-right/ai-sre-setup.md) | AI SRE setup and webhook configuration |
| [prompts/](phase-4-shield-right/prompts/) | Execution prompt cards for Acts 5-6 |

---

### Phase 5 — AI Posture: Discover, Assess, Remediate
**Pipeline:** Manual demonstration (Traceable UI + Harness agents)
**Acts:** 7 (AI security)

The Runtime Protection Agent discovers AI assets in runtime traffic that the AIBOM (generated in Phase 2) cataloged at build time. MCP Risk Scores assess each AI endpoint. AI Firewall enforces protection policies. Worker and Expert Agents fix vulnerable code patterns identified across all phases.

**Key message:** "You can't secure AI you can't see. Discovery is the first act of defense."

| Doc | Purpose |
|-----|---------|
| [act-7-ai-security.md](phase-5-ai-posture/act-7-ai-security.md) | AI Discovery, MCP Risk Score, AI Firewall |
| [prompts/](phase-5-ai-posture/prompts/) | Execution prompt card for Act 7 |

---

## Cross-Cutting Docs

| Category | Docs |
|----------|------|
| **Ops** | [setup-guide](ops/setup-guide.md) · [demo-reset](ops/demo-reset-strategy.md) · [checklist](ops/demo-checklist.md) · [infra](ops/infrastructure-requirements.md) · [prompts-consolidated](ops/demo-prompts-consolidated.md) |
| **Architecture** | [architecture](architecture/architecture.md) · [diagrams](architecture/architecture-diagrams.md) |
| **Cosmos** | [setup](cosmos/setup-guide.md) · [brain-bundle](cosmos/brain-bundle.md) |
| **Reference** | [agent-industrialization](reference/agent-industrialization-guide.md) · [ai-evals](reference/ai-evals-guide.md) |

---

## Harness Platform Mapping

| Phase | Harness Agent | Capabilities Demonstrated |
|-------|--------------|--------------------------|
| 1 | Software Delivery Agent + Security Testing Agent | CI, Test Intelligence, AiEval, Code Review, Unit Test Gen, Gitleaks, AI SAST, SCA, Remediation |
| 2 | Security Testing Agent (SCS) | Docker Build, SBOM (CycloneDX/cdxgen), SLSA (keyless), Artifact Signing (keyless), AIBOM + Governance |
| 3 | Software Delivery Agent | CD, Supply Chain Verification, ITSM (Jira), Canary, CV, CAB Approval, Rolling Deploy, Feature Flags, Playwright, QA UI Analyzer, AiEval, Newman |
| 4 | Runtime Protection Agent + AI SRE | API Posture, API Advanced Protection, AI Firewall, Incident Management, Runbooks |
| 5 | Runtime Protection Agent + SCS | AI Discovery, MCP Risk Score, AI Firewall enforcement |
| **Foundation** | Agent Harness | 5 Worker Agents (`code_reviewer`, `ca_code_unit_test_generator`, `security_analyzer`, `qa_ui_analyzer`, `ca_manifest_remediation_v2`), Expert Agents, SDLC Knowledge Graph, Governed Orchestration, OPA |

## Worker Agents in Pipeline

| Agent | Phase | Trigger | Purpose |
|-------|-------|---------|---------|
| `code_reviewer` | 1 | Every PR | Structured code review with gap detection |
| `ca_code_unit_test_generator` | 1 | Every PR | Generate missing unit tests |
| `security_analyzer` | 1 | HIGH SAST/SCA findings | Auto-remediate security vulnerabilities |
| `qa_ui_analyzer` | 3 | Playwright defects found | Analyze and report UI alignment issues |
| `ca_manifest_remediation_v2` | 3 | Deploy rollback trigger | Diagnose K8s failures, patch manifests |
