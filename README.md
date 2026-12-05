### Sarosh Hussain

Fractional CTO & AI Architect · CTO & Partner, [Pendoah](https://pendoah.ai) · Former CIO, Perry Homes · Ex-PwC Director of Enterprise Architecture

I build and operate AI agents and enterprise platforms. Here I share code and tests for the failures that show up in production, including ambiguous writes and overlapping runs. Anthropic [Claude Certified Architect - Foundations](https://www.credly.com/badges/feebd26f-810a-4d05-bd4c-7db753a8bf50/public_url) (November 2026).

[saroshhussain.com](https://saroshhussain.com) · [LinkedIn](https://www.linkedin.com/in/saroshhussain) · [Hugging Face](https://huggingface.co/shmindmaster) · [npm](https://www.npmjs.com/~shmindmaster) · [Medium](https://medium.com/@sarosh.hussain) · [DEV](https://dev.to/shmindmaster)

---

#### Open-source tools for shipping AI agents safely

| Repo | What it does | Try it |
| --- | --- | --- |
| [agenthub](https://github.com/shmindmaster/agenthub) | See every MCP server, skill and instruction file your coding agents actually load, and what's broken. Read-only, no account. Plus a sync control plane with drift detection. | `npx @shmindmaster/agenthub doctor` |
| [fakeplane](https://github.com/shmindmaster/fakeplane) | Stateful fake Zendesk, Slack, Linear and HTTP backends for agent evals that block bad releases. | `npx fakeplane demo` |
| [replyonce](https://github.com/shmindmaster/fakeplane/tree/main/packages/replyonce) | Stop your agent replying, refunding or ticketing twice. Fencing tokens and an effect ledger. Node and Python, zero runtime dependencies. | `npx replyonce demo` |
| [subtext-scan](https://github.com/shmindmaster/fakeplane/tree/main/packages/subtext-scan) | Find hidden prompt-injection text in PDF, DOCX and HTML before your agent follows it. | `npx subtext-scan scan file.pdf` |
| [agent-eval-playbook](https://github.com/shmindmaster/fakeplane/tree/main/packages/agent-eval-playbook) | How production agents get judged: an eval playbook plus a runnable, zero-dependency golden-set harness (completion vs success, release gates). | `python harness/run_evals.py examples/` |
| [heatlot](https://github.com/shmindmaster/heatlot) | Worked example: AI reads supplier certificates, deterministic rules decide, every field cited. | `npx heatlot demo` |

[Watch the Fakeplane demo](https://www.youtube.com/watch?v=-hzok6oQ2zE): synthetic support scenarios exercise duplicate webhooks, a committed timeout, and an over-limit refund. [Source and scenarios](https://github.com/shmindmaster/fakeplane).

[Customer service automation: reliable AI agent workflows](https://saroshhussain.com/projects/support-ai-rebuild/): two narrated, captioned reconstructions using a fictional support ticket show receipt checks, outbox recovery, operator-reviewed replay, and a human handoff blocking a stale worker.

Together they form an agent-reliability stack. Screen untrusted documents (subtext-scan), make side effects happen at most once (replyonce), test against stateful fakes before release (fakeplane), judge releases on measured gates (agent-eval-playbook), and keep every coding agent's configuration in sync (agenthub).

#### Research

[Agent Prompt Safeguards 2026](https://huggingface.co/datasets/shmindmaster/agent-prompt-safeguards-2026): 356 publicly collected AI system prompts scored against 23 written safeguards. In this dataset, no prompt explicitly states 12 or more. The audit measures written coverage. Data CC BY 4.0, reproducible from pinned sources. [Write-up](https://saroshhussain.com/blog/what-356-ai-system-prompts-write-down) · [code](https://github.com/shmindmaster/fakeplane/tree/main/packages/safeguards)
