# Ali Khalili

**Backend & Systems Automation Engineer**  
[Portfolio](https://dibbed.github.io/) · [Telegram](https://t.me/dibbed) · [Email](mailto:ali0.0kh1380@gmail.com) · [GitHub](https://github.com/dibbed)

Python developer focused on asynchronous backend services, MTProto automation, developer tooling, and retrieval systems. Current public projects include ComputerPilot MCP, TenantRAG, Psychology Atlas, published Python packages for speech synthesis and Telegram voice streaming, and an interactive chemistry explorer. I also study psychology, with an interest in the intersection of software and learning.

## Try a project

[Try actual project samples](https://dibbed.github.io/try/) · [Search all eleven project guides](https://dibbed.github.io/guides/)


| Interested in | Start here |
| --- | --- |
| Local AI computer use and automation | [ComputerPilot read-only demo](https://github.com/dibbed/computerpilot-mcp/blob/main/docs/examples/read-only-demo.md) |
| Persian and offline speech | [TTSKit installation and real audio sample](https://github.com/dibbed/TTSKit-multi-engine-tts#ttskit) |
| Multi-tenant document retrieval | [TenantRAG bilingual evaluation](https://github.com/dibbed/tenant-rag/blob/main/docs/reviews/tenant-rag-hardening/rag-evaluation-report.md) |
| Telegram voice-chat playback | [Voice Streamer package and prerequisites](https://github.com/dibbed/telegram-voice-streamer/blob/main/docs/PYPI.md) |
| Psychology learning software | [Psychology Atlas visual tour](https://github.com/dibbed/psychology-atlas#visual-tour) |
| Interactive chemistry | [Open the live periodic table](https://dibbed.github.io/smart-periodic-table-fullstack/) |
| Agent orchestration | [Run the offline CLI mock](https://github.com/dibbed/cli-orchestrator#try-the-offline-mock-first) |

Feedback about real installation and first-use problems is welcome through the relevant repository's Issues. See each project's license and limitations before reuse.

## Core Engineering Areas

**Backend & Async:** Python, asyncio, FastAPI, Django  
**Messaging & Telegram:** MTProto, Pyrogram, Telethon, Telegram Bot API  
**Databases & Caching:** PostgreSQL, Redis, MongoDB, SQLite  
**Agents & Automation:** Model Context Protocol (MCP), Playwright  
**Infrastructure & Systems:** Linux, systemd, Docker, Nginx  

## Featured Engineering Projects

### [Telegram Voice Streamer](https://github.com/dibbed/telegram-voice-streamer) · [PyPI](https://pypi.org/project/telegram-voice-streamer/)
Self-hosted Telegram audio and video streaming system with MTProto helper-account pools, group administration, and subscription-credit management.

- Orchestrates playback and recovery using Kurigram, PyTgCalls, and FFmpeg, with Redis-backed coordination and asynchronous PostgreSQL persistence.
- Isolates instances through dedicated databases, scoped Redis keys, separate runtime directories, and explicit distributed-lock ownership.
- Distributes a Python 3.11/3.12 application CLI through PyPI Trusted Publishing (initial alpha release 0.1.0), with CI validation of wheel installation, database migrations, and real Redis/PostgreSQL lock contention.

### [computerpilot-mcp](https://github.com/dibbed/computerpilot-mcp)
Local-first Model Context Protocol (MCP) runtime for computer use, software development, document operations, and durable automation.

- Exposes typed capabilities for filesystem editing, code intelligence and LSP, Git, testing, terminal/process execution, browser automation, document operations, durable jobs, workflows, and system inspection on supported Windows and Linux hosts, with native desktop and semantic UI Automation on Windows; macOS source execution is experimental.
- Implements persistent job and workflow state, transactional mutation guards, crash/restart reconciliation, platform-specific process ownership, capability-gated backends, and managed Secure Tunnel runtime support. [First-use example](https://github.com/dibbed/computerpilot-mcp/blob/main/docs/examples/read-only-demo.md) and [technical comparison](https://github.com/dibbed/computerpilot-mcp/blob/main/docs/COMPARISON.md) describe the practical workflow and trade-offs.

### [TenantRAG](https://github.com/dibbed/tenant-rag)
FastAPI retrieval framework designed around tenant-scoped authentication, data isolation, and semantic search.

- Separates vector storage and semantic caching by tenant, with authenticated request boundaries.
- Uses hashed API keys, request validation, and documented security constraints. Storage isolation is not presented as encryption at rest.
- Implements bilingual English/Persian BM25 and dense retrieval fusion, reranking, and tenant-scoped cache invalidation. The [offline evaluation report](https://github.com/dibbed/tenant-rag/blob/main/docs/reviews/tenant-rag-hardening/rag-evaluation-report.md) documents a versioned 160-query corpus (100 development, 60 held-out), deterministic scoring, and its limits; these are not live LLM quality claims.

### [Psychology Atlas](https://github.com/dibbed/psychology-atlas)
Persian-first educational psychology platform with Django/DRF, Next.js, and sourced knowledge graphs.

- Organizes educational psychology content, Brain Atlas references, and assessment instrument metadata.
- Documents scientific provenance and licensing boundaries; it is not a diagnostic or clinical tool.

### [Smart Periodic Table](https://github.com/dibbed/smart-periodic-table-fullstack)
Persian-first educational chemistry explorer built with React, Three.js, Express and SQLite.

- Covers 118 element records from one canonical dataset, with search, comparisons, practice quizzes and schematic 3D shell models.
- Uses conservative, simplified phase estimates and distinguishes unavailable and predicted data; see [scientific limitations and provenance](https://github.com/dibbed/smart-periodic-table-fullstack/blob/main/docs/DATA_AND_SCIENCE.md).
- **[Live demo](https://dibbed.github.io/smart-periodic-table-fullstack/)** runs statically on GitHub Pages; the same React UI can use the Express/SQLite API locally. [CI and browser tests](https://github.com/dibbed/smart-periodic-table-fullstack/actions/workflows/ci.yml) check both runtimes, including mobile interaction.

### [cli-orchestrator](https://github.com/dibbed/cli-orchestrator)
Dual-agent execution harness managing task delegation between an orchestrator and a separate worker subprocess.

- Uses separate worker directories, bounded output capture and structured JSON contracts; subprocess separation is not a security sandbox.
- Handles timeouts, nonzero exits, rate limits and malformed outputs, with best-effort process-tree cleanup. [Offline CI](https://github.com/dibbed/cli-orchestrator/actions/workflows/ci.yml) verifies mock workflows on Windows and Linux.

### [TTSKit](https://github.com/dibbed/TTSKit-multi-engine-tts) · [PyPI](https://pypi.org/project/ttskit-multi-engine/)

Published Python text-to-speech SDK and CLI with Edge TTS, gTTS, and offline Piper voices, focused on Persian speech. Install with `pip install ttskit-multi-engine`.

- Optional FastAPI, Telegram adapters, Redis and audio-processing extras; pinned local voice downloads with SHA-256 verification.
- Configurable API authentication, engine-aware fallback, and process-safe disk-cache transactions; verified Python 3.11/3.12 CI, Docker and package publication.
- [Persian CPU benchmark and audio samples](https://github.com/dibbed/TTSKit-multi-engine-tts/blob/main/docs/benchmark-persian.md) and [public releases](https://github.com/dibbed/TTSKit-multi-engine-tts/releases). Benchmark results are environment-specific, not production throughput claims.

### [iranconcert_scanner](https://github.com/dibbed/iranconcert_scanner)
Playwright-based seating-map inspection project with guarded browser lifecycle and manual order submission by default.

- Analyzes venue seating layouts via injected DOM scripts to detect contiguous available seat blocks matching party-size requirements.
- Validates local configuration, bounds selection actions, prevents duplicate clicks and closes partially initialized browser resources. [Regression tests](https://github.com/dibbed/iranconcert_scanner/actions/workflows/ci.yml) use offline fixtures, not live ticket purchases.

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

- [jobvision-auto-apply](https://github.com/dibbed/jobvision-auto-apply) — Playwright listing filters with atomic local state, optional Gemini matching and preview-only default; live attempts require explicit confirmation and pending-state review.
- [nginx-ssl-auto](https://github.com/dibbed/nginx-ssl-auto) — Nginx reverse proxy and Certbot provisioning CLI with configuration validation, staged writes, previous-state rollback and offline regression tests.
- [redis-mongo-backup-tool](https://github.com/dibbed/redis-mongo-backup-tool) — Streaming binary-safe Redis backups with integrity checks and absolute expiry, plus staged MongoDB archives and explicit legacy restore support.
