---
act: 1
phase: shift-left
timing: 4m
steps: 4
---

# Act 1 — Inner Loop: AI Coding Agent

## Setup

- [ ] VS Code + Claude Code extension abierto
- [ ] Harness IDE Extension visible en sidebar
- [ ] Branch `secops/ai-agentic-demo` checked out
- [ ] Harness MCP respondiendo
- [ ] DemoBank corriendo sin chat widget en URL externa
- [ ] Newman generando tráfico (E-W + N-S)
- [ ] Traceable agents conectados
- [ ] PR trigger configurado en pipeline

---

### 1 · Contexto SDLC via Harness MCP (t=0:30)

> Claude Code en VS Code

```
Use the Harness MCP tools to give me context on the DemoBank
service: what's the current deployment status, any open security
findings, and the last pipeline execution result.
```

✓ Deploy status + security findings + último pipeline — sin abrir browser
⚠ MCP no responde → verificar API key, reiniciar extension

---

### 2 · AI Coding Agent construye el feature (t=1:30)

> Mismo Claude Code session

```
Necesito agregar un AI Chat Assistant widget al dashboard de
DemoBank. Revisa la aplicación Flask actual — el dashboard está
en app/templates/dashboard.html, los estilos en
app/static/styles.css, y el JS en app/static/app.js.

Requerimientos:
1. Un botón flotante en la esquina inferior derecha del dashboard
   con icono de chat (puede ser emoji o SVG simple)
2. Al hacer click, abre un panel de chat con:
   - Header con título "AI Banking Assistant" y botón de cerrar
   - Área de mensajes con scroll
   - Input de texto con botón de enviar
3. Los mensajes del usuario aparecen alineados a la derecha (azul)
   y las respuestas del AI a la izquierda (gris)
4. Al enviar un mensaje, hacer POST a /api/ai/chat con
   { "message": "...", "session_id": "web-client" }
   y mostrar el campo "response" de la respuesta JSON
5. Mostrar un mensaje de bienvenida al abrir el chat:
   "Hello! I'm your AI banking assistant.
   Ask me about your accounts, transactions, or exchange rates."
6. El widget debe verse profesional, integrado con el diseño
   existente del dashboard (colores: #1a2332, #3182ce, #63b3ed)
```

✓ 3 files · ~90s · widget funcional con send/receive
⚠ >3min → `git checkout demo/completed -- app/templates/dashboard.html app/static/styles.css app/static/app.js`

---

### 3 · Crear PR (t=3:00)

> Mismo Claude Code session

```
Create a PR for these changes to branch
secops/ai-agentic-demo-main. Title: "feat: add AI banking
assistant chat widget to dashboard". Include a summary of
what was added and how to test it.
```

✓ PR creado · 3 archivos · pipeline auto-trigger
⚠ PR falla → commit manual + trigger pipeline desde Harness UI

---

### 4 · Handoff — [UI] (t=3:30)

→ Señalar Harness IDE Extension sidebar — pipeline corriendo

✓ Pipeline status "Running" visible en IDE
