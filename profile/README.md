<!--
  Organisation profile README (github.com/fadenstack/.github, profile/README.md).
  Add the live demo link once it exists. Banners: fadenstack-dev repository, design/banners/banner.html
  (`node brand/render.mjs --copy`).
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./banner-light.png">
    <img src="./banner-dark.png" width="100%" alt="fadenstack: Your AI. Your rules. Local and private AI for home and work. Three stacked layers: chat, agents and apps on top, Fadenstack in the middle, your GPU machines below, with one thread running through them.">
  </picture>
</p>

<h3 align="center">One AI system for your whole organization.</h3>

<p align="center">
  Chat for everyone, agents in the tools your people already use, an SDK for your developers,<br>
  and the models on your own GPUs. Your IT department runs it all as one system.
</p>

<p align="center">
  <a href="#quick-start"><b>Quick start</b></a> ·
  <a href="https://fadenstack.com">Website</a> ·
  <a href="https://help.fadenstack.com">Help</a> ·
  <a href="https://developers.fadenstack.com">Developers</a> ·
  <a href="https://github.com/fadenstack/fadenstack">Core repo</a> ·
  <a href="https://emagin8.de/contact?subject=Fadenstack">Contact</a>
  <!-- Once live: · <a href="https://demo.fadenstack.com">Live demo</a> -->
</p>

<p align="center">
  <a href="https://github.com/fadenstack/fadenstack/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/fadenstack/fadenstack?label=release&style=flat-square&color=486A91&labelColor=0A0E1A"></a>
  <a href="https://pypi.org/project/fadenstack/"><img alt="fadenstack on PyPI" src="https://img.shields.io/pypi/v/fadenstack?label=pypi&style=flat-square&color=486A91&labelColor=0A0E1A"></a>
  <a href="https://github.com/fadenstack/fadenstack/blob/main/LICENSE"><img alt="Licence" src="https://img.shields.io/github/license/fadenstack/fadenstack?label=licence&style=flat-square&color=486A91&labelColor=0A0E1A"></a>
  <img alt="Self-hosted" src="https://img.shields.io/badge/runs%20on-your%20hardware-486A91?style=flat-square&labelColor=0A0E1A">
  <img alt="API: OpenAI-compatible" src="https://img.shields.io/badge/API-OpenAI--compatible-486A91?style=flat-square&labelColor=0A0E1A">
  <img alt="Console in English, German, Français, Spanish and Chinese" src="https://img.shields.io/badge/console-EN%20%C2%B7%20DE%20%C2%B7%20FR%20%C2%B7%20ES%20%C2%B7%20%E4%B8%AD%E6%96%87-486A91?style=flat-square&labelColor=0A0E1A">
</p>

---

Large companies have whole departments building their AI platform. One team runs the GPUs, another the gateway, another the chat, and yet another decides which data may go where. Most organizations don't have those departments.

**Fadenstack gives your IT team all of it as one system,** installed on your own servers and run from one console.

