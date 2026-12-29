## Build AI systems, not AI sessions.

Open-source tools for Claude Code - from self-improving memory to autonomous research loops. Each layer works independently. No hard dependencies. No lock-in. All MIT licensed.

### The Ecosystem

| Layer | Tool | What It Does | Install |
|-------|------|-------------|---------|
| **Foundation** | [**Evolving Lite**](https://github.com/primeline-ai/evolving-lite) | Self-improving Claude Code plugin - 4 feedback loops, 23 hook registrations, progressive activation. Stores your corrections and can bring them back before a later tool call. | `git clone` + `setup.sh` |
| **Memory** | [**Kairn**](https://github.com/primeline-ai/kairn) | Persistent knowledge graph - full-text search across sessions and projects, semantic recall is opt-in. Context routing with progressive disclosure. | `pip install kairn-ai` |
| **Orchestration** | [**tmux Orchestration**](https://github.com/primeline-ai/claude-tmux-orchestration) | Full Claude Code sessions as parallel workers that you can attach to and take over. Bash heartbeat + file-based coordination. Claude Code's own subagents now cover most of this, so try those first. | `git clone` + copy |
| **Planning** | [**UPF**](https://github.com/primeline-ai/universal-planning-framework) | 3-stage planning with adversarial hardening - 21 anti-patterns, kill criteria, 6 adversarial perspectives. | `git clone` |
| **Analysis** | [**Quantum Lens**](https://github.com/primeline-ai/quantum-lens) | 7 cognitive lenses with anti-convergence - analysis built to push against early agreement. | `git clone` |
| **Research** | [**Adaptive Research**](https://github.com/primeline-ai/claude-adaptive-research) | Autonomous personalized research loops - set a topic, get a quality-gated report adapted to your projects. | `git clone` into `~/.claude/skills/` |
| **Skills** | [**PrimeLine Skills**](https://github.com/primeline-ai/primeline-skills) | 5 workflow skills: debugging (ACH method), delegation scoring, TDD, code review, config architecture. | `git clone` |
| **Starter** | [**Starter System**](https://github.com/primeline-ai/claude-code-starter-system) | Lightweight session memory and handoffs. Start here if Evolving Lite feels like too much. | `git clone` into `~/.claude/skills/` |

Start with **Evolving Lite**. Add layers when you need them.

### Learn More

- **Blog:** Deep dives into every pattern - [primeline.cc/blog](https://primeline.cc/blog)
- **Free Guide:** Memory, delegation, knowledge graphs - [primeline.cc/guide](https://primeline.cc/guide)

---

[primeline.cc](https://primeline.cc) · [@PrimeLineAI](https://x.com/PrimeLineAI) · [LinkedIn](https://www.linkedin.com/in/robinlorenz-ai/)
