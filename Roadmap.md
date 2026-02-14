# Roadmap

Tooli is developed in three phases. See [PLAN.md](https://github.com/weisberg/tooli/blob/main/PLAN.md) for full issue details.

## Phase 1: Core Foundation (MVP)

Build a working `Tooli` class with dual-mode output, structured errors, and basic documentation generation.

| # | Issue | Status |
|---|-------|--------|
| 1 | Project scaffolding and dependency setup | Done |
| 2 | Tooli core class — subclass Typer | Done |
| 3 | Output mode detection and `--output` flag | Done |
| 4 | Return value capture and output routing | Done |
| 5 | Output envelope (`ok`/`result`/`meta`) | Done |
| 6 | Global flags (`--quiet`, `--verbose`, `--dry-run`, `--yes`, `--timeout`) | Done |
| 7 | ToolError exception hierarchy | Done |
| 8 | Exit code taxonomy | Done |
| 9 | StdinOr[T] input unification | Done |
| 10 | Schema generation pipeline | Done |
| 11 | `--schema` flag | Done |
| 12 | Command metadata (annotations, examples) | Done |
| 13 | SKILL.md generation | Done |
| 14 | Contract tests and test utilities | Done |
| 15 | Configuration precedence system | Done |

### Phase 1 Gate
- All issues merged
- Contract tests pass (schema, envelope, help snapshots)
- stdin/file parity tests on Linux and macOS
- Cold startup p95 <= 120ms
- Sample multi-command app demonstrates all features

## Phase 2: Agent Differentiation

MCP server, advanced schema features, response control, documentation formats, and transform pipeline.

| # | Issue | Status |
|---|-------|--------|
| 16 | MCP tool definition export | Done |
| 17 | MCP stdio server mode | Done |
| 18 | MCP HTTP server mode | Planned |
| 19 | Response verbosity control (`--response-format`) | Done |
| 20 | Pagination, filtering, and truncation | Planned |
| 21 | `--help-agent` token-optimized help | Done |
| 22 | Behavioral annotations in output/schema | Planned |
| 23 | llms.txt documentation generation | Planned |
| 24 | Unix man page generation | Planned |
| 25 | Transform pipeline (namespace, visibility) | Planned |
| 26 | Null-delimited list processing | Planned |
| 27 | OpenAPI schema export and HTTP serve | Planned |
| 28 | `--idempotency-key` support | Planned |

### Phase 2 Gate
- MCP server passes compliance tests
- Generated docs verified against reference app
- OpenAPI schema validates

## Phase 3: Advanced Features

Enterprise and ecosystem features: providers, versioning, observability, security, authorization.

| # | Issue | Status |
|---|-------|--------|
| 29 | Provider system (local, filesystem) | Planned |
| 30 | Tool versioning | Planned |
| 31 | Dry-run mode framework support | Planned |
| 32 | Agent evaluation harness | Planned |
| 33 | OpenTelemetry observability | Planned |
| 34 | Security policy modes | Planned |
| 35 | Authorization framework | Planned |
| 36 | Cross-platform prompt safety | Planned |
| 37 | Secrets handling (`--secret-file`) | Planned |
| 38 | Telemetry pipeline (opt-in) | Planned |

### Phase 3 Gate
- Security policy tests pass
- Evaluation harness produces accurate reports
- Cross-platform tests on Linux, macOS, Windows
