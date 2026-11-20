# CLAUDE.md

O'Reilly live training course — **Context Engineering Hands-On** — teaching developers how to design, manage, and optimize the context that flows into LLMs and agentic systems. The repo holds a slide deck and hands-on Python demos across 5 sessions. Every demo runs with `uv run <script>.py` (uv inline metadata) and an `ANTHROPIC_API_KEY` env var (see `.env.example`).

## Course resources

| Resource | Location |
|----------|----------|
| GitHub repo | https://github.com/EnkrateiaLucca/context-engineering-hands-on |
| Excalidraw whiteboard (live session drawings) | https://app.excalidraw.com/s/4D8OQc5LBGo/2I6kG5FnAPv |
| Course landing page | [`index.html`](index.html) |
| Slide deck (remark.js) + PDF export | [`presentation-slides/context-engineering-hands-on.html`](presentation-slides/context-engineering-hands-on.html), [`.pdf`](presentation-slides/context-engineering-hands-on.pdf) |
| Tools cheatsheet (Session 5) | [`assets/context-engineering-tools-cheatsheet.html`](assets/context-engineering-tools-cheatsheet.html), [`.pdf`](assets/context-engineering-tools-cheatsheet.pdf) |
| Planning note (Obsidian) | `~/lucas-notes/Project - Course Context Engineering.md` |

### Key reading referenced in the course

- Anthropic — [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Anthropic — [Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp)
- Drew Breunig — [How contexts fail](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html) / [How to fix your context](https://www.dbreunig.com/2025/06/26/how-to-fix-your-context.html)
- LangChain — [How agents can use filesystems for context engineering](https://blog.langchain.com/how-agents-can-use-filesystems-for-context-engineering/)
- Chroma — [Context rot](https://research.trychroma.com/context-rot)

## Structure

```
index.html                 # Course landing page
Makefile                   # uv venv + Jupyter kernel setup (make all / make add <pkg>)
requirements/              # requirements.in -> requirements.txt (uv pip compile)
.env.example               # ANTHROPIC_API_KEY template
presentation-slides/       # Slide deck (.html — remark.js) + PDF export
assets/                    # Attention paper PDF, tools cheatsheet (html + pdf)
demos/
  live-ctx-intro-demo/                     # Session 1 — intro primer slides + 4 scripts (run from code/)
  live-demo-chat-agent-ctx-eng-overview/   # From-scratch tool-use agent loop, quiz app, structured-output primer
  live_simple_agent.py                     # Session 2 — simplest agent loop, one calculator tool
  agentic-retrieval/                       # Session 2 — hand-rolled agent loop with TF-IDF retrieval over knowledge_base/
  live-agent-retrieval/                    # Session 2 — live-coded shell-tool retrieval agent (find/sed/grep)
  live-agent-retrieval-plus-write-select-compress-isolate/  # Same agent + write_file tool (implements write only)
  chat-with-artifacts/                     # Session 2/4 — FastAPI app with structured outputs + artifact registry
  agents-with-skills/                      # Session 4 — pptx from data via the Agent Skills pptx skill (prepared)
  live-agents-with-skills/                 # Session 4 — same pptx-from-data agent, live-coded
  ctx-engineering-tools-claude-code/       # Session 5 — scheduled agents: Claude Code on a cron (README only)
  full_agent_app.py                        # Bonus — agentic RAG via claude-agent-sdk custom MCP tools
  classes_in_python.py                     # Python classes refresher used live
```

`live-*` folders hold code written during live sessions; the non-`live` siblings are the prepared reference versions.
