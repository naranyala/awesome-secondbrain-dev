# Awesome Second Brain for Developers

<p align="center">
  <strong>A curated map of tools, patterns, and ideas for building a developer second brain.</strong><br />
  <sub>Capture the <em>what</em>, preserve the <em>why</em>, and make useful context available to both humans and agents.</sub>
</p>

<p align="center">
  <a href="#choose-your-starting-point">Choose a starting point</a> ·
  <a href="#reference-architecture">Reference architecture</a> ·
  <a href="#build-your-own">Build your own</a> ·
  <a href="#contributing">Contribute</a>
</p>

<p align="center">
  <a href="https://github.com/sindresorhus/awesome"><img src="https://awesome.re/badge.svg" alt="Awesome" /></a>
  <a href="https://creativecommons.org/publicdomain/zero/1.0/"><img src="https://img.shields.io/badge/license-CC0%201.0-lightgrey.svg" alt="CC0 1.0" /></a>
</p>

Your second brain is the layer between your work and your future self: decisions, architecture, codebase context, research, snippets, retrospectives, and lessons learned. For developers, it should be searchable, linkable, versionable, and easy for an AI agent to read without turning every session into a giant context dump.

This list focuses on open-source, local-first, and developer-oriented projects. A few established proprietary platforms are included when they are central to the ecosystem. The catalog is organized in two layers: ready-to-use systems, and the libraries that help you build one.

## Contents

