# ANMA Labs

**AI-Native Modular Architecture** — machine-readable contracts that give AI coding agents your full architecture in ~350 tokens per module.

ANMA replaces the "read the entire codebase" step with structured contracts. Every interface, dependency, and behavioral invariant is declared in plain YAML — validated by a 24-check linter before implementation starts.

### Get Started

```bash
git clone https://github.com/anma-labs/anma-scaffold my-project
cd my-project && pip install pyyaml
claude --permission-mode auto
```

```text
Read CLAUDE.md and CONVENTIONS.yaml. I want to build [your idea].
Design the contracts first, then implement from the contracts.
```

### Demos

| Project | Modules | Features |
|---|---:|---|
| [E-commerce Backend](https://github.com/anma-labs/anma-demo-ecommerce) | 12 | 3 domains, GATEWAY enforcement, event-driven orders |
| [Task Manager](https://github.com/anma-labs/anma-demo-task-manager) | 8 | BUS events, role-based permissions, 97 tests |
| [Finance Tracker](https://github.com/anma-labs/anma-demo-finance-tracker) | 4 | Auto-budget updates, recurring transactions |

### Links

- 📖 [Documentation](https://github.com/anma-labs/anma-scaffold/tree/main/docs)
- 📊 [Benchmarks](https://github.com/anma-labs/anma-scaffold/blob/main/docs/BENCHMARKS.md)
- 📝 [Changelog](https://github.com/anma-labs/anma-scaffold/blob/main/CHANGELOG.md)
- 🪪 Apache 2.0 License
