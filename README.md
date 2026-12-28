# ChuringaMemory

*The art of continuity.*

[Русская версия](README.ru.md)

AI has changed the pace of our work. We can tackle complex tasks, pursue several projects at once, and work with different agents.

But the longer and more complex a project becomes, the harder it is to hold it together. Chats end. Context windows fill up. Decisions are forgotten. The threads of our work intertwine, break, and get lost. And increasingly, it is up to us to piece together what has already been done.

**ChuringaMemory brings those threads back.**

It is a local, long-term memory system for AI agents, designed to preserve a project's history, decisions, relationships, accumulated experience, and unfinished work.

Agents may change. Models may change. Conversations may end.

**The work continues.**

## How it works

Imagine spending several months working with AI on a book, a piece of software, or a research project. Along the way, you have made hundreds of decisions, set some ideas aside, and developed others. Some tasks are complete; others remain open.

You close one chat and start another. Perhaps with a different model.

Instead of recounting the entire history of the project, you connect ChuringaMemory. The agent retrieves the context it needs to continue: current decisions, constraints, sources, and unresolved tasks. When necessary, it can read the original records in greater detail.

You do not need to carry the entire conversation forward. You need to preserve what makes it possible to continue the work.

**A new conversation. The same project.**

## Quick Start

Chats end; projects continue. ChuringaMemory keeps accepted decisions, sources, and open work in local project memory, so a compatible agent can pick up the thread in a fresh session.

[Download Early Access 0.1.1 for Windows x64](https://github.com/sergey-churinga/ChuringaMemory/releases/tag/v0.1.1-early-access) · [Try the Northstar handoff](docs/TRY_CHURINGAMEMORY.md)

## Memory you can manage

ChuringaMemory has three core components:

- **Engine** stores project knowledge, retrieves relevant records, and assembles context for the task at hand.
- **MCP** connects memory to compatible AI agents, regardless of the model they use. Integration has been tested with Codex and DeepSeek Harness.
- **Workspace** gives you a clear view of your memory, its connections and sources, and the changes proposed by your agents. You decide what becomes part of the accepted memory.

Memory should be transparent. An agent can propose a change, but it does not become part of the accepted memory without explicit approval through the review process.

**The agent works. The human sets the direction.**

## Your memory belongs to you

ChuringaMemory stores project memory locally. It exists independently of any particular chat, model, or AI provider.

You can explore your records, export your data, create encrypted backups, and recover your project on another computer. When you connect an external AI model, the relevant context is shared according to your integration settings.

We are not trying to make agents remember everything. We want to preserve what matters and make it available when it matters. This lays the foundation for more efficient, continuous work and makes it possible to trace decisions back to their sources.

## A free foundation

The base edition of ChuringaMemory is free for personal and internal commercial use. Local memory, context management, agent integration, data export, basic backup, and recovery are available without a subscription.

In the future, ChuringaMemory Plus will offer advanced agent coordination and resource optimization. The free edition will remain a fully usable product in its own right.

## Try ChuringaMemory

Our first Early Access release is designed for Windows x64. We invite anyone working on long-term projects with AI to try it in their everyday work and share their experience.

- [License terms](TERMS.en.md) · [Русская версия условий](TERMS.ru.md). Please read the terms before downloading.
- [Download ChuringaMemory](https://github.com/sergey-churinga/ChuringaMemory/releases).
- Quick Start guides in English and Russian are included.

Early Access is a starting point, not the finished product. As we continue developing ChuringaMemory, we are especially interested in how easily real users can get started, pick up where they left off, and keep their work moving forward.

## Documentation and licensing

- [Technical specifications](specifications/)
- [Examples](examples/)
- [Roadmap](ROADMAP.md)
- [Security](SECURITY.md)
- [License policy](LICENSE) · [Copyright](COPYRIGHT.md) · [Brand policy](TRADEMARKS.md)

The core software is proprietary. Designated public technical materials, user documentation, and synthetic datasets have separate open licenses as specified in the license policy. Third-party components retain their applicable licenses.

## Founder & Developer

**Siarhei Rybkin**

Copyright © 2026 Siarhei Rybkin.

*ChuringaMemory. The art of continuity.*
