# Playground Catalog

This index maps menu entries inspected in the current source: **48 items in 11 categories**, plus **13 named decision presets**. Build/configuration may affect the live menu.

![English Kit catalog screenshot](https://raw.githubusercontent.com/dilneiss/alr/main/static/playground-kit-en.png)

*English UI capture; it illustrates a Playground surface, not module test results.*

## Start locally

~~~sh
cargo run --release -p alr-cli -- playground --port 3000
~~~

Open http://127.0.0.1:3000/login and sign in to the local instance.

## Decisions & Models

- [Typed Decisions](Module-decisions) - noul/bool/choice/score with a reasoning DAG.
- [ALR Decisions (Evidence)](Module-grounded_decisions) - Multi-question, citations & conflicts.
- [Learning Lab V2](Module-learning_lab) - Acquire -> compile -> compress -> inspect -> reload.
- [Workbench CSV](Module-workbench) - Batch classification on CPU (> 50k/s).
- [E-Commerce Categorizer](Module-ecommerce) - Category and taxonomy discovery.
- [JEV Specialized Recipes](Module-recipes) - 15 reusable cognitive recipes.
- [Specialized domains](Module-domain_cases) - 5 real business flows tested.

## Game Arenas (8)

- [Autonomous Snake](Module-game_snake) - Hamiltonian cycle and safe shortcuts.
- [Chrome Dino Runner](Module-game_dino) - Pixel art, parabolic jumps and ducking.
- [Pong 2D (Two Players)](Module-game_pong) - Two ALR players, ball physics and match scoring.
- [Autonomous Blackjack](Module-game_cards) - Dealer vs ALR, hit or stand decisions.
- [Bomberman 2D](Module-game_bomberman) - Enemies, blast damage and BFS escape.
- [FPS 3D (Three.js)](Module-game_fps) - Target practice: 10 eliminations, 30 shots.
- [Worms Artillery](Module-game_worms) - Turn HUD, wind, terrain destruction and health.
- [Tetris 10×20](Module-game_tetris) - 7-bag, ghost piece and line clearing.

## Trading & Crypto

- [Live Trading Desk](Module-trading_desk) - 7 simultaneous crypto assets on Binance.
- [Technical Indicators](Module-trading_indicators) - RSI-14, SMA-20, EMA-9/21, MACD, SuperTrend.

## Logistics & Routes

- [Real Map Router](Module-routes_map) - Free OpenStreetMap via Leaflet.
- [ZIP Code Simulation](Module-routes_cep) - Geocoding and 10 to 100 stops.

## Databases & Memory

- [SQLite WAL Explorer](Module-db_sqlite) - Memory, ticket and audit tables.
- [Qdrant Vector (1536d)](Module-db_qdrant) - int8 quantization (-75% RAM) and BM25.

## Web & OS Automation

- [Sales Call Copilot](Module-auto_sales_copilot) - Google Meet + Objection Handling in < 1ms.
- [ALR Voice Extension](Module-auto_voice) - Real-time voice control in Chrome.
- [Web QA simulation](Module-auto_browser) - Local ALR checks with a simulated DOM.
- [Physical OS Control](Module-auto_os) - Mouse, keyboard, 20Hz rate limit and panic.
- [Social Security WhatsApp](Module-auto_whatsapp) - Triage, Feasibility & Handover to Lawyer.

## QA & Governance

- [QA Test Automation](Module-qa_tests) - E2E batteries, API assertions and CI/CD.
- [Security & Defense](Module-qa_security) - Trust boundaries, loop evasion and anti-injection.

## Multiagent & Ops

- [A2A Protocol](Module-ops_a2a) - Agent-to-agent communication and visual diff.
- [Context Offloading](Module-ops_context) - Context compression and background tasks.
- [Marketing Ops (9 Tasks)](Module-ops_marketing) - SEO, search terms, cannibalization and GEO.

## Computer Vision

- [Vision & Attributes on CPU](Module-vision_cpu) - Color palettes in Portuguese and studio.
- [CCTV Tripwire Camera](Module-vision_cctv) - Frame time difference and audible alarm.

## Tutorials & Hub

- [Guides Hub](Module-tut_hub) - 15 tutorials with hero cards and search.
- [15. Social Security WhatsApp](Module-tut_previdenciario) - Triage, Feasibility & Legal Handover.
- [14. Cookbooks Encyclopedia](Module-tut_cookbooks_encyclopedia) - 20 Cookbooks & Smart Home (JEV).
- [13. ALR System 1 Skill](Module-tut_systemone_skill) - TypeSafe Jev + Decision Primitives.
- [12. Sales Copilot](Module-tut_sales_copilot) - Google Meet + Objection Handling.
- [1. Core Premise](Module-tut_premise) - How the LLM teaches without controlling.
- [2. Quickstart 3 Minutes](Module-tut_quickstart) - From zero to your first agent in 180s.
- [11. QA Automation](Module-tut_qa) - Interface tests and self-healing.

## API Documentation

- [Overview & Endpoints](Module-api_overview) - Complete catalog with cURL buttons.
- [/v1/systemone (JEV)](Module-api_systemone) - Canonical Choice, Noul and Score API.
- [15 Specialized Recipes](Module-api_recipes) - Amount, Phone, Aligner, Rerank....
- [5 Domain Cases](Module-api_domain) - Support, Browser DOM, Drone....
- [AgentScope Ops](Module-api_agentscope) - Context offload and background tasks.
- [Trading Desk (3800)](Module-api_trading) - Quantitative desk on port 3800.
- [MCP Server (4000)](Module-api_mcp) - JSON-RPC 2.0 tools/list and tools/call.

## Decision presets

- [Agent Guardrail](Preset-agent_guardrail) - agent_guardrail (noul).
- [Support Routing](Preset-support_routing) - support_routing (choice).
- [Lead Qualification](Preset-lead_qualification) - lead_qualification (score).
- [Sentiment & Ombudsman](Preset-sentiment_routing) - sentiment_routing (choice).
- [Google Ads Triage](Preset-search_triage) - search_triage (choice).
- [Meta Ads Tagging](Preset-creative_tagging) - creative_tagging (choice).
- [Landing Page Match](Preset-landing_page_match) - landing_page_match (score).
- [CCTV Surveillance & Alarm](Preset-cctv_tripwire) - cctv_tripwire (noul).
- [Cycle Safety Shield](Preset-cycle_safety_shield) - cycle_safety_shield (noul).
- [Crypto & Market Signals](Preset-crypto_trading) - crypto_trading (choice).
- [Web QA & E-Commerce](Preset-qa_web_automation) - qa_web_automation (noul).
- [Program & API QA](Preset-qa_program_automation) - qa_program_automation (choice).
- [Smart Home Assistant (Speculative Fan-Out)](Preset-smart_home) - smart_home (choice + parallel questions).

## Responsible use

Use synthetic examples first. Read inputs, labels, thresholds and data-source notes. Inspect outputs, abstentions, citations and errors. Treat samples and UI badges according to stated scope. Keep credentials/customer data out of screenshots and public reports.

See [[Manual Installation]], [[AI-Agent Installation Prompt]], [[ALR and JEV]] and [[Evaluation and Limits]].
