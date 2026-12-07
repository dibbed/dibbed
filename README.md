# Ali Khalili

**Python Backend & Automation Developer · AI Tooling · Psychology Student**

[Portfolio](https://dibbed.github.io/) · [Telegram](https://t.me/dibbed) · [Email](mailto:ali0.0kh1380@gmail.com) · [GitHub](https://github.com/dibbed)

I build asynchronous backend services, local-first AI automation tools and developer infrastructure. My work spans Model Context Protocol (MCP), retrieval systems, Telegram applications and educational software. Alongside software engineering, I study psychology and develop reproducible computational research on reaction-time measurement.

[Explore the portfolio](https://dibbed.github.io/) · [Try real project samples](https://dibbed.github.io/try/) · [Search project guides](https://dibbed.github.io/guides/)

## Featured engineering

| Project | What it does | Start with |
| --- | --- | --- |
| [ComputerPilot MCP](https://github.com/dibbed/computerpilot-mcp) | Local-first MCP runtime for computer use, development and automation: files, code, terminal, browser, native Windows desktop, documents, durable jobs and recovery. Windows/Linux release targets; macOS source execution is experimental. Python 3.11+ PyPI distribution candidate verified on Windows (actual stdio read and durable job); public upload pending. | [Wheel verification](https://github.com/dibbed/computerpilot-mcp/blob/1d7e6996129d2943bdc6cb87a3852eef81ba1d19/docs/security/evidence/2026-12-07/pypi-wheel-windows.json) · [Read-only HTTP demo](https://github.com/dibbed/computerpilot-mcp/blob/main/docs/examples/read-only-demo.md) · [Technical comparison](https://github.com/dibbed/computerpilot-mcp/blob/main/docs/COMPARISON.md) · [Releases](https://github.com/dibbed/computerpilot-mcp/releases) |
| [TenantRAG](https://github.com/dibbed/tenant-rag) | Multi-tenant FastAPI retrieval with PostgreSQL 17 forced RLS, partitioned vector stores and semantic caches, salted scrypt API keys, English/Persian BM25 and dense retrieval, offline evaluation, and packaging hardening (published v1.0.0; independent review pending). | [Onboarding](https://github.com/dibbed/tenant-rag/blob/main/docs/ONBOARDING.md) · [Two-tenant demo](https://github.com/dibbed/tenant-rag/blob/main/examples/two_tenant_demo.py) · [RLS case study](https://github.com/dibbed/tenant-rag/blob/main/docs/architecture/tenant-partitioning-rls-case-study.md) · [Evaluation](https://github.com/dibbed/tenant-rag/blob/6ca0099601ba5cabd6c58e8a20a5bf781c0c2d84/docs/reviews/tenant-rag-hardening/rag-evaluation-report.md) · [Verification](https://github.com/dibbed/tenant-rag/actions/runs/47861597937) · [PyPI](https://pypi.org/project/tenant-rag/1.0.0/) · [Release](https://github.com/dibbed/tenant-rag/releases/tag/v1.0.0) |
| [TTSKit](https://github.com/dibbed/TTSKit-multi-engine-tts) | Published Python speech synthesis SDK and CLI for Edge TTS, gTTS and offline Piper, with Persian voices and optional HTTP/Telegram integrations. | [PyPI](https://pypi.org/project/ttskit-multi-engine/) · [Listen to real audio](https://dibbed.github.io/try/#speech) · [Piper setup](https://github.com/dibbed/TTSKit-multi-engine-tts/blob/main/docs/piper_setup.md) |
| [Telegram Voice Streamer](https://github.com/dibbed/telegram-voice-streamer) | Self-hosted voice-chat audio/video application with MTProto helper pools, transactional playback queues, group management, PostgreSQL and Redis. Published alpha package; CI verifies isolated worker restart and database backup/restore. | [PyPI](https://pypi.org/project/telegram-voice-streamer/) · [Prerequisites](https://github.com/dibbed/telegram-voice-streamer/blob/main/docs/PYPI.md) |
| [Rahvane](https://github.com/dibbed/rahvane) | Alpha routing and travel-time evaluation backend using Valhalla, with Persian web and Android planners, route comparison and opt-in trip timing. External-provider clearance and comparative accuracy remain unestablished. | [Source and setup](https://github.com/dibbed/rahvane#readme) · [Local benchmark](https://github.com/dibbed/rahvane/blob/main/docs/routing-benchmark.md) |

## Educational software

| Project | What it does | Explore |
| --- | --- | --- |
| [Psychology Atlas](https://github.com/dibbed/psychology-atlas) | Persian-first educational platform using Django/DRF and Next.js, with knowledge graphs, neuroscience references, spaced repetition and governed scientific content. Not a clinical or diagnostic tool; repository access does not grant an open-source code license. | [Visual tour](https://github.com/dibbed/psychology-atlas#visual-tour) |
| [Smart Periodic Table](https://github.com/dibbed/smart-periodic-table-fullstack) | Interactive Persian chemistry explorer: 118 elements, schematic 3D shell models, comparisons, practice quizzes and simplified phase estimates. React/Three.js with optional Express/SQLite backend. | [Live demo](https://dibbed.github.io/smart-periodic-table-fullstack/) · [Scientific scope](https://github.com/dibbed/smart-periodic-table-fullstack/blob/main/docs/DATA_AND_SCIENCE.md) |

## Psychology & reproducible research

I am interested in how cognitive-task scoring decisions affect individual-level measurement and how response sequences can be analyzed without overinterpreting behavioral patterns. The public repositories below expose computational methods, software or aggregate findings. They are exploratory, not peer-reviewed publications or validated diagnostic tools.

| Public research repository | Focus |
| --- | --- |
| [RT Retest Transfer](https://github.com/dibbed/rt-retest-transfer-research) | Paired Stroop/Flanker analyses of whether reaction-time trimming improves test-retest agreement. Includes exploratory protocols, aggregate results and reproducibility checks. The reported intervals do not establish a general trimming advantage. |
| [ADHD reaction-time clustering — analysis](https://github.com/dibbed/adhd-rt-clustering-public) | Reproducible two-cohort secondary analysis of adjacency among relatively slow correct responses, accounting for task context and response frequency. Neither reported group contrast establishes greater clustering in ADHD. |
| [ADHD reaction-time clustering — software](https://github.com/dibbed/adhd-rt-clustering-code) | MIT-licensed original Python research utility and synthetic examples for the context-conditioned adjacency statistic; software-only release, distinct from the analysis snapshot. |

See the individual repositories for source dataset attribution, licensing scope, methods, uncertainty and reproducibility instructions. Scientific interpretation, institutional ethics and independent human review are separate from computational verification.

## Practical automation & infrastructure

| Project | Purpose |
| --- | --- |
| [CLI Orchestrator](https://github.com/dibbed/cli-orchestrator) | Coordinates two coding CLIs through structured JSON contracts, bounded subprocess output, rate-limit stops and an offline mock. |
| [Nginx SSL Auto](https://github.com/dibbed/nginx-ssl-auto) | Nginx reverse-proxy and Certbot configuration CLI with staged writes, validation and previous-state rollback. |
| [Redis & Mongo Backup Tool](https://github.com/dibbed/redis-mongo-backup-tool) | Streaming binary-safe Redis exports with absolute expiry and checksums, staged MongoDB archives and explicit legacy restore. Restore is not transactional. |
| [JobVision Auto Apply](https://github.com/dibbed/jobvision-auto-apply) | Preview-first listing review with Playwright, optional Gemini matching and atomic local records. Live submission requires explicit action and reconciliation. |
| [IranConcert Scanner](https://github.com/dibbed/iranconcert_scanner) | Educational Playwright seating-map inspection and browser lifecycle management. Manual order submission by default; tests use offline fixtures. |

## Technical toolkit

| Area | Technologies and engineering focus |
| --- | --- |
| Backend & async | Python, asyncio, FastAPI, Django, REST APIs |
| Databases & coordination | PostgreSQL, Redis, MongoDB, SQLite, SQLAlchemy, Alembic |
| AI & automation | MCP, Playwright, retrieval pipelines, vector search, code intelligence, process supervision |
| Messaging & media | Telegram Bot API, MTProto, aiogram, Pyrogram, Telethon, FFmpeg |
| Interfaces & infrastructure | React, TypeScript, Next.js, Linux, Windows, Docker, Nginx, GitHub Actions |
| Research & measurement | Secondary-data analysis, reaction-time tasks, reproducible workflows, reliability estimation |

My private and client work also includes asynchronous Telegram services, operational backends, migration tooling and service automation. Those repositories and customer information are not published here.

## Education

- Bachelor's studies in Psychology (in progress)
- Associate Degree in Computer Studies

## Explore, verify, contribute

- [Public engineering case studies](https://dibbed.github.io/)
- [Searchable project guides](https://dibbed.github.io/guides/) and [sample gallery](https://dibbed.github.io/try/)
- [All public repositories](https://github.com/dibbed?tab=repositories)

Project-specific README files, source-linked tests, release artifacts and CI runs are the evidence for capabilities; automated checks are not independent certification. Published packages and source versions may differ. Bug reports and first-use feedback are welcome where applicable; check each repository's license before reusing its code or content.
