---
layout: article
title: "Tools, Plugins, Skills & MCP: The AI Extension Landscape"
---

# Tools, Plugins, Skills & MCP: The AI Extension Landscape

> **A practitioner's guide to understanding, comparing, and choosing the right extension mechanisms for LLM applications — from native tool calling to the Model Context Protocol.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](#license)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [The Extension Problem](#the-extension-problem)
- [The Four Pillars](#the-four-pillars)
  - [1. Tool Calling (Function Calling)](#1-tool-calling-function-calling)
  - [2. Skills](#2-skills)
  - [3. Plugins](#3-plugins)
  - [4. Model Context Protocol (MCP)](#4-model-context-protocol-mcp)
- [Architecture Deep Dive](#architecture-deep-dive)
  - [Tool Calling Architecture](#tool-calling-architecture)
  - [Skills Architecture](#skills-architecture)
  - [Plugin Architecture](#plugin-architecture)
  - [MCP Architecture](#mcp-architecture)
- [Head-to-Head Comparison](#head-to-head-comparison)
- [Pros and Cons Analysis](#pros-and-cons-analysis)
- [When to Use What: Decision Framework](#when-to-use-what-decision-framework)
  - [Decision Tree](#decision-tree)
  - [Use Case Mapping](#use-case-mapping)
- [Practical Examples](#practical-examples)
  - [Example 1: Customer Support Bot](#example-1-customer-support-bot)
  - [Example 2: Developer Productivity Agent](#example-2-developer-productivity-agent)
  - [Example 3: Enterprise Data Analyst](#example-3-enterprise-data-analyst)
  - [Example 4: Content Operations Pipeline](#example-4-content-operations-pipeline)
  - [Example 5: Sales Intelligence Agent](#example-5-sales-intelligence-agent)
  - [Example 6: DevOps Incident Responder](#example-6-devops-incident-responder)
- [Combining Extension Mechanisms](#combining-extension-mechanisms)
- [Security and Governance](#security-and-governance)
- [Migration Strategies](#migration-strategies)
- [Future Outlook](#future-outlook)
- [Conclusion](#conclusion)
- [References](#references)
- [License](#license)
- [Contributing](#contributing)

---

## Executive Summary

Large Language Models ship with impressive general capabilities — but production applications demand **specificity**. They need to query databases, execute code, follow corporate workflows, and integrate with dozens of external services.

The AI ecosystem has responded with four distinct extension mechanisms:

| Mechanism | One-Liner | Think of it as... |
|-----------|-----------|-------------------|
| **Tool Calling** | Model invokes developer-defined functions | A surgeon's scalpel |
| **Skills** | Reusable instruction packs that teach workflows | A training manual |
| **Plugins** | Installable bundles of skills + tools + integrations | A Swiss Army knife |
| **MCP** | Open protocol connecting any AI to any service | A universal power adapter |

Each solves a different facet of the extension problem. Choosing wrong means over-engineering simple tasks or under-powering complex ones.

**This guide provides the clarity to choose right.**

---

## The Extension Problem

Out of the box, an LLM can reason, summarize, and generate text. It **cannot**:

- ❌ Query your production database
- ❌ Send a Slack message
- ❌ Follow your company's 47-step deployment checklist
- ❌ Access real-time stock prices
- ❌ Execute code in a sandboxed environment
- ❌ Authenticate against your SSO

The gap between what LLMs *know* and what they can *do* is the extension problem. Four mechanisms have emerged to bridge it — each with distinct philosophies, capabilities, and trade-offs.

```
┌─────────────────────────────────────────────────────────────────┐
│                     THE EXTENSION SPECTRUM                       │
│                                                                  │
│  Simple ◄──────────────────────────────────────────► Complex     │
│                                                                  │
│  Tool Calling    Skills       Plugins         MCP                │
│  ─────────      ─────────    ─────────       ─────────           │
│  One function   Workflow     Bundled          Universal           │
│  at a time      instructions capabilities    protocol            │
│                                                                  │
│  "Call this"    "Do it       "Install and    "Connect to          │
│                  this way"    go"             anything"            │
└─────────────────────────────────────────────────────────────────┘
```

---

## The Four Pillars

### 1. Tool Calling (Function Calling)

**What it is:** The model decides when to invoke developer-defined functions, extracts structured arguments, and incorporates the results into its response.

**How it works:**

```
Developer                        LLM                         External API
    │                             │                               │
    │── Define tools (schema) ──►│                               │
    │                             │                               │
    │── User message ──────────►│                               │
    │                             │── "I need weather data" ──►  │
    │                             │                               │
    │                             │◄── { temp: 72, ... } ────── │
    │                             │                               │
    │◄── "It's 72°F today" ─────│                               │
```

**Key characteristics:**
- **Granularity:** Individual functions — one tool, one action
- **Schema-driven:** JSON Schema defines parameters, descriptions, and types
- **Model-initiated:** The LLM decides *when* and *what* to call
- **Developer-managed loop:** Tool outputs must be re-injected into the conversation by the developer; models do not automatically execute or persist results
- **Parallel execution:** Modern APIs support multiple simultaneous tool calls
- **Platform-specific:** OpenAI, Anthropic, Google each have their own implementation

**Code example (OpenAI):**

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get current weather for a city",
        "parameters": {
            "type": "object",
            "properties": {
                "city": {"type": "string"},
                "units": {"type": "string", "enum": ["celsius", "fahrenheit"]}
            },
            "required": ["city"]
        }
    }
}]

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Weather in Tokyo?"}],
    tools=tools
)
```

**Who provides it:** OpenAI, Anthropic, Google, Mistral, Cohere — virtually every LLM provider.

---

### 2. Skills

**What it is:** Reusable knowledge packs — folders containing markdown instructions, templates, scripts, and reference documents — that teach an LLM how to perform specific workflows. Often paired with an `AGENTS.md` file that defines the agent's identity and global context.

**How it works:**

```
┌─────────────────────────────────┐
│  skills/code-review/            │
│  ├── SKILL.md                   │  ← Instructions + metadata
│  ├── checklist.md               │  ← Review criteria
│  ├── examples/                  │  ← Good vs bad patterns
│  │   ├── approved.py            │
│  │   └── rejected.py            │
│  └── templates/                 │
│      └── review-comment.md      │  ← Output format
└─────────────────────────────────┘
          │
          ▼
    ┌────────────┐
    │ Claude/LLM  │ ── Loads SKILL.md on demand
    │             │ ── Follows instructions precisely
    │             │ ── Uses templates for output
    └────────────┘
```

**Key characteristics:**
- **Markdown-native:** Written as structured text, no code required
- **Progressive loading:** Only metadata loads initially — full content on demand (token-efficient)
- **Author-friendly:** Non-developers can create and maintain skills
- **Portable:** Works across Claude web, desktop, and Claude Code; API-level availability varies
- **Version-controlled:** Stored in repos, synced via git
- **Expanding beyond Anthropic:** The `SKILL.md` pattern is becoming a de facto standard, with similar concepts appearing in other ecosystems

**SKILL.md structure:**

```markdown
---
name: code-review
description: Review code changes using company standards
triggers:
  - "review this PR"
  - "check this code"
---

## Instructions

1. Read the diff carefully
2. Check against our style guide (see checklist.md)
3. Flag security issues with 🔴 severity markers
4. Suggest improvements with code examples
5. Format response using templates/review-comment.md

## Rules

- Never approve code with SQL injection risks
- Always check for proper error handling
- Limit feedback to 5 most impactful items
```

**Who provides it:** Anthropic pioneered the concept (Claude Skills). The `SKILL.md` format is gaining traction as an open standard, with similar instruction-pack patterns emerging across platforms.

---

### 3. Plugins

**What it is:** Installable packages that bundle skills, MCP tool connections, slash commands, and sub-agent configurations into a single distributable unit. (Not to be confused with the deprecated "ChatGPT Plugins" of 2023–2024, which were simpler API wrappers. Modern plugins are full agentic bundles.)

**How it works:**

```
┌──────────────────────────────────────────────┐
│  plugins/devops-agent/                        │
│                                               │
│  ├── manifest.json          ← Plugin metadata │
│  │                                            │
│  ├── skills/                ← Bundled skills  │
│  │   ├── deploy-checklist/SKILL.md            │
│  │   ├── rollback-procedure/SKILL.md          │
│  │   └── incident-triage/SKILL.md             │
│  │                                            │
│  ├── mcp/                   ← MCP connectors  │
│  │   ├── github-actions.json                  │
│  │   ├── datadog-connector.json               │
│  │   └── pagerduty-connector.json             │
│  │                                            │
│  └── commands/              ← Slash commands   │
│      ├── /deploy                              │
│      ├── /rollback                            │
│      └── /incident                            │
└──────────────────────────────────────────────┘
```

**Key characteristics:**
- **Composite:** Bundles multiple extension types into one installable unit
- **Role-based:** Transforms the LLM into a specialized agent (sales rep, DevOps engineer, legal reviewer)
- **Distributable:** Shared via marketplaces, GitHub repos, or org-internal registries
- **Developer-authored:** Requires scripting and configuration
- **Platform-targeted:** Currently strongest in Claude Code and Cowork, with agentic extension patterns emerging in VS Code, Cursor, and other editors

**Who provides it:** Anthropic (Claude Plugins), OpenAI (GPTs/Actions — part of the Assistants API, with different distribution and capabilities), and third-party plugin ecosystems.

---

### 4. Model Context Protocol (MCP)

**What it is:** An open, vendor-neutral protocol for connecting AI applications to external tools, data sources, and services. Often described as **"USB-C for AI."**

**How it works:**

```
┌────────────┐     ┌────────────┐     ┌────────────────┐
│  MCP Host   │     │ MCP Client │     │  MCP Server    │
│ (Claude,    │────▶│ (Protocol  │────▶│  (GitHub,      │
│  VS Code,   │     │  Bridge)   │     │   Postgres,    │
│  Cursor)    │     │            │◀────│   Slack...)    │
└────────────┘     └────────────┘     └────────────────┘
                         │
                    JSON-RPC 2.0
                    (stdio / HTTP+SSE)
```

**MCP exposes three primitives:**

| Primitive | What it provides | Example |
|-----------|-----------------|---------|
| **Tools** | Executable actions | `run_query`, `send_message`, `create_issue` |
| **Resources** | Structured data | Database rows, file contents, API responses |
| **Prompts** | Workflow templates | Pre-built task instructions |

**Key characteristics:**
- **Vendor-neutral:** Originated by Anthropic; adopted by OpenAI, Google, Microsoft, and others — works with any MCP-compatible LLM host
- **Open standard:** Governed by the Agentic AI Foundation (AAIF) under the Linux Foundation, co-founded by Anthropic, Block, and OpenAI
- **Bidirectional:** Both client and server can initiate communication
- **Transport-flexible:** Local (stdio) for dev tools, remote (HTTP+SSE) for cloud services
- **Ecosystem-rich:** Rapidly growing ecosystem of published servers and SDK downloads across multiple languages

**Server example (TypeScript):**

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";

const server = new McpServer({ name: "weather-server", version: "1.0.0" });

server.tool("get_weather", { city: z.string() }, async ({ city }) => {
  const data = await fetchWeatherAPI(city);
  return { content: [{ type: "text", text: JSON.stringify(data) }] };
});

// Transport: stdio for local, HTTP+SSE for remote
server.connect(new StdioServerTransport());
```

**Who provides it:** Open standard — Anthropic created it, now governed by the Agentic AI Foundation (AAIF) under the Linux Foundation. Adopted by OpenAI, Google, Microsoft, and hundreds of third-party developers. Verify current host/client support for your specific stack.

---

## Architecture Deep Dive

### Tool Calling Architecture

```
┌─────────────────────────────────────────────────────┐
│                   APPLICATION LAYER                  │
├─────────────────────────────────────────────────────┤
│                                                      │
│   User Input ──► LLM API Call ──► Tool Decision      │
│                      │                │               │
│                      │         ┌──────┴──────┐        │
│                      │         │ Tool Schema │        │
│                      │         │ Registry    │        │
│                      │         └──────┬──────┘        │
│                      │                │               │
│                      │         ┌──────▼──────┐        │
│                      │         │ Function    │        │
│                      │         │ Executor    │        │
│                      │         └──────┬──────┘        │
│                      │                │               │
│                      ◄── Result ──────┘               │
│                      │                                │
│                      ▼                                │
│               Final Response                          │
└─────────────────────────────────────────────────────┘
```

**Execution model:** Synchronous request-response. Developer owns the execution loop.

### Skills Architecture

```
┌─────────────────────────────────────────────────────┐
│                   RUNTIME LAYER                      │
├─────────────────────────────────────────────────────┤
│                                                      │
│   User Input ──► Intent Matching                     │
│                      │                               │
│              ┌───────▼────────┐                      │
│              │ Skill Registry │                      │
│              │ ┌────────────┐ │                      │
│              │ │ metadata   │ │  ← Always loaded     │
│              │ │ (triggers, │ │                      │
│              │ │  name)     │ │                      │
│              │ ├────────────┤ │                      │
│              │ │ SKILL.md   │ │  ← Loaded on match   │
│              │ │ templates/ │ │                      │
│              │ │ examples/  │ │                      │
│              │ └────────────┘ ││
│              └───────┬────────┘                      │
│                      │                               │
│                      ▼                               │
│              Guided Execution                        │
│              (follows instructions)                   │
└─────────────────────────────────────────────────────┘
```

**Execution model:** Progressive context loading — metadata first, full content on demand.

### Plugin Architecture

```
┌─────────────────────────────────────────────────────┐
│                   PLUGIN RUNTIME                     │
├─────────────────────────────────────────────────────┤
│                                                      │
│   User Input ──► /command or Intent Match            │
│                      │                               │
│              ┌───────▼────────┐                      │
│              │ Plugin Manager │                      │
│              │                │                      │
│              │ ┌────────────┐ │                      │
│              │ │ Skills     │─┼──► Workflow guidance  │
│              │ ├────────────┤ │                      │
│              │ │ MCP Tools  │─┼──► External actions   │
│              │ ├────────────┤ │                      │
│              │ │ Commands   │─┼──► User shortcuts     │
│              │ ├────────────┤ │                      │
│              │ │ Sub-Agents │─┼──► Delegated tasks    │
│              │ └────────────┘ │                      │
│              └───────┬────────┘                      │
│                      │                               │
│                      ▼                               │
│              Orchestrated Response                    │
└─────────────────────────────────────────────────────┘
```

**Execution model:** Composite — routes to the right sub-system per request.

### MCP Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     MCP ARCHITECTURE                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────┐    ┌──────────┐    ┌──────────────────────┐   │
│  │ MCP Host │    │  Client  │    │    MCP Servers        │   │
│  │          │───▶│  Pool    │───▶│                       │   │
│  │ Claude   │    │          │    │  ┌─── GitHub ──────┐  │   │
│  │ VS Code  │    │ Client 1 │────│──│ tools: [...]    │  │   │
│  │ Cursor   │    │ Client 2 │────│──│ resources: [...]│  │   │
│  │ Custom   │    │ Client N │────│──│ prompts: [...]  │  │   │
│  └──────────┘    └──────────┘    │  └─────────────────┘  │   │
│                                  │  ┌─── Postgres ────┐  │   │
│  Transport:                      │  │ tools: [query]  │  │   │
│  ├── stdio (local)               │  │ resources: [db] │  │   │
│  └── HTTP+SSE (remote)           │  └─────────────────┘  │   │
│                                  │  ┌─── Slack ───────┐  │   │
│  Protocol: JSON-RPC 2.0         │  │ tools: [send,   │  │   │
│  Auth: Host-dependent (OAuth, keys) │  │   search]       │  │   │
│                                  │  └─────────────────┘  │   │
│                                  └──────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

**Execution model:** Client-server with capability negotiation. Fully bidirectional.

---

## Head-to-Head Comparison

| Dimension | Tool Calling | Skills | Plugins | MCP |
|-----------|-------------|--------|---------|-----|
| **Primary Purpose** | Execute single functions | Teach repeatable workflows | Bundle capabilities into agents | Universal service connectivity |
| **Complexity** | 🟢 Low | 🟢 Low | 🟡 Medium | 🔴 High |
| **Setup Time** | Minutes | Minutes | Hours | Hours–Days |
| **Author Audience** | Developers | Anyone | Developers | Developers + DevOps |
| **External API Access** | ✅ Yes (dev-managed) | ❌ No (without plugins/MCP) | ✅ Yes (via MCP) | ✅ Yes (protocol-native) |
| **Vendor Lock-in** | 🔴 High (per-provider) | 🟡 Medium (Anthropic-first) | 🟡 Medium (platform) | 🟢 Low (open standard) |
| **Token Efficiency** | 🟡 Medium (schemas) | 🟢 High (progressive) | 🟡 Medium | 🟡 Medium (tool manifests) |
| **Composability** | Individual | Stackable | Bundled | Aggregatable |
| **Distribution** | Code-level | Git repos / UI | Marketplaces | Server registries |
| **Multi-LLM Support** | ❌ Per-provider | ❌ Anthropic-first | ❌ Per-platform | ✅ Any adopter |
| **Ecosystem Size** | Massive | Growing | Growing | Large and growing |
| **Offline Capable** | ✅ (local functions) | ✅ (markdown files) | ✅ (with local MCP) | ✅ (stdio transport) |

---

## Pros and Cons Analysis

### 🛠️ Tool Calling

<table>
<tr>
<td width="50%" valign="top">

**✅ Pros**
- Simple, well-documented across all providers
- Fine-grained control over each function
- Parallel execution support
- Schema-driven with JSON Schema definitions
- Battle-tested in production at scale
- Direct integration with existing APIs

</td>
<td width="50%" valign="top">

**❌ Cons**
- Provider-specific implementations
- No workflow guidance — just raw function access
- Schema bloat with many tools (token cost)
- Developer must manage execution loop
- No built-in distribution mechanism
- Rewriting required when switching LLM providers

</td>
</tr>
</table>

### 🎓 Skills

<table>
<tr>
<td width="50%" valign="top">

**✅ Pros**
- Extremely token-efficient (progressive loading)
- Non-developers can author and maintain
- Version-controlled via git
- Portable across Claude surfaces
- Fast to create and iterate
- Encodes tribal/institutional knowledge

</td>
<td width="50%" valign="top">

**❌ Cons**
- No external API access (instructions only)
- Anthropic-first ecosystem (expanding)
- Quality depends on instruction clarity
- No execution guarantees — model interprets
- Limited composability with external tools
- Can drift without maintenance

</td>
</tr>
</table>

### 🔌 Plugins

<table>
<tr>
<td width="50%" valign="top">

**✅ Pros**
- One-click install for complex capabilities
- Bundles skills + tools + integrations
- Role-based agent transformation
- Shareable via marketplaces
- Slash commands for common actions
- Sub-agent delegation for complex workflows

</td>
<td width="50%" valign="top">

**❌ Cons**
- Higher development complexity
- Platform-dependent (Claude Code/Cowork)
- Testing and debugging is harder
- Security review needed for third-party plugins
- Versioning and dependency management
- Overlap with MCP creates confusion

</td>
</tr>
</table>

### 🌐 MCP (Model Context Protocol)

<table>
<tr>
<td width="50%" valign="top">

**✅ Pros**
- Vendor-neutral — works with any MCP-adopting LLM
- Rapidly growing server ecosystem
- Rich primitive types (tools, resources, prompts)
- Bidirectional communication
- Strong security model (supports OAuth 2.1 for remote servers)
- Future-proof: emerging industry standard

</td>
<td width="50%" valign="top">

**❌ Cons**
- Higher initial setup complexity
- Server hosting and maintenance overhead
- Tool manifests consume context tokens
- Debugging distributed systems is harder
- Authentication complexity for remote servers
- Still evolving — breaking changes possible

</td>
</tr>
</table>

---

## When to Use What: Decision Framework

### Decision Tree

```
START: "I need my LLM to do something it can't do natively"
  │
  ├─► Is it a single, well-defined function?
  │     YES ──► TOOL CALLING
  │     │       "Call this API, return the result"
  │     │
  │     NO ──▼
  │
  ├─► Is it a repeatable workflow with no external APIs?
  │     YES ──► SKILL
  │     │       "Follow these steps every time"
  │     │
  │     NO ──▼
  │
  ├─► Do you need multi-LLM portability or centralized
  │   service connectivity?
  │     YES ──► MCP
  │     │       "Connect to GitHub, Postgres, and Slack"
  │     │
  │     NO ──▼
  │
  ├─► Does it need multiple tools + workflow guidance,
  │   distributed to a team?
  │     YES ──► PLUGIN
  │     │       "Be a DevOps agent with deploy capabilities"
  │     │
  │     NO ──▼
  │
  └─► Do you have a strict token budget?
        YES ──► TOOL CALLING (lean schemas)
        NO  ──► SKILL (richer instructions) or MCP
```

### Use Case Mapping

| Scenario | Recommended | Why |
|----------|-------------|-----|
| Fetch weather data in a chatbot | **Tool Calling** | Single function, simple schema |
| Format all PRs to company standards | **Skill** | Repeatable, no API needed |
| Build a sales agent that uses CRM + email + calendar | **Plugin** | Multi-tool role-based agent |
| Connect IDE to databases, APIs, and file systems | **MCP** | Multi-service, vendor-neutral |
| Classify support tickets by urgency | **Tool Calling** | Well-defined input/output |
| Onboard new engineers with company procedures | **Skill** | Knowledge transfer, no APIs |
| Legal contract review with DocuSign integration | **Plugin** | Workflow + external API |
| Build agent framework supporting multiple LLMs | **MCP** | Vendor-neutral tool access |
| Quick prototype with one API | **Tool Calling** | Fastest to implement |
| Standardize output across all team members | **Skill** | Consistency via shared instructions |
| Deploy internal toolset for org-wide AI use | **Plugin** | Distributable, installable |
| Enterprise integration layer for 20+ services | **MCP** | Scales, standard protocol |

---

## Practical Examples

### Example 1: Customer Support Bot

<table>
<tr><td width="33%" align="center">
<strong>🎯 Goal</strong><br/>
Resolve tickets faster
</td><td width="33%" align="center">
<strong>📊 Volume</strong><br/>
5,000 tickets/day
</td><td width="33%" align="center">
<strong>⚡ Target</strong><br/>
70% auto-resolution
</td></tr>
</table>

**Extension strategy: Tool Calling + Skill**

```
┌─────────────────────────────────────────────┐
│  CUSTOMER SUPPORT BOT                        │
│                                              │
│  Skill: "support-triage"                     │
│  ├── SKILL.md (tone, escalation rules)       │
│  ├── response-templates.md                   │
│  └── known-issues.md                         │
│                                              │
│  Tools:                                      │
│  ├── lookup_customer(email) → CRM data       │
│  ├── search_kb(query) → knowledge base       │
│  ├── create_ticket(details) → ticket ID      │
│  └── escalate_to_human(ticket_id, reason)    │
│                                              │
│  Flow:                                       │
│  1. Skill loads triage instructions           │
│  2. Tool fetches customer context             │
│  3. Tool searches knowledge base              │
│  4. Skill guides response tone + format       │
│  5. Tool creates/escalates as needed          │
└─────────────────────────────────────────────┘
```

**Why this combination:** The Skill handles the *how* (tone, process, escalation rules) while Tool Calling handles the *what* (data lookups, ticket creation). Neither alone is sufficient.

---

### Example 2: Developer Productivity Agent

<table>
<tr><td width="33%" align="center">
<strong>🎯 Goal</strong><br/>
Accelerate dev workflow
</td><td width="33%" align="center">
<strong>🔧 Integrations</strong><br/>
GitHub, Jira, Datadog
</td><td width="33%" align="center">
<strong>👥 Users</strong><br/>
Engineering team (50+)
</td></tr>
</table>

**Extension strategy: Plugin (Skills + MCP)**

```
┌─────────────────────────────────────────────┐
│  DEVELOPER PRODUCTIVITY PLUGIN               │
│                                              │
│  Skills:                                     │
│  ├── code-review/SKILL.md                    │
│  │   (company style guide, security checks)  │
│  ├── pr-description/SKILL.md                 │
│  │   (template, context extraction)          │
│  └── incident-response/SKILL.md              │
│      (triage steps, RCA template)            │
│                                              │
│  MCP Servers:                                │
│  ├── github-server (PRs, issues, actions)    │
│  ├── jira-server (tickets, sprints)          │
│  └── datadog-server (metrics, alerts)        │
│                                              │
│  Slash Commands:                             │
│  ├── /review   → trigger code review         │
│  ├── /deploy   → safe deployment pipeline    │
│  └── /incident → start incident response     │
│                                              │
│  Distribution: Internal GitHub repo           │
│  Install: `claude plugin add ./dev-agent`     │
└─────────────────────────────────────────────┘
```

**Why a Plugin:** Engineering teams need a *role* (dev assistant), not individual tools. The plugin bundles workflow knowledge (Skills), external access (MCP), and shortcuts (commands) into one installable package.

---

### Example 3: Enterprise Data Analyst

<table>
<tr><td width="33%" align="center">
<strong>🎯 Goal</strong><br/>
Self-serve analytics
</td><td width="33%" align="center">
<strong>📦 Data Sources</strong><br/>
Postgres, Snowflake, S3
</td><td width="33%" align="center">
<strong>🔒 Constraint</strong><br/>
Row-level security
</td></tr>
</table>

**Extension strategy: MCP**

```
┌─────────────────────────────────────────────┐
│  ENTERPRISE DATA ANALYST (MCP)               │
│                                              │
│  MCP Host: Internal AI Platform              │
│                                              │
│  MCP Servers:                                │
│  ├── postgres-server                         │
│  │   tools: [run_query, list_tables]         │
│  │   resources: [schema, sample_data]        │
│  │   auth: OAuth 2.1 + row-level policies    │
│  │                                           │
│  ├── snowflake-server                        │
│  │   tools: [warehouse_query, get_metrics]   │
│  │   resources: [dashboards, reports]        │
│  │                                           │
│  └── s3-server                               │
│      tools: [list_objects, get_csv]          │
│      resources: [data_lake_catalog]          │
│                                              │
│  Why MCP:                                    │
│  • Vendor-neutral (swap LLMs freely)         │
│  • Centralized auth via OAuth 2.1            │
│  • Each server enforces its own ACLs         │
│  • Schema auto-discovery reduces prompting   │
└─────────────────────────────────────────────┘
```

**Why MCP:** Multiple data sources with strict security requirements. MCP's standardized auth model and resource discovery makes it the right fit. The same servers work regardless of which LLM the platform runs.

---

### Example 4: Content Operations Pipeline

<table>
<tr><td width="33%" align="center">
<strong>🎯 Goal</strong><br/>
Consistent brand content
</td><td width="33%" align="center">
<strong>📝 Output</strong><br/>
Blog, social, email
</td><td width="33%" align="center">
<strong>👥 Authors</strong><br/>
Marketing team (non-dev)
</td></tr>
</table>

**Extension strategy: Skills**

```
┌─────────────────────────────────────────────┐
│  CONTENT OPERATIONS (SKILLS-ONLY)            │
│                                              │
│  skills/                                     │
│  ├── brand-voice/                            │
│  │   ├── SKILL.md (tone rules, vocabulary)   │
│  │   ├── do-dont.md (examples)               │
│  │   └── voice-chart.md (by channel)         │
│  │                                           │
│  ├── blog-writer/                            │
│  │   ├── SKILL.md (structure, SEO rules)     │
│  │   ├── template.md (post format)           │
│  │   └── seo-checklist.md                    │
│  │                                           │
│  ├── social-media/                           │
│  │   ├── SKILL.md (platform rules)           │
│  │   ├── twitter-template.md                 │
│  │   ├── linkedin-template.md                │
│  │   └── character-limits.md                 │
│  │                                           │
│  └── email-campaign/                         │
│      ├── SKILL.md (structure, CTA rules)     │
│      ├── subject-line-formulas.md            │
│      └── ab-test-guide.md                    │
│                                              │
│  Why Skills:                                 │
│  • Marketing team authors directly            │
│  • No APIs needed — pure knowledge            │
│  • Token-efficient progressive loading        │
│  • Git-versioned for brand consistency        │
└─────────────────────────────────────────────┘
```

**Why Skills alone:** Content operations are pure workflow — no external API calls, no data fetching. The marketing team maintains the skills in a git repo. Non-developers own the entire lifecycle.

---

### Example 5: Sales Intelligence Agent

<table>
<tr><td width="33%" align="center">
<strong>🎯 Goal</strong><br/>
Close deals faster
</td><td width="33%" align="center">
<strong>🔧 Systems</strong><br/>
Salesforce, LinkedIn, Slack
</td><td width="33%" align="center">
<strong>💰 Impact</strong><br/>
30% faster pipeline velocity
</td></tr>
</table>

**Extension strategy: Plugin (full stack)**

```
┌─────────────────────────────────────────────┐
│  SALES INTELLIGENCE PLUGIN                   │
│                                              │
│  manifest.json:                              │
│  { "name": "sales-intel",                    │
│    "role": "Senior Sales Analyst" }          │
│                                              │
│  Skills:                                     │
│  ├── lead-scoring/SKILL.md                   │
│  │   (ICP criteria, qualification matrix)    │
│  ├── proposal-writer/SKILL.md                │
│  │   (template, pricing guidance)            │
│  └── objection-handler/SKILL.md              │
│      (common objections + rebuttals)         │
│                                              │
│  MCP Servers:                                │
│  ├── salesforce  → pipeline data             │
│  ├── linkedin    → prospect enrichment       │
│  ├── slack       → deal notifications        │
│  └── calendar    → meeting scheduling        │
│                                              │
│  Commands:                                   │
│  /qualify <lead>  → score + recommend action  │
│  /proposal <deal> → draft from CRM data      │
│  /forecast        → pipeline analysis         │
└─────────────────────────────────────────────┘
```

**Why Plugin:** Sales needs both *knowledge* (how to score leads, write proposals) and *action* (pull CRM data, send Slack messages). A plugin unifies these into a role that any sales rep can install.

---

### Example 6: DevOps Incident Responder

<table>
<tr><td width="33%" align="center">
<strong>🎯 Goal</strong><br/>
Reduce MTTR by 50%
</td><td width="33%" align="center">
<strong>🚨 Alert Volume</strong><br/>
200 alerts/day
</td><td width="33%" align="center">
<strong>🔧 Stack</strong><br/>
K8s, Datadog, PagerDuty
</td></tr>
</table>

**Extension strategy: MCP + Skill**

```
┌─────────────────────────────────────────────┐
│  INCIDENT RESPONDER                          │
│                                              │
│  Skill: "incident-runbook"                   │
│  ├── SKILL.md                                │
│  │   Step 1: Assess severity (P1-P4)         │
│  │   Step 2: Check correlated alerts          │
│  │   Step 3: Identify root cause service      │
│  │   Step 4: Execute runbook for service      │
│  │   Step 5: Draft RCA if P1/P2              │
│  ├── severity-matrix.md                      │
│  └── rca-template.md                         │
│                                              │
│  MCP Servers:                                │
│  ├── datadog-server                          │
│  │   tools: [get_alerts, query_metrics,      │
│  │           get_dashboard]                  │
│  ├── kubernetes-server                       │
│  │   tools: [get_pods, get_logs,             │
│  │           restart_deployment]             │
│  ├── pagerduty-server                        │
│  │   tools: [create_incident,                │
│  │           escalate, resolve]              │
│  └── github-server                           │
│      tools: [get_recent_deploys,             │
│              trigger_rollback]               │
│                                              │
│  Why MCP + Skill (not Plugin):               │
│  • MCP servers reused across multiple agents  │
│  • Skill maintained by SRE team directly      │
│  • No marketplace distribution needed         │
│  • Maximum flexibility for server upgrades    │
└─────────────────────────────────────────────┘
```

**Why MCP + Skill (not a Plugin):** The MCP servers here serve multiple use cases beyond incident response. The Skill adds incident-specific guidance without bundling everything into a monolithic plugin. This composition is more flexible when the same servers power other agents.

---

## Combining Extension Mechanisms

The four mechanisms are not mutually exclusive. In practice, production systems layer them:

```
┌─────────────────────────────────────────────────────┐
│             LAYERED EXTENSION ARCHITECTURE            │
│                                                      │
│  Layer 4: PLUGINS                                    │
│  ┌─────────────────────────────────────────────┐    │
│  │  One-click install, role-based agents        │    │
│  │  Bundles: Skills + MCP + Commands            │    │
│  └──────────────────┬──────────────────────────┘    │
│                     │                                │
│  Layer 3: SKILLS    │                                │
│  ┌──────────────────▼──────────────────────────┐    │
│  │  Workflow guidance, institutional knowledge   │    │
│  │  Progressive loading, token-efficient         │    │
│  └──────────────────┬──────────────────────────┘    │
│                     │                                │
│  Layer 2: MCP       │                                │
│  ┌──────────────────▼──────────────────────────┐    │
│  │  Universal connectivity, vendor-neutral       │    │
│  │  Tools + Resources + Prompts                  │    │
│  └──────────────────┬──────────────────────────┘    │
│                     │                                │
│  Layer 1: TOOL CALLING                               │
│  ┌──────────────────▼──────────────────────────┐    │
│  │  Native LLM function execution                │    │
│  │  Schema-driven, provider-specific             │    │
│  └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
```

**Recommended combination patterns:**

| Pattern | Layers Used | When |
|---------|-------------|------|
| **Lightweight** | Tool Calling only | Prototypes, single-function integrations |
| **Knowledge-first** | Tool Calling + Skills | Internal workflows with some API access |
| **Service-oriented** | MCP + Skills | Multi-service enterprise integrations |
| **Full agent** | Plugin (all layers) | Role-based agents distributed to teams |
| **Platform play** | MCP + Tool Calling | Multi-LLM support, maximum flexibility |

---

## Security and Governance

Each extension mechanism introduces different security considerations:

| Concern | Tool Calling | Skills | Plugins | MCP |
|---------|-------------|--------|---------|-----|
| **Data exposure** | Dev-controlled | Low (text only) | Medium (bundled) | Server-controlled |
| **Auth model** | Custom | N/A | Platform | OAuth 2.1 |
| **Injection risk** | Prompt injection via tool results | Instruction override | All attack vectors | Tool poisoning |
| **Audit trail** | Dev-implemented | Git history | Platform logs | Server logs + JSON-RPC |
| **Sandboxing** | Dev responsibility | N/A | Platform-managed | Server-level isolation |

**Security recommendations:**

1. **Tool Calling:** Validate and sanitize all tool outputs before feeding back to the model. Never trust raw API responses as safe context. Implement rate limiting and cost caps on tool invocations.
2. **Skills:** Review SKILL.md changes in PRs — a malicious skill is essentially system-prompt injection by design, capable of fundamentally rewiring the agent's behavior. Treat skill authoring with the same rigor as code review.
3. **Plugins:** Only install plugins from verified sources. Audit MCP server connections and permissions. Establish an internal plugin approval process for team-wide distribution.
4. **MCP:** Use remote servers with OAuth 2.1 or equivalent auth. Never expose stdio servers to untrusted networks. Implement rate limiting and audit logging on server-side tool execution. Monitor for tool poisoning attacks.

---

## Migration Strategies

### From Tool Calling → MCP

```
Phase 1: Wrap existing functions as MCP tools
Phase 2: Add resources for data that was in prompts
Phase 3: Deploy as MCP server (local → remote)
Phase 4: Register with MCP host for auto-discovery
```

**When to migrate:** You need multi-LLM support, or you're managing 10+ tool schemas across projects.

### From Skills → Plugins

```
Phase 1: Identify skills that need external data
Phase 2: Add MCP server connections for required APIs
Phase 3: Create slash commands for frequent actions
Phase 4: Bundle into manifest.json, distribute
```

**When to migrate:** Your skills outgrow pure instruction mode — they need to *act*, not just *guide*.

### From Custom Integrations → MCP

```
Phase 1: Audit existing integrations (APIs, SDKs)
Phase 2: Map to MCP primitives (tools, resources, prompts)
Phase 3: Build or adopt existing MCP servers
Phase 4: Replace custom code with MCP client calls
Phase 5: Decommission legacy integration layer
```

**When to migrate:** You're building a platform that must support multiple LLMs, or your integration count exceeds what per-provider tool calling can maintain.

### From Multiple Agents → Single Orchestrated Agent

```
Phase 1: Audit existing agents (capabilities, overlap, gaps)
Phase 2: Extract shared skills into common skill library
Phase 3: Consolidate MCP servers (deduplicate, standardize auth)
Phase 4: Build orchestrator plugin that routes to sub-agents
Phase 5: Migrate users, decommission standalone agents
```

**When to consolidate:** You have 5+ specialized agents with overlapping capabilities. Users are confused about which agent to use. Maintenance overhead is growing linearly with agent count.

---

## Future Outlook

The extension landscape is converging. Key trends shaping the near and medium-term:

**1. MCP as the universal layer**
MCP adoption is accelerating with growing ecosystem support across major providers. It is becoming the standard integration protocol — similar to how REST became the standard for web APIs. Verify current host/client compatibility for your environment before committing.

**2. Skills becoming cross-platform**
Anthropic pioneered the concept, but skill-like instruction packs are appearing in other ecosystems. Expect an open standard for portable skills as the pattern matures.

**3. Plugin marketplaces maturing**
Anthropic's plugin directory, OpenAI's GPT Store, and emerging third-party registries are driving a plugin economy. Quality signals (reviews, security audits, usage metrics) will differentiate viable plugins from noise.

**4. Composable agent architectures**
The future is not one mechanism — it is all four, composed. Tool calling provides the execution primitive. Skills provide the knowledge. MCP provides the connectivity. Plugins package it all for distribution.

```
Near-Term              Medium-Term             Long-Term
─────────────────────────────────────────────────────────
MCP adoption grows     MCP becomes standard    Universal
Skills cross-platform  Plugins mature          Composable
Plugin early access    Cross-platform skills   Agent OS
                       Agent consolidation
```

**5. Token-aware orchestration**
As context windows grow but remain finite, extension mechanisms will need to be smarter about what they load. Expect dynamic tool manifests, lazy resource loading, and AI-driven capability selection — loading only the tools relevant to the current task.

---

## Conclusion

There is no single "best" extension mechanism. The right choice depends on your:

- **Complexity:** Simple function → Tool Calling. Complex role → Plugin.
- **Audience:** Non-developers → Skills. Developers → MCP/Tool Calling.
- **Portability:** Single LLM → Tool Calling/Skills. Multi-LLM → MCP.
- **Distribution:** Personal use → Skills. Team/org → Plugins.
- **Integration depth:** No external APIs → Skills. Many APIs → MCP.

**The expert move:** Combine mechanisms. Use Skills for workflow knowledge, MCP for external connectivity, Tool Calling for quick prototypes, and Plugins when you need to distribute the complete package.

Start with the simplest mechanism that solves your problem. Migrate to more complex ones only when the need is clear and the ROI justifies the effort.

---

## References

- [Model Context Protocol — Official Specification](https://modelcontextprotocol.io/)
- [Anthropic — Extending Claude with Skills and MCP](https://claude.com/blog/extending-claude-capabilities-with-skills-mcp-servers)
- [Anthropic — Plugins for Claude Code and Cowork](https://claude.com/plugins)
- [OpenAI — Function Calling Documentation](https://developers.openai.com/api/docs/guides/function-calling)
- [Google — Gemini Function Calling](https://ai.google.dev/gemini-api/docs/function-calling)
- [MCP Architecture Overview](https://modelcontextprotocol.io/docs/learn/architecture)
- [Claude Skills vs MCP — Technical Comparison](https://intuitionlabs.ai/articles/claude-skills-vs-mcp)
- [The Claude Customization Stack](https://www.ado.im/posts/claude-customization-stack-mcp-skills-plugins/)
- [LLM API Tool Comparison](https://apimagic.ai/blog/llm-tool-comparison)
- [Linux Foundation — Agentic AI Foundation](https://www.linuxfoundation.org/)

---

## License

This work is licensed under the [MIT License](https://opensource.org/licenses/MIT).

---

## Contributing

Contributions are welcome. Please open an issue to discuss proposed changes or submit a pull request.
