---
act: 2
phase: shift-left
timing: 4m
steps: 4
---

# Act 2 — Pipeline Validation

## Setup

- [ ] PR #5 creado (resultado del Acto 1)
- [ ] Pipeline ejecutándose o completado (auto-triggered por PR)
- [ ] Harness IDE Extension mostrando la ejecución
- [ ] Claude Code con Harness MCP conectado

---

### 1 · Verificar Pipeline via MCP (t=0:00)

> Claude Code en VS Code

```
Use the Harness MCP tools to check the latest pipeline execution
for AI_SDLC_DemoBank in project CristianRamirez, org sandbox.
Show me: execution status, which stages ran, and how long it took.
```

✓ Build Success · Deploy stages Skipped (es PR, no merge)
⚠ Pipeline aún corriendo → usar prompt de contingencia abajo

---

### 2 · Security Findings (t=1:00)

> Mismo Claude Code session

```
Get the security scan results from the latest execution of pipeline
AI_SDLC_DemoBank. I want to know:
1. How many SAST findings and their severities
2. SCA findings count and severities
3. Secrets detection results
4. Did the Security Remediator agent run?
```

✓ 5 SAST Medium · 12 SCA (5 Critical) · 0 secrets · Remediator Skipped

---

### 3 · Change Advisor Review (t=1:45)

> Mismo Claude Code session

```
Check PR #5 on the ai-agentic-demo repo. Show me the Change
Advisor review comment — I want to see what risk factors it
identified and what its overall risk assessment was.
```

✓ Risk HIGH · 8 factores · PII exposure · BOLA · prompt injection · SSRF
⚠ Change Advisor sin comentario → usar prompt de contingencia abajo

---

### 4 · Governance Policies (t=2:45)

> Mismo Claude Code session

```
What governance policies were evaluated in the latest pipeline
execution? Show me which ones passed and which ones flagged
warnings.
```

✓ 4 OPA policies evaluadas · Block Unprotected AI · No Critical · SLSA · Security Scan

---

## Recovery

**Pipeline aún corriendo:**

```
Show me the execution steps that have completed so far in the
running pipeline AI_SDLC_DemoBank. What's currently in progress?
```

**Change Advisor sin comentario en PR:**

```
Diagnose the latest execution of AI_SDLC_DemoBank — show me
the Change Advisor step logs. What did it find?
```
