---
act: 6
phase: shield-right
timing: 3m
steps: 4
---

# Act 6 — AI SRE Incident Response

## Setup

- [ ] Harness Platform accesible con AI SRE habilitado
- [ ] Alert rule activa para "Traceable Security Alerts"
- [ ] Runbook "Security Incident Response" configurado (Slack 3 actions + Jira 1 action)
- [ ] Jira connector en Project Settings → Third-Party Integrations (AI SRE)
- [ ] `scripts/traceable-to-aisre.sh` probado (HTTP 200/201)
- [ ] SBOM del Acto 3 disponible en pipeline results
- [ ] Claude Code + Harness MCP respondiendo
- [ ] Harness IDE Extension visible en VS Code
- [ ] Split screen: browser izquierda (Harness) + VS Code derecha

---

### 1 · Trigger incidente + AI SRE response (t=0:00)

> Terminal — ejecutar script de simulación Traceable → AI SRE

```bash
./scripts/traceable-to-aisre.sh
```

> [UI] Mostrar en Harness AI SRE:
> - **Alerts** → nueva alerta P1 "Traceable Security Alerts"
> - **Incidents** → incidente auto-creado SEV1
> - **Runbook timeline** → 4 acciones: Slack notify + canal creado + contexto + Jira ticket
> - **Slack** → notificación en `#security-incidents` + canal dedicado
> - **Jira** → ticket `[SEV1] Security: Attack Chain Detected...`

```
Use Harness MCP to check the current incident status for the
DemoBank service. What incidents are open? What was the
last runbook execution?

Also check: what security findings exist for the DemoBank
pipeline? I want to correlate the runtime attack we just
demonstrated with the SAST findings from Act 3.
```

✓ Incidente open · runbook 4 acciones ejecutadas · correlación Act 5 → Act 3
⚠ Webhook no responde → `bash -x ./scripts/traceable-to-aisre.sh` para debug
⚠ Jira no crea ticket → verificar connector en Project Settings → continuar Slack-only

---

### 2 · SCS Blast Radius (t=0:45)

> Claude Code + Harness MCP

```
Use Harness MCP to assess the blast radius for the DemoBank
security incident:

1. Get the project-level OSS risk summary — how many artifacts
   have risks? How many EOL, unmaintained, or outdated components?
2. Check the artifact security posture for the harnessbank-demo
   container image — what vulnerabilities exist?
3. List the SBOM components for the latest harnessbank-demo
   artifact — show me direct dependencies and any with known
   vulnerabilities

I need to understand: how deep is the risk? Are there
components that need immediate remediation?
```

✓ 36 artifacts · 270 EOL · harnessbank-demo: 3 EOL + 5 outdated · SBOM dependencies

---

### 3 · Componente vulnerable: buscar + remediar (t=1:30)

> Mismo Claude Code session

```
Use Harness MCP to find and remediate a vulnerable component
in the DemoBank artifact:

1. Search across all artifacts: does "requests" appear in any
   SBOM? (use cross-artifact component search)
2. For any match, check the OSS risk enrichment — is it
   outdated? end-of-life? What's the latest safe version?
3. Get the remediation suggestion — what version should we
   upgrade to? What dependencies change?

If a safe upgrade exists, show me the recommended version
and what would change.
```

✓ Componente encontrado · OSS risk · versión segura + dependency changes

---

### 4 · OPA Policy post-incidente (t=2:15)

> Mismo Claude Code session

```
I need to create an OPA policy for our Harness pipelines
that prevents AI endpoints without authentication from
reaching production.

The policy should:
1. Check security scan results in the pipeline
2. Block if prompt injection vulnerability is detected
3. Block if any /api/ai/* endpoint lacks authentication
4. Apply org-wide to all pipelines

Write the Rego policy and explain how it integrates with
Harness pipeline governance.
```

✓ `.rego` policy generada · bloquea prompt injection + AI endpoints sin auth

---

## Recovery

**AI SRE no configurado — flujo narrativo completo:**

```
Based on the attack chain we just executed in Act 5,
walk me through what an ideal incident response would
look like using Harness AI SRE, Remediation Tracker,
SBOM analysis, and OPA policies.

Format each step as:
- What triggers it
- What it does automatically
- What the human reviews
- Time saved vs manual process
```

**Remediation Tracker no disponible via MCP:**
Mostrar SBOM del pipeline (Acto 3) + policy `.rego` como evidencia.
