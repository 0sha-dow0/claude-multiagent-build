# multiagent-build

A production-grade multi-agent build harness for [Claude Code](https://code.claude.com).

An `/orchestrate` slash command coordinates four Opus subagents through the `Agent` tool, in strict dependency order, holding a non-negotiable engineering bar until every unit passes:

- **architect** — decomposes the build into an ordered, dependency-aware unit plan with interfaces, invariants, and acceptance criteria. Runs first; writes no code.
- **coder** — implements exactly one planned unit at a time, honoring the architect's contracts exactly.
- **tester** — writes and runs tests for one finished unit against every acceptance criterion, edge case, and adversarial input; returns PASS/FAIL with a reproducing case. Never fixes source.
- **tracker** — prints the unit status table, gates units so coding starts only when prerequisites are done, and verifies deliverables exist on disk.

## Install

```
/plugin marketplace add YOUR_GITHUB_USERNAME/claude-multiagent-build
/plugin install multiagent-build@multiagent-build-marketplace
```

## Use

```
/orchestrate build a rate limiter with a token-bucket algorithm
```

or point it at a spec file:

```
/orchestrate @spec.md
```

## Layout

```
.claude-plugin/marketplace.json          # marketplace manifest
plugins/multiagent-build/
├── .claude-plugin/plugin.json           # plugin manifest
├── agents/                              # architect, coder, tester, tracker
└── commands/orchestrate.md             # the /orchestrate entrypoint
```

## License

MIT
