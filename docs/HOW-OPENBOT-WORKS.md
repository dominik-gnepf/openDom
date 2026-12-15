# How OpenBot works

**In one sentence:** OpenBot is a free desktop app that runs AI agents (Codex, Claude Code, Gemini, Grok and others) as a team on your own computer, and keeps their chats, files and history on that computer.

> Source: upstream `openbot-hub/openbot` at commit `d2936f8b`, 2026-12-15. Based on [`docs/ARCHITECTURE.md`](ARCHITECTURE.md), [`docs/architecture/`](architecture/) and [openbot.run](https://openbot.run).

## Contents

1. [The big picture](#1-the-big-picture)
2. [Parts of the system](#2-parts-of-the-system)
3. [How a message travels](#3-how-a-message-travels)
4. [Where your data lives](#4-where-your-data-lives)
5. [Agents, providers and tools](#5-agents-providers-and-tools)
6. [Routines, webhooks and the local scripts API](#6-routines-webhooks-and-the-local-scripts-api)
7. [Phones, watches and remote access](#7-phones-watches-and-remote-access)
8. [Security rules](#8-security-rules)
9. [Licence and cost](#9-licence-and-cost)
10. [Glossary](#10-glossary)

---

## 1. The big picture

OpenBot runs on your computer (macOS, Windows or Linux). It does not run the AI models itself. It starts AI tools, called **providers**, and gives each one a **persistent agent**: a named teammate with its own workspace, chat history and settings.

```mermaid
flowchart LR
    subgraph You["You"]
        D[Desktop window]
        P[Phone or watch]
        B[Browser client]
    end
    subgraph Computer["Your computer: OpenBot host"]
        APP[OpenBot desktop app]
        DB[(openbot.db)]
        WS[Workspaces and files]
    end
    subgraph Providers["Provider tools (one per agent)"]
        C1[Codex]
        C2[Claude Code]
        C3[Gemini / Grok / others]
    end
    subgraph Cloud["Optional cloud"]
        AUTH[Account service]
        SIG[Signal relay]
    end
    AI[(AI company servers)]

    D --> APP
    P -. encrypted .-> SIG --> APP
    B -. encrypted .-> SIG
    APP --> DB
    APP --> WS
    APP --> C1 & C2 & C3
    C1 & C2 & C3 --> AI
    APP -. sign-in only .-> AUTH
```

Solid lines stay on your computer or go straight to the AI provider you chose. Dotted lines are optional.

## 2. Parts of the system

```mermaid
flowchart TB
    R["Renderer<br/>src/renderer/<br/>the window you see"]
    PR["Preload<br/>src/preload/<br/>narrow typed bridge"]
    M["Main process<br/>src/main/<br/>OS access, checks each request"]
    BE["Backend<br/>src/backend/<br/>agents, queues, data, browser host"]
    C["Shared contracts<br/>packages/contracts/<br/>types and limits only"]

    R -->|typed IPC| PR -->|IPC channels| M
    M -->|service calls| BE
    R -. imports types .-> C
    M -. imports types .-> C
    BE -. imports types .-> C
```

| Part | Folder | What it does |
|---|---|---|
| Renderer | `src/renderer/` | The window. Built with SolidJS. It cannot touch the system directly. |
| Preload | `src/preload/` | A narrow bridge. It maps calls to IPC channels and holds no business rules. |
| Main process | `src/main/` | Starts the app, validates every request from the window, and talks to the operating system. |
| Backend | `src/backend/` | Provider adapters, message queues, event storage, the browser host, routines. |
| Contracts | `packages/contracts/` | Plain type definitions and limits. No Electron, no UI code. |
| Mobile app | `apps/mobile/` | Phone and watch client for your computer. |
| Web app | `apps/web/` | Browser client for a joined host. |
| Remote Signal service | `remote/api/` | Helps phones and browsers reach your computer through encrypted links. |
| Account service | `apps/auth-api/` | Optional sign-in with one-time email codes. Runs on Cloudflare. |

**The key rule:** the window never touches the system directly. Every request goes through the main process, which checks it first. Provider code never changes the screen. It sends events, and the backend saves them before the window shows them.

## 3. How a message travels

```mermaid
sequenceDiagram
    autonumber
    participant U as You
    participant R as Window (renderer)
    participant M as Main process
    participant B as Backend
    participant DB as openbot.db
    participant P as Provider (e.g. Claude Code)
    U->>R: Types a message
    R->>M: Typed IPC call
    M->>M: Checks sender and input
    M->>B: Adds message to agent queue (FIFO)
    B->>P: Sends to provider session
    P-->>B: Streams events (text, tool calls, questions)
    B->>DB: Saves each event first
    B-->>M: Updated state
    M-->>R: Pushes change
    R-->>U: Shows reply
```

**Queue states:** each agent has a first-in, first-out queue. You can pause, resume or cancel it. The queue survives a crash because it is saved in the database.

## 4. Where your data lives

```mermaid
flowchart LR
    subgraph Local["On your computer (stays there)"]
        DB[(openbot.db<br/>agents, chats, queues,<br/>reactions, attachments)]
        F[Workspace folders<br/>and file transfers]
        BR[Browser data]
        LOG[Logs and diagnostics<br/>secrets redacted]
    end
    subgraph Ext["Leaves your computer only when you use it"]
        PV[AI provider you signed in to]
        SITE[Websites an agent visits]
        ACC[Account service<br/>accounts, memberships, host settings]
    end
    Local -. no chats, files or commands .-> ACC
```

- **Your data** (chats, files, browser data) stays on the computer that runs OpenBot.
- **The account service** keeps accounts, avatars, host settings and session records. It does not hold chats, files or commands.
- **Backups are your job.** OpenBot does not back up `openbot.db` before an upgrade.

## 5. Agents, providers and tools

```mermaid
flowchart TB
    AG["Persistent agent<br/>own workspace, history, settings"]
    AD["Provider adapter"]
    subgraph Providers["Supported providers"]
        direction LR
        P1[Codex App Server]
        P2[Claude Code]
        P3[Grok CLI]
        P4[Gemini]
        P5[OpenCode]
        P6["ACP agents<br/>Cursor, Cline, Kimi,<br/>Devin, Copilot, Mistral, Hermes"]
    end
    T["Built-in tools offered to every provider<br/>ask_user, send_message, list_agents,<br/>remember, search_memories, generate_image,<br/>attach_files_to_response, routine_no_update ..."]
    AG --> AD --> Providers
    AG --> T
    T -. less common tools .-> TS["Tool search<br/>finds tools by keyword"]
```

- **Providers** are adapters, one per tool. ACP (Agent Client Protocol) is a standard way to plug in agent tools.
- **Custom agents** can use any OpenAI-compatible server, such as Ollama or LM Studio, on your computer or on the internet.
- **Context monitoring** compacts a long chat before the model's window fills up.
- **Skills and plugins** add task instructions and MCP servers, stored in skill folders.

## 6. Routines, webhooks and the local scripts API

```mermaid
flowchart LR
    subgraph Triggers
        SCH[Schedule<br/>daily, weekly, once ...]
        HOOK[Signed webhook<br/>from another system]
        SCRIPT[Local script<br/>on 127.0.0.1 with a token]
        MANUAL[Button press]
    end
    Q["Agent queue<br/>(same FIFO as chats)"]
    RUN["Agent run<br/>new session per run"]
    OUT["Report or result<br/>or silence (routine_no_update)"]
    SCH --> Q
    HOOK -- signature checked on your computer --> Q
    SCRIPT --> Q
    MANUAL --> Q
    Q --> RUN --> OUT
```

- **Routines** run a saved instruction on a schedule or by hand. Each run is saved, so it resumes after a crash.
- **Webhook routines** start a run when a signed request arrives. Secrets are encrypted, and signatures are checked on your computer.
- **Local scripts API** listens only on `127.0.0.1`, behind a random bearer token. It runs only while an agent has automation enabled. Web pages cannot reach it, because requests with an `Origin` header are refused. Each agent has an hourly limit.

## 7. Phones, watches and remote access

```mermaid
sequenceDiagram
    autonumber
    participant Ph as Phone app
    participant S as Signal relay (remote/api)
    participant H as Your computer (host)
    Ph->>S: Asks to connect (ticket check)
    S-->>Ph: TURN credentials, route info
    H->>S: Same, from your computer
    Note over Ph,H: Signal sets up an encrypted link.<br/>The relay cannot read the content.
    Ph<<->>H: Chats, queues, files (end to end encrypted)
    Note over Ph: Phone keeps a read-only, encrypted copy.<br/>Sign-out or server removal deletes it.
```

- The phone and watch apps connect to **your** computer, which is the **host**. The host is the source of truth.
- Connections use Signal, end to end encrypted. TURN relays help when a network blocks direct links.

## 8. Security rules

```mermaid
flowchart LR
    W["Window<br/>sandboxed, no system access"] -->|typed IPC only| M["Main process<br/>checks sender and input"]
    M --> B["Backend"]
    E["Logs, exports, analytics"] --- RED["Secrets redacted"]
```

- **Full access:** after your first-launch consent, agents can read and change files, run commands, use the network and control the browser without asking each time. Run only agents you trust, and keep backups.
- **Window sandbox:** the window has context isolation and cannot import main or backend code.
- **Redaction:** secrets are masked in logs, exports and analytics.

## 9. Licence and cost

- **Licence:** PolyForm Noncommercial 1.0.0. You may read, change, run and share the code for noncommercial purposes such as personal use, study and research. Commercial use needs a separate licence.
- **Cost:** the app is free for noncommercial use, with no locked core features. You pay only the AI provider you already use.
- **Open source note:** this is source-available. It is not an OSI-approved "open source" licence, because it limits commercial use.
- **Paid and private parts:** optional paid services exist (for example OpenBot credits for media generation). Credit-based media generation uses a private gateway service that is not in the public repo, so it cannot run from the public code alone.

## 10. Glossary

| Term | Meaning |
|---|---|
| Agent | A named, persistent AI teammate with its own workspace and history. |
| Provider | The AI tool an agent runs on, such as Claude Code or Codex. |
| Host | The computer that runs OpenBot and holds the data. |
| Routine | A saved instruction that runs on demand or on a schedule. |
| Queue | The ordered list of messages waiting for an agent. |
| ACP | Agent Client Protocol, a standard way to plug in agent tools. |
| IPC | Inter-process communication: how the window and main process talk. |
| Signal | The encrypted link used by remote phones and browsers. |
| TURN | A relay server that helps two devices connect through strict networks. |
