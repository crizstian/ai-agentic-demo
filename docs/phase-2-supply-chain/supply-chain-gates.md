---
type: phase-guide
status: active
last_updated: 2026-12-08
---

# Phase 2: Supply Chain Security — Build, Sign, Attest

> After PR merge to default branch, the pipeline builds 3 Docker images, generates supply chain evidence for each, and produces an AIBOM. Nothing deploys without a verified supply chain.

---

## Pipeline Steps (CI stage → `Build and Supply Chain`)

```
Phase 1 output (merged PR) →
  ┌────────────────────────────────────────────────────────────────────────┐
  │  1. Extract Jira ID       From commit message (regex)                 │
  │  2. Docker Build ×3       harnessbank-demo, mcp-financial-data,       │
  │                           mock-openai (parallel)                      │
  │  3. SBOM ×3               SscaOrchestration, CycloneDX/cdxgen         │
  │     SLSA ×3               provenance, keyless attestation             │
  │     Artifact Sign ×3      SscaArtifactSigning, keyless                │
  │                           (all 9 steps in parallel)                   │
  │  4. AIBOM                 SscaAibomOrchestration + AIBOM_Governance   │
  │  5. AI SRE Notification   Webhook to AI SRE (build complete)          │
  └────────────────────────────────────────────────────────────────────────┘
→ Phase 3 input (3 verified artifacts)
```

**Condition:** `branch == defaultBranch` (runs only on merge, not PRs)

---

## Capabilities Demonstrated

### 1. Docker Build — 3 Service Images

The pipeline builds all 3 DemoBank service images in parallel:

| Image | Dockerfile | Purpose |
|-------|-----------|---------|
| `harnessbank-demo` | `Dockerfile` | Main banking app (Flask + SQLite) |
| `mcp-financial-data` | `services/mcp-financial-data/Dockerfile` | AI enrichment MCP service |
| `mock-openai` | `services/mock-openai/Dockerfile` | LLM mock for demo isolation |

### 2. SBOM — Software Bill of Materials

`SscaOrchestration` generates a CycloneDX SBOM for each image using `cdxgen`. Lists every dependency, version, and license. This becomes the inventory for blast radius analysis in Phase 4 (incident response).

**Pipeline step names:** `SBOM_DemoBank`, `SBOM_MCP_Financial_Data`, `SBOM_Mock_OpenAI`

**Sample output:** [`samples/aibom-demobank.json`](../samples/aibom-demobank.json)

### 3. SLSA Attestation — Supply Chain Levels for Software Artifacts

`provenance` step creates SLSA Level 2 attestation with keyless signing. Proves who built the artifact, what inputs were used, and what scans passed. Phase 3 verifies this attestation before deploying.

**Pipeline step names:** `SLSA_DemoBank`, `SLSA_MCP_Financial`, `SLSA_Mock_OpenAI`

**What SLSA L2 proves:**
- **Source:** Which repository and commit produced the artifact
- **Build:** Which pipeline built it, on what infrastructure
- **Integrity:** The artifact was not tampered with after build
- **Scans:** Which security scans passed before signing

**Sample output:** [`samples/slsa-provenance.json`](../samples/slsa-provenance.json)

### 4. Artifact Signing

`SscaArtifactSigning` with keyless signing creates a tamper-evident seal on each artifact. Phase 3 runs `SscaArtifactVerification` to validate the signature before deploying.

**Pipeline step names:** `Artifact_DemoBank`, `Artifact_MCP_Financial`, `Artifact_Mock_OpenAI`

### 5. AIBOM — AI Bill of Materials

`SscaAibomOrchestration` generates an AI-specific BOM for the MCP Financial Data service, identifying:
- AI model references and frameworks
- MCP tools available
- AI endpoint inventory

Enforced by `AIBOM_Governance` policy — the pipeline fails if AIBOM standards aren't met.

### 6. AI SRE Build Notification

Webhook notifies AI SRE that a new build is available, linking the build to the Jira ticket extracted in step 1. AI SRE tracks build → deploy → incident lifecycle.

---

## Phase 3 Verification

Phase 3 (Deploy) verifies everything Phase 2 produced before allowing deployment:

| Phase 2 Creates | Phase 3 Verifies | Plugin |
|-----------------|-------------------|--------|
| SBOM (CycloneDX) | SBOM Enforcement | `SscaEnforcement` |
| SLSA attestation | SLSA Verification | `SlsaVerification` |
| Artifact signature | Artifact Verification | `SscaArtifactVerification` |

All 3 verifications run in parallel. Any failure blocks the deploy.

---

## Talk Track

> "The pipeline doesn't just build — it builds three images in parallel, then runs nine supply chain steps simultaneously: three SBOMs, three SLSA attestations, three artifact signatures. Plus an AIBOM that catalogs the AI components in the MCP service. Every artifact is signed, scanned, and attested — and Phase 3 independently verifies all of it before a single pod deploys."

---

## Detailed Content

For the full supply chain walkthrough, see:
- [act-3-security-scan.md](../phase-1-shift-left/act-3-security-scan.md) — SCS section (SBOM generation, attestation)
- [act-4-deploy-gobernado.md](../phase-3-deploy/act-4-deploy-gobernado.md) — Supply chain verification pre-deploy
