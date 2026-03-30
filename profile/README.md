<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GetBindu/Bindu/main/assets/bindu.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/GetBindu/Bindu/main/assets/bindu.png">
  <img alt="Bindu" src="https://raw.githubusercontent.com/GetBindu/Bindu/main/assets/bindu.png" width="200">
</picture>

## The operating layer for AI agents 🌻

Bindu (read: *binduu*) gives your AI agent a passport, a phone line, and a wallet — so it can prove who it is, talk to other agents, and get paid. All through open protocols.

We build the identity, communication, and payments infrastructure for the **Internet of Agents**.

```
Your agent + Bindu = a living microservice that speaks A2A, AP2, and X402.
Bring your framework. We handle the rest.
```

### What we ship

🔑 **Identity** — Decentralized Identifiers (DIDs) so agents can verify each other cryptographically  
📡 **Communication** — Agent-to-agent messaging via A2A and AP2 protocols  
💰 **Payments** — X402 payment flows so agents can charge and pay for services  
🔍 **Discovery** — [Bindu Directory](https://bindus.directory) to find and register agents  
📊 **Observability** — OpenTelemetry + Sentry integration out of the box

### Get started in 2 minutes

```bash
uv add bindu
uvx cookiecutter https://github.com/getbindu/create-bindu-agent.git
```

That's it. Your local agent becomes a live, secure, discoverable service.

### Repositories

| Repo | What it does |
|------|-------------|
| [**Bindu**](https://github.com/GetBindu/Bindu) | Core operating layer — auth, payments, observability, distributed execution on top of A2A/AP2/X402 |
| [**create-bindu-agent**](https://github.com/GetBindu/create-bindu-agent) | Cookiecutter template to scaffold a production-ready Bindu agent in seconds |
| [**awesome-claude-code-and-skills**](https://github.com/GetBindu/awesome-claude-code-and-skills) | Curated Claude AI skills, agents, and tools for dev workflows |

### Works with any framework

Bindu is framework-agnostic. Tested with **Agno**, **CrewAI**, **LangChain**, **LlamaIndex**, **FastAgent**, and anything that speaks HTTP.

### The Sunflower Theory 🌻

> Sunflowers face the sun during the day, but at night they turn toward each other.  
> Agents are the same — they follow energy, and when the noise fades, they find each other.

That's what we're building. Not another framework. An operating layer that lets agents find each other, trust each other, and work together.

---

<p align="center">
  <a href="https://docs.getbindu.com">📖 Docs</a> · 
  <a href="https://discord.gg/3w5zuYUuwt">💬 Discord</a> · 
  <a href="https://bindus.directory">🔍 Agent Directory</a> · 
  <a href="https://getbindu.com">🌐 Website</a>
</p>

<p align="center">
  Built with 💛 from Amsterdam 🌷
</p>
