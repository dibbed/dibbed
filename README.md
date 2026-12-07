# Ali Khalili

**Backend & Systems Automation Engineer**  
[Portfolio](https://dibbed.github.io/) · [Telegram](https://t.me/dibbed) · [Email](mailto:ali0.0kh1380@gmail.com) · [GitHub](https://github.com/dibbed)

Python developer focused on asynchronous backend services, MTProto automation, developer tooling, and retrieval systems. Current public projects include ComputerPilot MCP, TenantRAG, Psychology Atlas, and an interactive chemistry explorer. I also study psychology, with an interest in the intersection of software and learning.

## Core Engineering Areas

**Backend & Async:** Python, asyncio, FastAPI, Django  
**Messaging & Telegram:** MTProto, Pyrogram, Telethon, Telegram Bot API  
**Databases & Caching:** PostgreSQL, Redis, MongoDB, SQLite  
**Agents & Automation:** Model Context Protocol (MCP), Playwright  
**Infrastructure & Systems:** Linux, systemd, Docker, Nginx  

## Featured Engineering Projects

### [Telegram Voice Streamer](https://github.com/dibbed/telegram-voice-streamer)
Self-hosted Telegram audio and video playback bot with MTProto helper-account pools, group administration, and subscription-credit management.

- Coordinates playback queues, helper capacity, and recovery using Kurigram, PyTgCalls, FFmpeg, PostgreSQL, and Redis.
- Supports instance-scoped state, dedicated databases, and separate runtime directories.
- Includes automated regression tests and operational runbooks; live-service capacity and production availability are not independently validated.

### [computerpilot-mcp](https://github.com/dibbed/computerpilot-mcp)
Cross-platform Model Context Protocol (MCP) runtime for supervised computer use, developer automation, durable execution, and recovery-aware agent workflows.

- Exposes typed capabilities for filesystem editing, code intelligence and LSP, Git, testing, terminal/process execution, browser automation, durable jobs, workflows, and system inspection across Windows, Linux, and macOS, with native desktop and semantic UI Automation on Windows.
- Implements persistent job and workflow state, transactional mutation guards, crash/restart reconciliation, platform-specific process ownership, capability-gated backends, and verified Secure Tunnel runtime management with deterministic cross-platform release validation.

### [TenantRAG](https://github.com/dibbed/tenant-rag)
FastAPI retrieval framework designed around tenant-scoped authentication, data isolation, and semantic search.

- Separates vector storage and semantic caching by tenant, with authenticated request boundaries.
- Uses hashed API keys, request validation, and documented security constraints. Storage isolation is not presented as encryption at rest.

### [Psychology Atlas](https://github.com/dibbed/psychology-atlas)
Persian-first educational psychology platform with Django/DRF, Next.js, and sourced knowledge graphs.

- Organizes educational psychology content, Brain Atlas references, and assessment instrument metadata.
- Documents scientific provenance and licensing boundaries; it is not a diagnostic or clinical tool.

### [Smart Periodic Table](https://github.com/dibbed/smart-periodic-table-fullstack)
Interactive chemistry explorer built using React, Three.js, and a Node/Express backend.

- Covers 118 chemical elements with search, 3D visualization, and chemistry challenges.
- **[Live demo](https://dibbed.github.io/smart-periodic-table-fullstack/)** is a static GitHub Pages build; the Express/SQLite backend is part of the repository, not the hosted demo.

### [cli-orchestrator](https://github.com/dibbed/cli-orchestrator)
Dual-agent execution harness managing task delegation between an orchestrator model and an isolated worker subprocess.

- Isolates worker subshells in dedicated directories using subprocess stdin decoupling (`subprocess.DEVNULL`) and fenced JSON message contracts.
- Catches command timeouts, rate limits, and malformed outputs through mapped exit codes and regex stream inspection.

### [TTSKit-multi-engine-tts](https://github.com/dibbed/TTSKit-multi-engine-tts)
Asynchronous text-to-speech service and Telegram bot supporting multi-engine routing with first-class Persian text handling.

- Unifies Edge-TTS, Google TTS, and Piper-TTS behind an async interface with language-based engine routing and FFmpeg audio transcoding.
- Normalizes Persian text via diacritics inference and RTL formatting, serving requests through FastAPI endpoints and Telegram bot adapters backed by Redis caching.

### [iranconcert_scanner](https://github.com/dibbed/iranconcert_scanner)
Automated seat detection and reservation scanner for ticket checkout flows using Playwright.

- Analyzes venue seating layouts via injected DOM scripts to detect contiguous available seat blocks matching party-size requirements.
- Preserves authenticated browser session state and recovers from transient network failures through configurable retry loops.

## Production / Private Systems

### Knowledge Graph & Educational Content Engine
Relational backend powering structured domain knowledge graphs, comparative entities, and student study workflows.

- Modeled relational domain graphs in Django using composite indexing and integrity constraints preventing direct self-referential edges.
- Maintained database performance via PostgreSQL connection persistence (`CONN_MAX_AGE`), query budgets to eliminate N+1 regressions, and cached graph materialization.

### Proxy Infrastructure & Network Routing Automation
Configuration automation and management backends for multi-node proxy panels operating under restricted network environments.

- Built SingBox and Xray configuration pipelines generating dynamic routing rules, outbound protocol selections, and configuration distribution across nodes.
- Reconciled non-custodial TRC-20 payments via Tronpy using persisted transaction tracking and Redis duplicate-processing guards (`SET NX`).

### Telegram MTProto Automation & Multi-Session Worker Pools
Worker pools coordinating messaging and channel administration across concurrent MTProto client sessions.

- Managed concurrent Pyrogram and Telethon client sessions with per-account proxy routing and automated session lifecycle management.
- Dispatched background tasks through Redis priority queues, applying token-bucket rate limiting and adaptive backoff to handle Telegram `FloodWait` responses.

### Host Monitoring & Process Supervision Daemons
Background service watchdogs tracking host health and recovering failed application processes.

- Monitored CPU and memory saturation, open file descriptors, and socket availability using `psutil` polling loops.
- Handled threshold-based process recovery, diagnostic crash logging, and failure alerting to administrative Telegram channels.

## Other Projects

- [jobvision-auto-apply](https://github.com/dibbed/jobvision-auto-apply) — Headless Playwright automation pipeline for job application filtering with stored session state and Gemini API candidate matching.
- [nginx-ssl-auto](https://github.com/dibbed/nginx-ssl-auto) — Automated Nginx reverse proxy configuration and Let's Encrypt TLS certificate provisioning CLI.
- [redis-mongo-backup-tool](https://github.com/dibbed/redis-mongo-backup-tool) — Environment-driven CLI for pattern-based Redis keyspace exports and MongoDB database backups.
