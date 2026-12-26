### Hi, I'm HexCine

Independent developer building **lightweight, local-first AI gateways, MCP tools, and offline CI/verification utilities**.

My focus is **zero-bloat engineering**: tools that use stock standard libraries where possible, leave a tiny RAM footprint, ship with transparent threat models, and stay small enough for any developer to read and audit in minutes.

---

#### Featured Project

- **[dot-omni](https://github.com/HexCine/dot-omni)** — Ultra-lightweight (`~2 MB` idle RAM, 0 required dependencies) local MCP & OpenAI-compatible gateway for **OpenAI ChatGPT Dots** over official MCP Events, with native vision for screenshots/PDF/Office files, Dot-only quota guardrails (`pure_reasoning`), and a 1-minute setup wizard.

#### Selected Open-Source Utilities

| Project | What it solves |
|---|---|
| **[rehearsql](https://github.com/HexCine/rehearsql)** | Rehearse SQLite migrations on an in-memory snapshot and detect silent row loss |
| **[backupscope](https://github.com/HexCine/backupscope)** | Find Docker mount paths missing from a fresh restic snapshot (read-only CLI + portable HTML reports) |
| **[checkreach](https://github.com/HexCine/checkreach)** | Offline contract tests for GitHub Actions required-check reachability and skipped-gate failures |
| **[wheeltwin](https://github.com/HexCine/wheeltwin)** | Compare Python wheel contents after `RECORD` verification without executing package code |
| **[treeport](https://github.com/HexCine/treeport)** | Check Git filename portability across OSes before checkout |
| **[anchorhold](https://github.com/HexCine/anchorhold)** | Detect removed or silently retargeted documentation permalinks across HTML builds |

---

#### Languages & Core Stack

- **Languages:** Python (stdlib-first), TypeScript / JavaScript, SQL (SQLite), PowerShell, Bash, HTML5 / CSS3
- **Protocols & Tooling:** Model Context Protocol (MCP / MCP Events / JSON-RPC 2.0), Standard Webhooks (HMAC-SHA256), OpenAI HTTP/SSE APIs, GitHub Actions, Docker, SQLite WAL
