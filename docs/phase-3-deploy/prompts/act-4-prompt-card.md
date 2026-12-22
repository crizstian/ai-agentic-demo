---
act: 4
phase: deploy
timing: 5m
steps: 6
---

# Act 4 — Supply Chain & Deploy

## Setup

- [ ] PR #5 con remediaciones y pipeline verde
- [ ] Claude Code con Harness MCP conectado
- [ ] Harness IDE Extension mostrando pipeline status
- [ ] `kubectl` configurado para cluster GKE
- [ ] SSCA policy set configurado en Harness
- [ ] DemoBank URL respondiendo

---

### 1 · Aprobar y mergear PR (t=0:00)

> Claude Code en VS Code

```
Merge PR #5 on the ai-agentic-demo repo. The security
remediations passed validation. Add a merge comment: "Approved:
security findings remediated and re-validated by pipeline."
```

✓ PR mergeado · pipeline auto-trigger en merge path (CI + CD)

---

### 2 · Build + SBOM + SLSA + Artifact Signing (t=0:30)

> Mismo Claude Code session — monitorear CI stage

```
The PR was merged and the pipeline should be running. Use the
Harness MCP tools to monitor the Build and Supply Chain steps
in the CI stage of AI_SDLC_DemoBank.

Show me:
1. Docker image build status for both images
2. SBOM generation status (SscaOrchestration)
3. SLSA provenance generation (provenance step)
4. Artifact signing status (SscaArtifactSigning)
```

✓ 2 images built · 2 SBOMs · 2 SLSA provenance · 2 artifact signatures — todo keyless

---

### 3 · Supply Chain Verification en CD (t=1:30)

> Mismo Claude Code session — CD stage pre-deploy

```
The CI stage completed. Show me the Deploy DemoBank CD stage.
I want to see the Supply Chain verification steps that run
BEFORE the canary deployment:
1. SBOM Enforcement (SscaEnforcement)
2. SLSA Verification (SlsaVerification)
3. Artifact Verification (SscaArtifactVerification)
Are they running in parallel? Did they pass?
```

✓ 3 verificaciones en paralelo · todas passed · procede a canary
⚠ Verification falla → ver Recovery

---

### 4 · OPA Policies (t=2:00)

> Mismo Claude Code session

```
Show me the governance policy evaluations from the current
execution. Also read the policy files in the .harness/policies/
directory — I want to show the audience these are rules as code
in the repo.
```

✓ 4 `.rego` files · block-unprotected-ai · no-critical · slsa-required · security-scan

---

### 5 · Canary Deployment (t=2:30)

> Mismo Claude Code session

```
Show me the Canary Deployment progress. How many canary pods?
What happens after canary? What's the rollback plan?
```

✓ 2 canary pods → canary delete → rolling deploy completo

---

### 6 · Verificar deployment live (t=3:30)

> Mismo Claude Code session

```
Verify the deployment is healthy:
1. Check pods in harnessbank-demo-end2end namespace
2. Confirm the image tag is the sequenceId, not latest
3. Hit http://demobank-e2e.selatam.harness-demo.site/health
4. Check /api/ai/status
```

✓ Pods running · image tag correcto · health OK · AI status active
⚠ Canary falla → ver Recovery

---

## Recovery

**Supply Chain verification falla:**

```
The Supply Chain verification failed in Deploy DemoBank. Which
step failed — SscaEnforcement, SlsaVerification, or
SscaArtifactVerification? What's the specific error?
```

**Canary falla:**

```
The canary deployment failed. Show me the failure reason and
whether the rollback executed.
```
