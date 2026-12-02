### Hey, I'm Sebastian

I'm a systems and platform engineer in Buenos Aires. I build and run the
infrastructure other engineers deploy onto, usually from inside their team,
working with Kubernetes, Terraform, CI/CD, and observability.

Lately I've been building tools for coding agents: integrations for pi,
shared tool definitions for MCP, worktree automation, and benchmarks for
agent memory. I write about that work at [feniix-hq.net](https://feniix-hq.net).

#### Building

- **[BridgeKit](https://github.com/feniix/bridgekit)** [![GitHub stars](https://img.shields.io/github/stars/feniix/bridgekit?style=flat&color=gold)](https://github.com/feniix/bridgekit) - Define tools once with TypeBox schemas and expose them through pi and MCP.
- **[pi-extensions](https://github.com/feniix/pi-extensions)** [![GitHub stars](https://img.shields.io/github/stars/feniix/pi-extensions?style=flat&color=gold)](https://github.com/feniix/pi-extensions) - Extensions, tools, and integrations for the pi coding agent.
- **[worktrees-core](https://github.com/feniix/worktrees-core)** [![GitHub stars](https://img.shields.io/github/stars/feniix/worktrees-core?style=flat&color=gold)](https://github.com/feniix/worktrees-core) - TypeScript primitives for plan-first Git worktree automation.
- **[hindsight-llm-bench](https://github.com/feniix/hindsight-llm-bench)** [![GitHub stars](https://img.shields.io/github/stars/feniix/hindsight-llm-bench?style=flat&color=gold)](https://github.com/feniix/hindsight-llm-bench) - Benchmark LLMs for individual Hindsight memory operations rather than pick one model for everything.
- **[backlog-ranker](https://github.com/Spantree/backlog-ranker)** [![GitHub stars](https://img.shields.io/github/stars/Spantree/backlog-ranker?style=flat&color=gold)](https://github.com/Spantree/backlog-ranker) - Rank a GitHub or Linear backlog against a YAML rubric, with TypeSafe's Jev scoring each issue.
- **[claude-sync](https://github.com/feniix/claude-sync)** [![GitHub stars](https://img.shields.io/github/stars/feniix/claude-sync?style=flat&color=gold)](https://github.com/feniix/claude-sync) - Sync Claude Code sessions and prompt history between machines over SSH and rsync, rewriting absolute paths so `claude --resume` works.
- **[asdf-sops](https://github.com/feniix/asdf-sops)** [![GitHub stars](https://img.shields.io/github/stars/feniix/asdf-sops?style=flat&color=gold)](https://github.com/feniix/asdf-sops) - Install and manage SOPS versions with asdf.
- **[asdf-helmfile](https://github.com/feniix/asdf-helmfile)** [![GitHub stars](https://img.shields.io/github/stars/feniix/asdf-helmfile?style=flat&color=gold)](https://github.com/feniix/asdf-helmfile) - Install and manage Helmfile versions with asdf.

#### Contributing to

Recent and past upstream contributions:

- **[Hindsight](https://github.com/vectorize-io/hindsight)** [![GitHub stars](https://img.shields.io/github/stars/vectorize-io/hindsight?style=flat&color=gold)](https://github.com/vectorize-io/hindsight) - Output-language fixes for retain and reflect, and JSON parsing fixes for LLM responses wrapped in Markdown fences.
- **[mcporter](https://github.com/openclaw/mcporter)** [![GitHub stars](https://img.shields.io/github/stars/openclaw/mcporter?style=flat&color=gold)](https://github.com/openclaw/mcporter) - Headless OAuth support and cross-process token refresh locking to prevent concurrent callers from redeeming the same rotating refresh token.
- **[OpenClaw](https://github.com/openclaw/openclaw)** [![GitHub stars](https://img.shields.io/github/stars/openclaw/openclaw?style=flat&color=gold)](https://github.com/openclaw/openclaw) - Compaction completion notices and a public configuration-schema export for external tools.
- **[Prometheus Operator](https://github.com/prometheus-operator/prometheus-operator)** [![GitHub stars](https://img.shields.io/github/stars/prometheus-operator/prometheus-operator?style=flat&color=gold)](https://github.com/prometheus-operator/prometheus-operator) - Config-reloader liveness and readiness probes exposed through Jsonnet configuration.
- **[bsmtap](https://github.com/Spantree/bsmtap)** [![GitHub stars](https://img.shields.io/github/stars/Spantree/bsmtap?style=flat&color=gold)](https://github.com/Spantree/bsmtap) - Missing macOS BSM token parsers to prevent discarded audit records, including code-signing identity parsing.
- **[Puppet](https://github.com/puppetlabs/puppet)** [![GitHub stars](https://img.shields.io/github/stars/puppetlabs/puppet?style=flat&color=gold)](https://github.com/puppetlabs/puppet) - Bundler handling of pessimistic version constraints in `PUPPET_VERSION`.

#### Latest articles

<!-- articles:start -->
- [Moving Claude Code Sessions Between a Mac and a Linux Box](https://feniix-hq.net/blog/claude-sync/)
- [Fix the Query Before the Reranker](https://feniix-hq.net/blog/fix-the-query-before-the-reranker/)
- [Going Back to Hindsight&apos;s Default Reranker](https://feniix-hq.net/blog/back-to-the-default-reranker/)
<!-- articles:end -->

All articles: [feniix-hq.net/blog](https://feniix-hq.net/blog/) ·
[RSS](https://feniix-hq.net/rss.xml)

#### Interactive demos

- **[Reranker](https://feniix-hq.net/demos/reranker/)** - Trim a recall query and change the reranker's candidate cap to see which memories make the cut.
- **[Next token](https://feniix-hq.net/demos/next-token/)** - One prompt through a language model, layer by layer.
- **[Hindsight Memory Lab](https://feniix-hq.net/demos/hindsight-lab/)** - Retain, recall, and reflect against a live memory graph.
- **[Weighted decisions](https://feniix-hq.net/demos/weighted-decisions/)** - Change the weights in a decision matrix and see how the preferred option shifts.

#### Elsewhere

[LinkedIn](https://www.linkedin.com/in/feniix) ·
[Bluesky](https://bsky.app/profile/feniix47.bsky.social) ·
[X](https://x.com/feniix47)
