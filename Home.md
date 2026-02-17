# Tooli Wiki

**The agent-native CLI framework for Python.**

Write one function, get a CLI, an MCP tool, and a self-documenting schema.

---

## Quick Links

- [Architecture](Architecture) — Three-layer design, dual pipeline, output system
- [Roadmap](Roadmap) — Phase 1/2/3 implementation plan and progress
- [Error Handling](Error-Handling) — ToolError hierarchy, exit codes, structured errors
- [Output System](Output-System) — Modes, envelope format, global flags
- [MCP Integration](MCP-Integration) — Serving Tooli apps as MCP tool servers
- [Contributing](Contributing) — Development setup, testing, style guide

---

## Project Status

**Current version: 5.0.0** — The Universal Agent Tool Interface

| Phase | Description | Status |
|-------|-------------|--------|
| Phase 1 | Core Foundation (MVP) | Complete |
| Phase 2 | Agent Differentiation | Complete |
| Phase 3 | Advanced Features | Complete |
| v4.0 | Agent Skill Platform | Complete |
| v4.1 | Caller-Aware Agent Runtime | Complete |
| v5.0 | Universal Agent Tool Interface | Complete |

See the [Roadmap](Roadmap) for detailed progress.

---

## Key Concepts

**Tooli** extends [Typer](https://typer.tiangolo.com/) to produce CLI tools that are simultaneously human-friendly and machine-consumable by AI agents. The core insight: no existing project auto-generates AI tool schemas from typed CLI command definitions.

### Single Definition, Multiple Interfaces

One decorated Python function produces:
- A **Unix CLI command** for humans and scripts
- A **JSON Schema** for agent discoverability
- An **MCP tool definition** for protocol-level integration
- **SKILL.md documentation** always in sync with code
- An optional **HTTP API** with OpenAPI spec

### Library-First Design

Tooli is a library, not a framework. Typer is an implementation detail — the public API is `Tooli`-native. Users import `Tooli`, `Argument`, `Option`, and `Annotated` from the `tooli` package.

```python
from tooli import Tooli, Annotated, Option, Argument

app = Tooli(name="my-tool", version="1.0.0")

@app.command()
def greet(name: Annotated[str, Argument(help="Who to greet")]) -> dict:
    return {"message": f"Hello {name}"}
```