- [Choose your starting point](#choose-your-starting-point)
- [Reference architecture](#reference-architecture)
- [Ready-to-use systems](#ready-to-use-systems)
- [Web capture, extraction, and archiving](#web-capture-extraction-and-archiving)
- [Developer building blocks](#developer-building-blocks)
- [Rich media processing and multimodal extraction](#rich-media-processing-and-multimodal-extraction)
- [Full-text search](#full-text-search)
- [Systems programming and code intelligence](#systems-programming-and-code-intelligence)
- [Concepts and inspiration](#concepts-and-inspiration)
- [Build your own](#build-your-own)
- [Evaluate a project](#evaluate-a-project)
- [Contributing](#contributing)

## Choose your starting point

There is no single best second brain. Start with the shape of the problem you actually have.

| If you want to… | Start with… | Why it fits |
| --- | --- | --- |
| Keep everything readable and Git-friendly | [Granite](https://github.com/The-Vibe-Company/Granite), [Link](https://github.com/gowtham0992/link), [Napkin](https://github.com/Michaelliv/napkin), [GitNodes](https://github.com/AndreaBozzo/gitnodes) | Plain Markdown remains the source of truth |
| Give coding agents durable memory | [GroundMemory](https://github.com/huss-mo/GroundMemory), [Lumen](https://github.com/Sardor-M/Lumen), [MemoryWiki](https://github.com/MemoryWiki/MemoryWiki), [mnemos](https://github.com/arhuman/mnemos) | Designed around continuity across sessions |
| Remember why a team made a decision | [Second Brain](https://github.com/thangaram611/second-brain), [loredex](https://github.com/ahmedtawfeeq1/loredex), [knowledge-worker](https://github.com/rahulmranga/knowledge-worker) | Captures engineering context, handoffs, and decisions |
| Turn an Obsidian vault into an agent API | [engraph](https://github.com/devwhodevs/engraph), [Cortex](https://github.com/Gustav-Proxi/cortex), [HomeKB](https://github.com/do-md/homekb), [Basic Memory](https://github.com/basicmachines-co/basic-memory) | Adds search, graph context, and agent access to existing notes |
| Explore connected ideas visually | [Stoa](https://github.com/stoa-wiki/stoa), [Memory Map](https://github.com/michaelkeating/memory-map), [Project Nexus](https://github.com/MAX-786/project-nexus), [4DPocket](https://github.com/onllm-dev/4DPocket) | Emphasizes entities, relationships, and discovery |
| Build a multi-client product | [AgentVault](https://github.com/dporkka/agentvault), [HomeKB](https://github.com/do-md/homekb) | Shares one knowledge model across desktop, web, mobile, or browser clients |
| Build a stateful agent application | [Letta](https://github.com/letta-ai/letta), [LangGraph](https://github.com/langchain-ai/langgraph), [Graphiti](https://github.com/getzep/graphiti) | Provides primitives for memory, tools, workflows, and evolving context |
| Build a self-hosted RAG knowledge base | [Quivr](https://github.com/QuivrHQ/quivr), [second-brain-mcp](https://github.com/ddmanyes/second-brain-mcp), [rag-knowledge-base](https://github.com/yohasacura/rag-knowledge-base) | Ingests files, retrieves grounded context, and exposes a usable app or MCP surface |
| Build a web-to-Markdown capture pipeline | [Crawl4AI](https://github.com/unclecode/crawl4ai), [getdocs](https://github.com/jonbakerfish/getdocs), [ArchiveBox](https://github.com/ArchiveBox/ArchiveBox), [Readability.js](https://github.com/mozilla/readability) | Turns live pages into clean, durable inputs while preserving URLs and provenance |
| Index source code at systems speed | [tree-sitter](https://github.com/tree-sitter/tree-sitter), [SCIP](https://github.com/scip-code/scip), [Tantivy](https://github.com/quickwit-oss/tantivy), [codemogger](https://github.com/glommer/codemogger) | Combines syntax-aware chunks, code relationships, and fast local lexical retrieval |
| Choose a lexical search engine | [SQLite FTS5](https://sqlite.org/fts5.html), [Tantivy](https://github.com/quickwit-oss/tantivy), [Bleve](https://github.com/blevesearch/bleve), [Meilisearch](https://github.com/meilisearch/meilisearch) | Start with exact, explainable retrieval before adding semantic or graph search |
| Make media searchable | [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg](https://github.com/FFmpeg/FFmpeg), [Whisper](https://github.com/openai/whisper), [Tesseract](https://github.com/tesseract-ocr/tesseract) | Preserve the original asset while deriving transcripts, OCR, thumbnails, metadata, and timestamps |

## Reference architecture

```text
                 capture                         retrieve
  ┌──────────────┐      ┌──────────────────┐      ┌───────────────┐
  │ git, editor, │      │ canonical store  │      │ CLI / MCP /   │
  │ browser, chat├─────►│ Markdown + Git  ├─────►│ API / search  │
  │ and meetings │      │ notes + metadata │      │ and agents    │
  └──────────────┘      └────────┬─────────┘      └───────┬───────┘
                                  │                       │
                          ┌───────▼────────┐      ┌───────▼───────┐
                          │ indexes         │      │ quality loop  │
                          │ FTS + vectors + │      │ provenance,   │
                          │ graph + time   │      │ review, decay │
                          └────────────────┘      └───────────────┘
```

The durable design principle is separation of concerns:

1. **Capture** cheaply, from the places work already happens.
2. **Store** in a format a person can inspect, edit, diff, export, and back up.
3. **Index** for the questions you ask: lexical, semantic, graph, and temporal.
4. **Retrieve** small, cited context through a CLI, API, or agent protocol.
5. **Review** writes, stale facts, contradictions, duplicates, and sensitive data.

## Ready-to-use systems

Products and complete workflows you can adopt, run, or study as an implementation reference.

### Local-first knowledge bases and note apps

Foundational tools where notes, links, and files are the durable source of truth.

- [**Obsidian**](https://obsidian.md/) — A popular local Markdown knowledge base with backlinks, graph views, plugins, and a large developer community.
- [**Logseq**](https://github.com/logseq/logseq) — An outline-first, local-first, open-source knowledge base built around linked references and daily notes.
- [**SilverBullet**](https://github.com/silverbulletmd/silverbullet) — A private, self-hosted, programmable Markdown knowledge base with bidirectional links, queries, templates, and Lua scripting.
- [**TriliumNext**](https://github.com/TriliumNext/Trilium) — A self-hosted personal knowledge base with nested notes, full-text search, code notes, scripting, revisions, synchronization, and an API.
- [**Memos**](https://github.com/usememos/memos) — A lightweight, self-hosted, Markdown-native quick-capture system with a single-binary deployment and API integrations.
- [**ReMynd**](https://remyndai.com/) — A macOS desktop app that gives your computer local photographic memory for you and your AI agents, with local transcription and MCP support.

### Desktop, web, and publishing surfaces

User interfaces and publishing tools for browsing, editing, visualizing, or sharing a knowledge base.

- [**Grimoire**](https://github.com/sriinnu/grimoire) — A local-first Tauri Markdown vault with backlinks, graph views, Git-backed history, and AI surfaces for coding agents.
- [**Folium**](https://github.com/XC-Xinze/Folium) — A local-first card workspace inspired by Luhmann-style indexes, with bidirectional links, graph exploration, tags, and canvases.
- [**Lokl**](https://github.com/bc1qwerty/lokl) — An offline-first browser knowledge base using the File System Access API, wikilinks, graph views, daily notes, and a PWA.
- [**NeverWrite**](https://github.com/jsgrrchg/NeverWrite) — An agentic Markdown workspace combining an editor, knowledge navigation, agent sessions, and explicit change review.
- [**Reor**](https://github.com/reorproject/reor) — A private, local AI knowledge-management app with Markdown notes and local semantic search.
- [**piki**](https://github.com/roblillack/piki) — A simple personal wiki in Rust with a desktop editor, CLI, local-first storage, and sharing.
- [**Quartz**](https://github.com/jackyzha0/quartz) — A static-site toolkit for publishing a Markdown or Obsidian vault as a searchable digital garden.

### Agent memory and coding context

Systems that persist context across agent sessions, projects, or tools.

#### Vaults, bridges, and knowledge workspaces

- [**Basic Memory**](https://github.com/basicmachines-co/basic-memory) — A Markdown knowledge base with semantic linking and MCP support for AI assistants.
- [**Cortex**](https://github.com/Gustav-Proxi/cortex) — A local-first MCP server and desktop client for searching and managing an Obsidian vault.
- [**HomeKB**](https://github.com/do-md/homekb) — A local-first Markdown knowledge base with a Rust engine, SQLite vector index, MCP server, desktop app, and browser UI.
- [**engraph**](https://github.com/devwhodevs/engraph) — Vault intelligence for agents with hybrid search, graph context, reranking, temporal retrieval, MCP, and HTTP interfaces.
- [**Link**](https://github.com/gowtham0992/link) — A `raw/ → wiki/ → memory` workflow that turns sources into inspectable Markdown and reviewable agent memory.
- [**Napkin**](https://github.com/Michaelliv/napkin) — A local-first, file-based, progressively disclosed knowledge system with domain-specific templates.
- [**Granite**](https://github.com/The-Vibe-Company/Granite) — A local-first knowledge compiler built around plain Markdown, SQLite FTS5, typed contracts, and deterministic retrieval.
- [**obsidian-mcp-server**](https://github.com/t-rhex/obsidian-mcp-server) — Direct filesystem access to an Obsidian vault through MCP, with Git sync, wikilinks, and frontmatter support.
- [**GitNodes**](https://github.com/AndreaBozzo/gitnodes) — Turns a GitHub repository of Markdown notes into an editable wiki and visual knowledge graph; Git remains the source of truth.
- [**claude-obsidian**](https://github.com/AgriciDaniel/claude-obsidian) — A self-organizing Obsidian + Claude Code second brain that turns sources into linked Markdown knowledge.
- [**myPKA**](https://github.com/myICOR/myPKA) — An AI-powered personal knowledge assistant operating over a plain-Markdown folder with multiple specialist workflows.
- [**AgentVault**](https://github.com/dporkka/agentvault) — A local-first knowledge OS for notes, decisions, research, tasks, and agent-readable context across multiple clients.
- [**loredex**](https://github.com/ahmedtawfeeq1/loredex) — A control system for coding-agent teamwork, research, decisions, handoffs, and cross-project context.
- [**Second Brain**](https://github.com/thangaram611/second-brain) — Shared engineering memory connecting code, Git history, pull requests, documentation, and AI conversations.
- [**Personal OS + Wiki**](https://github.com/lawyer112/personal-os-wiki) — A local-first agent workbench with task claiming, evidence submission, reviews, and a Markdown wiki.
- [**dewey**](https://github.com/unbound-force/dewey) — A knowledge graph MCP server for Logseq and Obsidian with navigation, search, writing, decisions, flashcards, and semantic retrieval.

#### Agent memory platforms

- [**GroundMemory**](https://github.com/huss-mo/GroundMemory) — Local-first, MCP-native memory with structured tiers for facts, profiles, instructions, daily logs, and relationships.
- [**Letta**](https://github.com/letta-ai/letta) — An open platform for stateful agents with memory, tools, and continual improvement.
- [**Open Brain**](https://github.com/beyond-meet/OpenBrain) — An infrastructure layer for personal or team knowledge with a database, AI gateway, chat entry points, and community recipes.
- [**Loci**](https://github.com/loci-knowledge/loci) — Project-scoped memory for research and ideas with aspect tagging, concept edges, and background classification.
- [**Open Second Brain**](https://github.com/itechmeat/open-second-brain) — An Obsidian-native memory layer for Hermes Agent with review loops and adapters for coding agents.
- [**Remember.md**](https://github.com/remember-md/remember) — An AI-powered second brain with structured people, projects, decisions, tasks, and journal pages connected by wikilinks.
- [**Cognee**](https://github.com/topoteretes/cognee) — An open-source AI memory platform that ingests data into a self-hosted knowledge graph for persistent, feedback-aware agent memory.
- [**Mem0**](https://github.com/mem0ai/mem0) — A production-oriented memory layer for AI agents with SDK, API, CLI, and integrations for long-term memory.
- [**local-memory-mcp**](https://github.com/studiomeyer-io/local-memory-mcp) — A local SQLite and knowledge-graph memory server for MCP clients with hybrid retrieval, bi-temporal queries, and contradiction detection.
- [**MARM Memory**](https://github.com/Lyellr88/marm-memory) — A local memory layer that combines session history, codebase indexing, and concept graphs for coding agents.

#### Coding-agent memory

- [**Lumen**](https://github.com/Sardor-M/Lumen) — A local-first persistent brain for coding agents with a SQLite knowledge graph and replayable trajectories.
- [**brain**](https://github.com/JimmyMcBride/brain) — A local-first memory, context, retrieval, and workflow layer for coding agents with Markdown project memory.
- [**Ultan**](https://github.com/nickroci/ultan) — Neuroscience-inspired agentic memory for Claude Code with ambient priming, deliberate recall, and Markdown storage.
- [**agentmemory**](https://github.com/kunalkaiser/agentmemory) — A multi-strategy memory system combining lexical, vector, and graph retrieval with consolidation and provenance.
- [**agent-memory-engine**](https://github.com/uudam42/agent-memory-engine) — A local-first MCP server with evidence-backed memory trees and multi-granularity retrieval.
- [**global-agent-memory**](https://github.com/ozankasikci/global-agent-memory) — Project-aware memory with Markdown canonical storage, an Obsidian vault, review dashboard, and hybrid retrieval.
- [**agentcairn**](https://github.com/ccf/agentcairn) — Cross-project memory for coding agents with an Obsidian canonical vault and replaceable retrieval cache.
- [**agentkeep**](https://github.com/victorv2i/agentkeep) — An Obsidian-compatible Markdown vault for agent memory with content-addressed writes and graph exploration.
- [**MemoryWiki**](https://github.com/MemoryWiki/MemoryWiki) — Markdown-native project memory with provenance, conflict history, explicit write gates, and read-first CLI/MCP retrieval.
- [**agent-memory**](https://github.com/xChuCx/agent-memory) — Searchable project memory with Markdown as the source of truth, safe structured updates, and MCP access.
- [**AdvWiki**](https://github.com/dfalci/mcp-advwiki) — Local project memory for coding agents with Markdown storage, full-text search, and optional semantic retrieval.
- [**mnemos**](https://github.com/arhuman/mnemos) — A local Go MCP memory server indexing Markdown and OKF knowledge bases with file-and-section citations.
- [**mcp-memory**](https://github.com/corporatepiyush/mcp-memory) — A Rust MCP server combining persistent entity memory, code intelligence, graph traversal, and hybrid search in SQLite.
- [**codebase-memory-mcp**](https://github.com/DeusData/codebase-memory-mcp) — A structural code-intelligence MCP server indexing repositories into a persistent knowledge graph.
- [**rag-knowledge-base**](https://github.com/yohasacura/rag-knowledge-base) — An offline RAG storage and MCP server for local document collections, with optional OCR, web UI, APIs, and export/import.

#### Engineering knowledge systems

- [**GZOO Cortex**](https://github.com/gzoonet/cortex) — A local-first developer knowledge graph that watches files, extracts entities and relationships, and supports cross-project queries.
- [**dnomia-knowledge**](https://github.com/ceaksan/dnomia-knowledge) — A local knowledge engine for codebases with hybrid search, graph analysis, interaction tracking, and confidence-aware lifecycle management.
- [**knowledge-worker**](https://github.com/rahulmranga/knowledge-worker) — A local-first personal knowledge graph for carrying context across AI sessions with provenance-backed claims and review before merge.
- [**secondbrain-db**](https://github.com/sergio-bershadsky/secondbrain-db) — A file-backed knowledge-base ORM with typed YAML schemas, virtual fields, integrity signing, and a knowledge graph.

### LLM-powered wikis and knowledge compilers

Tools that use models to compile sources into living, queryable wikis, inspired by [Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

- [**openwiki**](https://github.com/langchain-ai/openwiki) — A self-maintaining wiki for codebases or personal knowledge with connectors and a visualizer.
- [**Quivr**](https://github.com/QuivrHQ/quivr) — A customizable RAG engine and “second brain” foundation that accepts many file types, supports multiple LLMs and vector stores, and can be embedded through `quivr-core`.
- [**second-brain-mcp**](https://github.com/ddmanyes/second-brain-mcp) — A self-maintaining Markdown knowledge base that ingests papers and notes, auto-links related content, and exposes memory through MCP.
- [**MeMex Zero-RAG**](https://github.com/JPeetz/MeMex-Zero-RAG) — A Markdown-and-Git knowledge base with MCP, multi-agent support, graph visualization, and a deliberate no-embeddings/no-vector-database approach.
- [**LLM Wiki MCP**](https://github.com/Electro-resonance/LLM-WIKI-MCP) — A local-first Markdown wiki with CLI and MCP workflows for ingestion, retrieval, context packs, graph export, linting, and repair.
- [**nanowiki**](https://github.com/ievertan00/nanowiki) — A local knowledge compiler with CLI, agent skills, automatic Maps of Content, and Obsidian-native output.
- [**llm-wiki**](https://github.com/patrick204nqh/llm-wiki) — An LLM-powered personal wiki CLI with ingestion, automatic linking, multi-step retrieval, and wiki linting.
- [**llmwiki-cli**](https://github.com/doum1004/llmwiki-cli) — A CLI for agents to build and maintain multiple personal knowledge bases with graph visualization.
- [**my-wiki**](https://github.com/NimaChu/my-wiki) — A local Markdown knowledge base with agent-native capture, evidence-based pages, and an optional graph dashboard.
- [**Knowledge Factory**](https://github.com/Brunimir/Knowledge-Factory) — An agentic PKM system organized around capture, processing, interconnection, retention, and production, with Anki integration.
- [**Stoa**](https://github.com/stoa-wiki/stoa) — A cited wiki and knowledge graph with entity-and-claim modeling, hybrid retrieval, and project-aware context.

### Knowledge graphs and MCP products

Systems that make relationships, provenance, and agent access first-class.

#### Knowledge graph products

- [**Memory Map**](https://github.com/michaelkeating/memory-map) — A chat-first personal knowledge graph with wikilink, semantic, and provenance relationships.
- [**Project Nexus**](https://github.com/MAX-786/project-nexus) — A privacy-oriented knowledge tracker combining web capture, summaries, entity extraction, graph exploration, and spaced repetition.
- [**Graphiti**](https://github.com/getzep/graphiti) — An open-source framework for temporal knowledge graphs that represent changing facts and agent memory.
- [**4DPocket**](https://github.com/onllm-dev/4DPocket) — A self-hosted AI knowledge base with multi-source capture, entity graphs, hybrid search, and MCP.
- [**Memex**](https://github.com/jagdeepvirdi/memex) — A self-hosted Personal Knowledge OS for notes, links, voice memos, books, and other personal data.
- [**KnoArbor**](https://github.com/pxcg/knoarbor) — A local-first system for compiling documents and conversations into traceable knowledge with entity extraction and concept graphs.
- [**memoryweb**](https://github.com/corbym/memoryweb) — A graph-first MCP server where concepts are nodes and typed narrative edges preserve the “because” behind a connection.
- [**Microsoft GraphRAG**](https://github.com/microsoft/graphrag) — A modular graph-based RAG pipeline and research reference. Its maintainers currently describe it as largely in maintenance mode.

#### MCP knowledge servers

- [**docgraph**](https://github.com/carrilloapps/docgraph) — A documentation knowledge-graph MCP server combining local files and external project sources in a SQLite hybrid index.
- [**spandrel**](https://github.com/trevorfox/spandrel) — Compiles Markdown file trees into navigable, queryable knowledge graphs over MCP with access policies and a browser viewer.
- [**vault-graph-mcp**](https://github.com/ReneRichartz/vault-graph-mcp) — Exposes a Markdown vault as a traversable graph by parsing wikilinks, Markdown links, and semantic edges.
- [**knowledge-mcp**](https://github.com/cristinecula/knowledge-mcp) — A shared agent knowledge system with memory decay, associative linking, revalidation, graph visualization, and Git-based sync.
- [**MegaMemory**](https://github.com/khoantd/MegaMemory) — A persistent project knowledge graph MCP server with semantic search, concept linking, and code extraction.
- [**stancsz/second-brain**](https://github.com/stancsz/second-brain) — A standalone, local SQLite-backed MCP server and Claude Code skill with Markdown storage.

### Web capture, extraction, and archiving

The web is a valuable but unstable source. Capture the readable content, original URL, retrieval time, and—when it matters—the raw snapshot.

- [**Crawl4AI**](https://github.com/unclecode/crawl4ai) — An LLM-friendly crawler and scraper that handles dynamic pages and produces clean Markdown, links, citations, and structured extraction results.
- [**getdocs**](https://github.com/jonbakerfish/getdocs) — Crawls documentation sites into local Markdown for coding agents and RAG, with source-first repository cloning for projects that publish their docs in Git.
- [**Clusy Crawler**](https://github.com/clusy-io/clusy-crawler) — A bounded, self-hosted URL-to-clean-Markdown extractor with Rust/Python support, conditional Chromium, PDF handling, and provenance-oriented output.
- [**yt-dlp**](https://github.com/yt-dlp/yt-dlp) — A feature-rich command-line downloader for web-hosted audio and video, useful for capturing permitted media together with stable filenames and source metadata.
- [**ArchiveBox**](https://github.com/ArchiveBox/ArchiveBox) — A self-hosted web archive that preserves URLs, browser history, HTML, JavaScript, PDFs, media, and other snapshot formats for long-term reference.
- [**Readability.js**](https://github.com/mozilla/readability) — The content-extraction library behind Firefox Reader View; useful as a focused article-cleaning stage before chunking and indexing.
- [**Memos Web Clipper**](https://github.com/usememos/web-clipper) — A browser extension that clips pages, selections, and images as Markdown directly into a self-hosted Memos instance.

### Capture and research

Inputs and workflows that help a second brain grow without relying on manual copy-paste.

- [**Screenpipe**](https://github.com/screenpipe/screenpipe) — Local-first ambient screen and audio capture for supplying context to agents; define privacy boundaries carefully.
- [**Zotero**](https://www.zotero.org/) — A mature reference manager for collecting, annotating, and organizing research sources.
- [**Quartz**](https://github.com/jackyzha0/quartz) — Publish selected notes as a searchable digital garden without changing the Markdown source.
- [**Docling**](https://github.com/docling-project/docling) — Normalize PDFs, Office files, HTML, images, audio, and other formats into Markdown or structured JSON for downstream knowledge workflows.

## Developer building blocks

General-purpose libraries for implementing the capture, memory, retrieval, and agent layers.

### Agent state, memory, and orchestration

| Library | Why it belongs here |
| --- | --- |
| [**LangGraph**](https://github.com/langchain-ai/langgraph) | Stateful agent workflows with durable execution, human-in-the-loop control, and short- and long-term memory patterns |
| [**LangMem**](https://github.com/langchain-ai/langmem) | Primitives for extracting, consolidating, searching, and updating long-term agent memory; integrates with LangGraph stores |
| [**LlamaIndex**](https://github.com/run-llama/llama_index) | Connectors, structured extraction, indexes, graphs, retrievers, and document-agent workflows |
| [**Haystack**](https://github.com/deepset-ai/haystack) | Modular pipelines with explicit control over retrieval, routing, memory, generation, and agent tools |

### Document and graph extraction

| Library | Why it belongs here |
| --- | --- |
| [**Docling**](https://github.com/docling-project/docling) | Converts diverse documents into a unified representation for Markdown, JSON, and RAG pipelines |
| [**Docling-Graph**](https://github.com/docling-project/docling-graph) | Turns documents into validated structured objects and explicit semantic knowledge graphs |
| [**Unstructured**](https://github.com/Unstructured-IO/unstructured) | Partitions complex documents and media into structured elements, with PDF/image strategies, OCR hooks, metadata, and downstream chunking support |
| [**Neo4j GraphRAG for Python**](https://github.com/neo4j/neo4j-graphrag-python) | First-party Python components for building GraphRAG applications with Neo4j |

### Rich media processing and multimodal extraction

Treat a photo, recording, video, scan, or PDF as a durable source plus a set of derived representations. Keep the original bytes, then attach text, thumbnails, metadata, regions, and timestamps so retrieval can cite the exact place in the asset.

| Tool | Why it belongs here |
| --- | --- |
| [**FFmpeg**](https://github.com/FFmpeg/FFmpeg) | The systems-level toolbox for decoding, transcoding, probing, filtering, extracting audio, and generating video frames or thumbnails |
| [**GStreamer**](https://github.com/GStreamer/gstreamer) | A composable multimedia pipeline framework for live capture, streaming, decoding, transformation, and playback |
| [**libvips**](https://github.com/libvips/libvips) | A fast, low-memory, threaded image library for resizing, thumbnails, pyramids, format conversion, and large-image handling |
| [**image**](https://github.com/image-rs/image) | A Rust crate for encoding, decoding, and basic processing across common image formats when a native, dependency-light path is useful |
| [**Symphonia**](https://github.com/pdeljanov/Symphonia) | A pure-Rust library for multimedia demuxing, tag reading, and audio decoding before transcription or waveform analysis |
| [**Tesseract OCR**](https://github.com/tesseract-ocr/tesseract) | An OCR engine and C/C++ library that turns scans, screenshots, and image regions into searchable text with hOCR, PDF, TSV, and layout-friendly outputs |
| [**Whisper**](https://github.com/openai/whisper) + [**faster-whisper**](https://github.com/SYSTRAN/faster-whisper) | Speech-to-text for recordings and video; retain segment and word timestamps so transcript hits can jump back to the source moment |
| [**ExifTool**](https://github.com/exiftool/exiftool) | Reads and writes metadata across image, audio, video, and document formats for provenance, capture dates, camera data, and durable asset identity |
| [**OpenCV**](https://github.com/opencv/opencv) | Native computer-vision primitives for frame sampling, scene detection, image cleanup, and optional visual feature extraction |

### MCP SDKs and frameworks

| Library | Why it belongs here |
| --- | --- |
| [**MCP Python SDK**](https://github.com/modelcontextprotocol/python-sdk) | Official Python implementation for tools, resources, prompts, stdio, SSE, and Streamable HTTP |
| [**MCP TypeScript SDK**](https://github.com/modelcontextprotocol/typescript-sdk) | Official TypeScript implementation for Node.js, Bun, and Deno clients and servers |
| [**FastMCP**](https://github.com/PrefectHQ/fastmcp) | Pythonic server/client framework with composition, proxying, testing, and web-framework integration |
| [**mcp-go**](https://github.com/mark3labs/mcp-go) | Go implementation for building MCP clients and servers with a small, typed API |

### Storage and retrieval

| Tool | What it is |
| --- | --- |
| [**sqlite-vec**](https://github.com/asg017/sqlite-vec) | Vector search in SQLite when a separate vector database would be unnecessary overhead |
| [**Qdrant**](https://qdrant.tech/) | Open-source vector database for semantic retrieval and filtering |
| [**Chroma**](https://github.com/chroma-core/chroma) | Open-source embedding database for retrieval experiments with persistence and metadata filtering |
| [**pgvector**](https://github.com/pgvector/pgvector) | Vector similarity search inside PostgreSQL alongside relational data and joins |
| [**LanceDB**](https://github.com/lancedb/lancedb) | Embedded retrieval library for vector, full-text, SQL, and multimodal search |
| [**Neo4j**](https://neo4j.com/) | Graph database for explicit entities, relationships, and graph queries |
| [**DuckDB**](https://duckdb.org/) | Embedded analytical database for exploring event logs, captures, and knowledge metrics |
| [**Yjs**](https://github.com/yjs/yjs) | CRDT building block for collaborative and eventually consistent knowledge editing |
| [**Reciprocal Rank Fusion**](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf) | A simple method for combining ranked results from lexical, vector, and graph retrieval |

### Full-text search

Lexical search is the dependable baseline for a second brain: exact terms, identifiers, error messages, filenames, and cited passages remain fast and inspectable. Use an embedded engine for a personal vault, or a search service when many clients share one index.

| Tool | Why it belongs here |
| --- | --- |
| [**SQLite FTS5**](https://sqlite.org/fts5.html) | Built-in full-text indexing for a compact, transactional, local-first knowledge store |
| [**Tantivy**](https://github.com/quickwit-oss/tantivy) | A fast Lucene-inspired full-text and BM25 search library written in Rust |
| [**Bleve**](https://github.com/blevesearch/bleve) | A Go indexing and search library with analyzers, phrase/fuzzy queries, facets, highlighting, BM25, and optional hybrid search |
| [**Apache Lucene**](https://github.com/apache/lucene) | The mature Java search library behind many search products; useful when you need rich analyzers, inverted indexes, and query composition |
| [**Xapian**](https://github.com/xapian/xapian) | An embeddable C++ search library with probabilistic ranking and language bindings for native applications |
| [**Meilisearch**](https://github.com/meilisearch/meilisearch) | A developer-friendly search API with typo tolerance, filtering, ranking, and optional hybrid search for web or multi-client products |
| [**Typesense**](https://github.com/typesense/typesense) | A fast, typo-tolerant search server with filtering, faceting, and instant-search ergonomics |
| [**Sonic**](https://github.com/valeriansaliou/sonic) | A small, schema-less Rust search backend for lightweight deployments, autocomplete, typo correction, and identifier lookup |
| [**ParadeDB / pg_search**](https://github.com/paradedb/paradedb) | PostgreSQL-native BM25 search when documents, metadata, permissions, and retrieval should share one relational system |
| [**Manticore Search**](https://github.com/manticoresoftware/manticoresearch) | An SQL-oriented search database with full-text, vector, hybrid retrieval, and real-time indexing |
| [**Zoekt**](https://github.com/sourcegraph/zoekt) | Trigram-based source-code search with repository indexing, regexp/substring queries, symbol-aware ranking, and a web/API surface |
| [**Quickwit**](https://github.com/quickwit-oss/quickwit) | A distributed Rust search engine for large, append-heavy corpora when a single embedded index is no longer enough |

### Systems programming and code intelligence

Use these when the second brain must understand repositories structurally, run locally with low overhead, or serve search from a fast embedded index.

| Tool | Why it belongs here |
| --- | --- |
| [**tree-sitter**](https://github.com/tree-sitter/tree-sitter) | Incremental parsing and concrete syntax trees for syntax-aware chunking, symbol extraction, and changed-file reindexing |
| [**SCIP**](https://github.com/scip-code/scip) | A language-agnostic code-intelligence indexing protocol for definitions, references, symbols, and cross-file navigation |
| [**ripgrep**](https://github.com/BurntSushi/ripgrep) | A pragmatic lexical-search baseline that is fast, Git-aware, and useful for exact matches and fallback retrieval |
| [**codemogger**](https://github.com/glommer/codemogger) | A code-indexing library and MCP server that combines tree-sitter semantic units, local embeddings, and SQLite full-text/vector search |
| [**ctx-sys**](https://github.com/david-franz/ctx-sys) | A local hybrid RAG system over a code knowledge graph, combining tree-sitter, FTS5, vectors, relationships, and reciprocal-rank fusion |
| [**QEX**](https://github.com/us/qex) | A lightweight Rust MCP server for semantic code search with BM25, optional dense vectors, tree-sitter chunking, and incremental indexing |

## Concepts and inspiration

The best implementations borrow selectively from several traditions.

- [**PARA Method**](https://fortelabs.com/blog/para/) — Organize by Projects, Areas, Resources, and Archives; especially useful for keeping a working vault navigable.
- [**Zettelkasten**](https://zettelkasten.de/introduction/) — Atomic, linked notes that emphasize relationships and future reuse over storage alone.
- [**Progressive disclosure**](https://www.nngroup.com/articles/progressive-disclosure/) — Return the smallest useful context first, then reveal detail as needed.
- [**Model Context Protocol**](https://modelcontextprotocol.io/) — A practical boundary between agents and knowledge tools.
- [**Retrieval-Augmented Generation survey**](https://arxiv.org/abs/2312.10997) — An overview of grounding language-model output in retrieved external knowledge.
- [**MemGPT / Letta research**](https://arxiv.org/abs/2310.08560) — A foundation for thinking about memory tiers and context management in long-running agents.
- [**Temporal knowledge graphs**](https://github.com/getzep/graphiti) — Model change explicitly so an old decision does not silently masquerade as a current one.
- [**Karpathy's LLM Wiki v2**](https://gist.github.com/rohitg00/2067ab416f7bbe44c1977edaaa681e2) — Extends the LLM Wiki idea with confidence scoring, supersession, and contradiction detection.
- [**Second-Me**](https://github.com/Mindverse/Second-Me) — A local AI “self” project exploring personal context and identity; broader than developer memory, but useful inspiration.

## Build your own

For a small but serious first version, implement the loop below before reaching for a large platform:

```text
capture → normalize → store → index → retrieve → cite → review
```

### Minimum viable data model

```yaml
id: adr-2026-001
type: decision
title: Use SQLite for the local index
status: accepted
created: 2026-08-26
updated: 2026-08-26
project: awesome-secondbrain
tags: [architecture, local-first]
sources:
  - docs/architecture.md
supersedes: null
```

### Practical implementation order

1. **Plain files first.** Use Markdown plus small YAML frontmatter. Make every write inspectable and Git-friendly.
2. **Add useful capture points.** Support a CLI command, editor action, browser clipper, or session-end hook.
3. **Index incrementally.** Start with full-text search; add embeddings only when lexical search misses real queries.
4. **Model links intentionally.** Add explicit links for decisions, projects, people, systems, and sources before auto-extracting everything.
5. **Expose narrow retrieval.** Return a short answer packet with titles, excerpts, timestamps, and source paths.
6. **Add a trust loop.** Require review for durable memories, show provenance, detect stale facts, and provide backup/export.

### Design rules worth keeping

- **The source of truth must outlive the model.** Never make an embedding store the only copy.
- **Memory is not a transcript dump.** Promote durable facts, decisions, constraints, and patterns.
- **Retrieval is a product surface.** Measure usefulness, latency, token cost, and citation coverage.
- **Freshness is data.** Store when a claim was observed, not only when it was written.
- **Agent writes need guardrails.** Prefer proposals and review over silent mutation.
- **Privacy is part of architecture.** Separate private, project, and team scopes; keep secrets out of indexes and exports.

## Evaluate a project

Before adopting a tool, check these questions:

- Can I read, edit, export, and back up the underlying data?
- Does it preserve provenance and distinguish an observation from an inferred fact?
- Can I search by exact terms, meaning, links, and time?
- How does it handle stale, contradictory, duplicated, or deleted knowledge?
- Is there a narrow CLI, API, or MCP surface for automation?
- Can I scope retrieval by project, person, team, or confidentiality level?
- What happens when the model, embedding provider, server, or network is unavailable?
- Can I inspect what an agent read and what it wrote?
- Is the project maintained, documented, licensed clearly, and easy to run locally?

## Contributing

Pull requests and issue suggestions are welcome. A useful entry should:

- be relevant to software engineers, technical writers, architects, researchers, or engineering teams;
- have a working public page and a clear description;
- explain the distinctive second-brain or developer-context use case;
- be maintained, recently updated, or historically important to the space; and
- fit an existing section, or justify a new one.

Please keep descriptions factual, concise, and free of marketing claims. Prefer the project's canonical repository or documentation link. If a project becomes inactive or a link breaks, open a cleanup PR.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