**Fadenstack** was called [LLM.Port](https://llm-port.github.io/) until release 0.3. The llm-port organization stays as the archive of that line.

## What each part of your organization gets

**Everyone: a chat assistant on your own models.**
It works like ChatGPT, with your documents, your team's shared skills and the tools IT has connected. It speaks English, Deutsch, Français, Español and 中文.

**Developers: one endpoint and an SDK for agents.**
An OpenAI-compatible `/v1`, plus open-source SDKs for .NET and TypeScript that build agents into other software: tools that act on the open document or page, approvals, sessions kept on the device, and a ready chat panel. Through that one endpoint, every agent gets the organization's skills, knowledge and tools, and it can bring tools of its own that run on the user's machine. It follows the same rules as the chat.

**IT: one console for all of it.**
Users and roles, models and GPU machines, skills, MCP servers, PII rules, usage per team, traces and the audit log.

**Data protection: rules that hold everywhere.**
Personal data is redacted by your policy before a model sees it, and every answer records where it was computed.

## One system instead of many

|  | What organizations usually end up with | With Fadenstack |
|---|---|---|
| **Chat** | Chatbot accounts, bought team by team | One chat for everyone, on models you choose |
| **Apps and agents** | Every project wires up its own API keys | One endpoint and one SDK, with the same rules for all |
| **Know-how** | Prompts copied between documents and chats | Shared, versioned skills, with a record of which one was used |
| **Agent tools** | Every agent wired to every system on its own | MCP servers registered once, used by every agent that's allowed to |
| **Personal data** | A policy document, and hope | Redacted by your policy before a model sees it |
| **Models and GPUs** | A GPU server someone set up once | Machines, clusters and models, run from the console |
| **Oversight** | Separate bills and no audit trail | Usage, cost and audit per request, in one place |

## Skills, knowledge and tools, managed once

Every chat and every agent draws on the same three things, and IT manages each of them in one place.

- **Skills: how to work.** Your team's checklists, formats and procedures, kept as versioned instructions. Share a skill with people, groups or the whole organization. Publish a new version and every chat and agent gets it. The audit log records which version each answer used.
- **Knowledge: what it knows.** Your documents, searched by the model itself, with the source named.
- **Tools: what it can do.** MCP servers are registered once on the server: hosted ones such as GitHub's, or your own in containers. Every agent that is allowed can call them. Agents can also bring local tools, like the open Word document or files on the user's machine, which run on the user's side. Each session's policy decides where tools run: on the server, locally, or both.

## Agents in Chrome and Office

Assistants for Chrome, Word, Excel, PowerPoint and Outlook, built on the Fadenstack SDKs and free to use. They get the organization's skills, knowledge and MCP tools, add local tools for the page or document you have open, ask before they change anything, and follow the same PII rules and audit trail as the chat. They come with the next release.

## Quick start

On a Linux server (x86_64) with Docker. The server needs no GPU of its own.

```bash
pipx install fadenstack
faden deploy
```

Open the address `faden deploy` prints, such as `https://<server>`, and sign in. It serves HTTPS with a certificate made on the server; trust its `~/fadenstack/tls/ca.crt` once ([HTTPS and trust](https://help.fadenstack.com/operate/https/)), or bring your own certificate. Add your GPU machines under **Machines → Add a machine** and deploy a model from the **model marketplace**. Your people can start chatting, and your apps can use any OpenAI client:

```python
from openai import OpenAI

client = OpenAI(base_url="https://<server>/v1", api_key="<your key>")
reply = client.chat.completions.create(
    model="qwen-chat",
    messages=[{"role": "user", "content": "Hello from Fadenstack"}],
)
```

Already running vLLM? Fadenstack finds the containers on your machines and puts them behind the gateway without restarting them.

## How it fits together

```mermaid
flowchart TB
  subgraph people ["People and apps"]
    chat[Chat for everyone]
    office["Agents in Chrome and Office"]
    sdk["Your apps and agents<br/>.NET and TypeScript SDKs"]
    local[["Local tools of each agent<br/>open document · files · desktop apps"]]
  end
  subgraph fs ["Fadenstack · one system, run by your IT"]
    gw["/v1 gateway<br/>limits · routing · PII · audit"]
    skills[("Skills<br/>shared · versioned")]
    kb[("Knowledge base")]
    router{{"Tool router<br/>server, local or both"}}
  end
  subgraph tools ["Company tools"]
    mcp["MCP servers<br/>registered once · hosted or in containers"]
  end
  subgraph models ["Models"]
    gpu["Your NVIDIA machines<br/>vLLM on Ray"]
    priv[Private endpoints]
    ext["Outside providers<br/>only where policy allows"]
  end
  chat --> gw
  office -.-> gw
  sdk --> gw
  local <-.->|"local tools over WebSocket"| router
  gw -->|"how to work"| skills
  gw <-->|"what it knows"| kb
  gw <--> router
  router -->|"server tools"| mcp
  gw --> gpu
  gw --> priv
  gw -.-> ext
  router ~~~ gpu
  router ~~~ priv
  router ~~~ ext
  style gw stroke:#FF4D6D,stroke-width:3px
  style router stroke:#FF4D6D,stroke-width:2px
  style office stroke-dasharray: 5 5
```

## Repositories

| Repository | What it is |
|---|---|
| **[fadenstack](https://github.com/fadenstack/fadenstack)** | The platform: gateway, chat, console and control plane, PII service, MCP and skills registries, plus the CLI and the node agent. Apache-2.0. |
| **[fadenstack-sdk-dotnet](https://github.com/fadenstack/fadenstack-sdk-dotnet)** · **[fadenstack-sdk-typescript](https://github.com/fadenstack/fadenstack-sdk-typescript)** | SDKs for agents in other software (`Fadenstack.Client`, `Fadenstack.Agents`; `@fadenstack/client`, `@fadenstack/agents`): tools, approvals, sessions on the device and a chat panel. Apache-2.0.<br><a href="https://www.nuget.org/packages/Fadenstack.Agents"><img alt="Fadenstack.Agents on NuGet" src="https://img.shields.io/nuget/vpre/Fadenstack.Agents?label=nuget&style=flat-square&color=486A91&labelColor=0A0E1A"></a> <a href="https://www.npmjs.com/package/@fadenstack/agents"><img alt="@fadenstack/agents on npm" src="https://img.shields.io/npm/v/@fadenstack/agents?label=npm&style=flat-square&color=486A91&labelColor=0A0E1A"></a> |
| **[mcp-server-brave](https://github.com/fadenstack/mcp-server-brave)** | Brave Search as MCP tools, for web and local search. Apache-2.0. |
| **[mcp-server-searxng](https://github.com/fadenstack/mcp-server-searxng)** | Web search through your own SearXNG, with SearXNG and the MCP server in one container. Apache-2.0. |
| **[mcp-server-webscraper](https://github.com/fadenstack/mcp-server-webscraper)** | Turns web pages into compact, model-ready text or Markdown. Apache-2.0. |

Fadenstack continues the llm.port project under a new name; the [llm-port](https://github.com/llm-port) organization keeps that line's archive, up to its last release, 0.3.0.

<!--
  Add these rows as each repository becomes public:
| **fadenstack-rag** | The retrieval engine: vector, keyword and hybrid search over your documents and file servers. |
| **fadenstack-docling** | Rich document extraction (tables, images, pages) feeding the knowledge base. |
| **fadenstack-auth** · **fadenstack-mailer** | Single sign-on and mail delivery services. |
-->

## Why the name

<picture><source media="(prefers-color-scheme: dark)" srcset="./mark-dark.svg"><img src="./mark-light.svg" width="44" alt="The Fadenstack mark"></picture>
&nbsp;→&nbsp;
<picture><source media="(prefers-color-scheme: dark)" srcset="./f-dark.svg"><img src="./f-light.svg" width="44" alt="The mark seen from the front: the letter F"></picture>

In German, *der rote Faden* (the red thread) is the guiding idea that runs through something and holds it together as a whole.

The expression goes back to Goethe's *Die Wahlverwandtschaften* (*Elective Affinities*, 1809). Goethe describes a red thread woven through every rope of the English Royal Navy. It could not be pulled out without unravelling the rope, and even a small piece could still be recognized as belonging to the Crown. He used the image for a thread that connects the whole and gives it coherence.

**Fadenstack** is that thread through your organization's AI. Chat assistants, agents, data, models, tools and infrastructure are connected once, governed in one place, and traceable end to end.

**Every model. Every source. One thread.**

## Community and Enterprise

The Fadenstack server is open source under **Apache-2.0**. The CLI, the node agent, the SDKs and the MCP servers are **Apache-2.0**. The agents for Chrome and Office are free to use with any Fadenstack server, but not open source.

Enterprise is planned and adds what regulated teams ask for, on the same platform: single sign-on, content policies on prompts, answers and tool calls, limits on what each agent's tools may do, an auditor's view with exports, and support with an SLA. Planned features may change. [Get in touch →](https://emagin8.de/contact?subject=Fadenstack)

Issues and ideas are welcome in each repository. Please open an issue before you send a pull request.

Fadenstack runs several upstream open-source services in their own containers, and each keeps its own licence. See [THIRD_PARTY_NOTICES.md](https://github.com/fadenstack/.github/blob/main/profile/THIRD_PARTY_NOTICES.md).

---

<p align="center"><sub>Built in Germany by <a href="https://emagin8.de">Emagin8</a> · English · Deutsch · Français · Español · 中文</sub></p>
