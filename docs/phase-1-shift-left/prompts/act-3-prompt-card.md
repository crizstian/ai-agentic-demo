---
act: 3
phase: shift-left
timing: 4m
steps: 5
---

# Act 3 — Security Remediation

## Setup

- [ ] Acto 2 completado — findings visibles
- [ ] Claude Code con Harness MCP conectado
- [ ] Branch `secops/ai-agentic-demo` checked out
- [ ] PR #5 abierto

---

### 1 · Findings detallados + plan de remediación (t=0:00)

> Claude Code en VS Code

```
Use the Harness MCP tools to get the detailed security findings
from the latest execution of AI_SDLC_DemoBank. Cross-reference
the SAST findings with the Change Advisor review on PR #5.

Give me a prioritized remediation plan: which vulnerabilities are
the most critical, what files are affected, and what the fix
should be.
```

✓ SAST + Change Advisor consolidados · prioriza VULN-009, 010, 008 · identifica archivos

---

### 2 · Remediar vulnerabilidades (t=1:00)

> Mismo Claude Code session

```
Based on the security findings from the pipeline, remediate the
following vulnerabilities in the codebase:

1. VULN-008 (Prompt Injection) in app/routes/ai_assistant.py:
   The user input is concatenated directly into the system prompt.
   Fix: sanitize input (strip control chars, limit to 500 chars),
   and separate user input from system prompt with clear delimiters.

2. VULN-009 (PII Exposure) in app/routes/ai_assistant.py:
   The _query_financial_context() function returns ALL account
   records including owner names and balances. The response
   includes financial_context and system_prompt_used fields.
   Fix: remove financial_context and system_prompt_used from the
   client response JSON. Only return response and session_id.

3. VULN-010 (BOLA/IDOR) in app/routes/accounts.py:
   The /<id>/details endpoint returns sensitive account data
   without any authorization check.
   Fix: add an X-Account-Owner header check — if the header
   doesn't match the account owner, return 403 Forbidden.

Update the DEMO VULNERABILITY comments to say "[REMEDIATED]" so
it's clear these were intentional vulnerabilities that were fixed.
Keep the code functional — the chat widget must still work.
```

✓ ~60s · 2 files modificados · `ai_assistant.py` + `accounts.py`
⚠ Fix incorrecto → ver Recovery

---

### 3 · Verificar correcciones (t=2:00)

> Mismo Claude Code session

```
Review the changes you just made against the original security
findings. For each vulnerability (VULN-008, VULN-009, VULN-010),
confirm:
1. Is the vulnerability actually fixed?
2. Does the fix break any existing functionality?
3. Are there any edge cases the fix doesn't cover?
```

✓ 3/3 fixed · funcionalidad intacta · chat widget sigue funcionando

---

### 4 · Commit + push (t=2:30)

> Mismo Claude Code session

```
Commit these security fixes and push to the PR branch. Use the
message: "fix(security): remediate VULN-008, VULN-009, VULN-010
— prompt injection, PII exposure, BOLA from pipeline security
findings"
```

✓ Commit pushed · pipeline re-triggered · IDE Extension muestra nueva ejecución
⚠ Pipeline no se re-triggerea → ver Recovery

---

### 5 · Verificar re-validación (t=3:30)

> Cuando el pipeline termine

```
Check the latest pipeline execution for AI_SDLC_DemoBank.
Compare the security findings with the previous execution —
were the vulnerabilities we fixed resolved? Did any new issues
appear?
```

✓ Findings reducidos vs ejecución anterior · Change Advisor risk reduced

---

## Recovery

**Fix incorrecto:**

```
The fixes don't look right. Let me show you the exact code in
app/routes/ai_assistant.py lines 47-87. Re-read the file and
fix only the specific vulnerabilities without changing the
overall structure.
```

**Pipeline no se re-triggerea:**

```
The pipeline didn't trigger automatically. Use the Harness MCP
tools to manually trigger AI_SDLC_DemoBank with the current
PR branch.
```
