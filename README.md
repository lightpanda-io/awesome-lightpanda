```
 █████╗ ██╗    ██╗███████╗███████╗ ██████╗ ███╗   ███╗███████╗
██╔══██╗██║    ██║██╔════╝██╔════╝██╔═══██╗████╗ ████║██╔════╝
███████║██║ █╗ ██║█████╗  ███████╗██║   ██║██╔████╔██║█████╗  
██╔══██║██║███╗██║██╔══╝  ╚════██║██║   ██║██║╚██╔╝██║██╔══╝  
██║  ██║╚███╔███╔╝███████╗███████║╚██████╔╝██║ ╚═╝ ██║███████╗
╚═╝  ╚═╝ ╚══╝╚══╝ ╚══════╝╚══════╝ ╚═════╝ ╚═╝     ╚═╝╚══════╝
 
██╗     ██╗ ██████╗ ██╗  ██╗████████╗██████╗  █████╗ ███╗   ██╗██████╗  █████╗ 
██║     ██║██╔════╝ ██║  ██║╚══██╔══╝██╔══██╗██╔══██╗████╗  ██║██╔══██╗██╔══██╗
██║     ██║██║  ███╗███████║   ██║   ██████╔╝███████║██╔██╗ ██║██║  ██║███████║
██║     ██║██║   ██║██╔══██║   ██║   ██╔═══╝ ██╔══██║██║╚██╗██║██║  ██║██╔══██║
███████╗██║╚██████╔╝██║  ██║   ██║   ██║     ██║  ██║██║ ╚████║██████╔╝██║  ██║
╚══════╝╚═╝ ╚═════╝ ╚═╝  ╚═╝   ╚═╝   ╚═╝     ╚═╝  ╚═╝╚═╝  ╚═══╝╚═════╝ ╚═╝  ╚═╝
```

# awesome-lightpanda

A curated list of cool things people are building with [Lightpanda](https://github.com/lightpanda-io/browser), the headless browser designed for AI and automation, written in Zig. Inspired by the [awesome](https://github.com/sindresorhus/awesome) list thing.

---

## Contents
 
- [Web Data Extraction](#web-data-extraction)
- [AI Agents and Automation](#ai-agents-and-automation)
- [Language Bindings and Drivers](#language-bindings-and-drivers)
- [Resources](#resources)
- [Contributing](#contributing)
 
---
 
## Web Data Extraction
 
- [monostate/node-scraper](https://github.com/monostate/node-scraper) - Smart Node.js scraper that automatically switches between fetch, Lightpanda headless, and full Puppeteer with intelligent fallback. Includes AI-powered Q&A, PDF parsing, and bulk scraping with progress tracking.
- [tylergibbs1/feedstock](https://github.com/tylergibbs1/feedstock) - High-performance web crawler and scraper for TypeScript, powered by Bun. Supports Lightpanda, local or cloud, as a browser backend alongside Playwright and generic CDP.
- [SurendraTamang/scrapy-lightpanda](https://github.com/SurendraTamang/scrapy-lightpanda) - Scrapy download handler that plugs Lightpanda into scrapy-playwright for JavaScript-rendered pages.
- [bisdak/scrapy-lightpanda](https://github.com/bisdak/scrapy-lightpanda) - Opt-in Scrapy downloader middleware that renders requests marked `meta={"lightpanda": True}` with Lightpanda through lightpanda-py.
- [us/crw](https://github.com/us/crw) - Open-source web scraper built for AI agents with a built-in MCP server. Single Rust binary, ~6 MB idle RAM. Uses Lightpanda for JS rendering. Firecrawl-compatible API.
- [ancs21/playpanda](https://github.com/ancs21/playpanda) - Any URL to LLM-ready markdown. Three-tier engine: HTTP → Lightpanda → CloakBrowser. Written in Zig.
- [tokimo-lab/tokimo-package-web-fetch](https://github.com/tokimo-lab/tokimo-package-web-fetch) - Unified Rust fetcher: plain HTTP, headless browser via Lightpanda, or Cloudflare bypass, with Readability denoising.
- [KakkoiDev/lightpanda-proxy](https://github.com/KakkoiDev/lightpanda-proxy) - Transparent HTTP proxy that renders JavaScript through Lightpanda before handing HTML to text browsers like w3m.
- [ba0f3/gocrawl](https://github.com/ba0f3/gocrawl) - Go crawler with chromedp/Lightpanda auto-fallback for client-rendered pages and challenge pages. Ships a docker-compose with Lightpanda on 9222.
- [cbwln/lightcrawl](https://github.com/cbwln/lightcrawl) - Lightpanda-powered alternative to Firecrawl.
- [raakkan/agents-api](https://github.com/raakkan/agents-api) - Self-hostable scraping, meta-search and screenshot REST API for agents, with Lightpanda CDP as one of the engines.
- [endurance-ai/crawler](https://github.com/endurance-ai/crawler) - Fashion SKU crawler for kiko.ai with a dedicated Lightpanda engine path and automatic engine selection for Cafe24 storefronts.
- [colophon-group/jobseek](https://github.com/colophon-group/jobseek) - Python job crawler replacing Playwright and Chromium with Go and self-hosted Lightpanda, sized for 10M boards and 100M postings.
- [aasenevan-dot/stock-scanner-dashboard](https://github.com/aasenevan-dot/stock-scanner-dashboard) - Lightpanda-powered live market and r/wallstreetbets intelligence dashboard.
- [Ejokey/lightjev](https://github.com/Ejokey/lightjev) - Two-layer crawler: Lightpanda renders the page, then Jev answers two typed questions instead of an LLM call per step. About $0.0001 per decision.
- [coolapso/searchbase](https://github.com/coolapso/searchbase) - Self-hosted, privacy-focused search engine for AI agents and LLMs, with a built-in MCP server and REST API. Ships a Lightpanda fetch worker.
- [PedriniCarbelini/lightpanda-headless-browser](https://github.com/PedriniCarbelini/lightpanda-headless-browser) - Hybrid crawler that renders pages locally with Lightpanda and falls back to hosted Chrome.
- [dmitkov28/aws-lambda-reddit-scraper-lightpanda](https://github.com/dmitkov28/aws-lambda-reddit-scraper-lightpanda) - Reddit scraper running Lightpanda inside AWS Lambda.
- [yulinfeng000/lightpanda-webfetch](https://github.com/yulinfeng000/lightpanda-webfetch) - Web fetch API for LLMs, powered by Lightpanda.
- [hermespromox/browserjev](https://github.com/hermespromox/browserjev) - Low-memory web page classification combining HTTPX, Lightpanda and Jev.
- [paulmeller/camopanda](https://github.com/paulmeller/camopanda) - Lightpanda behind a header-rewriting HTTPS proxy, exposed over CDP for browser agents.
- [TulipFarm/huntsman](https://github.com/TulipFarm/huntsman) - Self-hosted scraper that turns pages into clean Markdown behind a Firecrawl-compatible `/v1/scrape` API, rendering JavaScript with Lightpanda.
- [NiltonGarnica/lightpanda-link-tree](https://github.com/NiltonGarnica/lightpanda-link-tree) - Python microservice that returns a page's link tree as JSON, three levels deep. Opens pages with Lightpanda to find JavaScript-generated links.
- [faisallbhr/logammulia-scraper](https://github.com/faisallbhr/logammulia-scraper) - Node.js scraper for ANTAM gold price history, with Telegram alerts and a GitHub Pages chart. Uses Lightpanda with Puppeteer Core to read the price charts.
- [Amz34/hyper-scrape](https://github.com/Amz34/hyper-scrape) - Web extraction and RAG ingestion engine in three tiers: Scrapling, Lightpanda (Zig and V8) for JavaScript pages, and Crawl4AI as the heavy fallback.
- [bharathvbcr/vani](https://github.com/bharathvbcr/vani) - Job-listing reader in Go that fetches public employer career pages. Custom careers pages are read through one Lightpanda process per board.
- [AkaraChen/sex](https://github.com/AkaraChen/sex) - Self-hosted Firecrawl v2 API replacement for search and scraping, with a CLI, HTTP API and MCP server. Bundles Lightpanda as the optional JavaScript renderer.
- [lgoyal6/hacklist-sf](https://github.com/lgoyal6/hacklist-sf) - Finds public hackathons in the SF Bay Area and San Diego with a Lightpanda crawler and publishes them as subscribable calendars.
- [liamugong/dsh--web-fetch](https://github.com/liamugong/dsh--web-fetch) - Web-fetch provider for DeepSeek Harness that chains backends (direct HTTP, Jina Reader, fastCRW, Exa, Lightpanda and more) into a fallback order you can reorder.
- [xhrdev/examples](https://github.com/xhrdev/examples) - Examples of solving live bot-protection challenges with xhr.dev, a self-hosted challenge solver. Some examples drive a Lightpanda binary downloaded at install.
- [fisknils/osmotic-plugin-lightpanda](https://github.com/fisknils/osmotic-plugin-lightpanda) - Plugin for the osmotic scraper that renders pages in Lightpanda, so content built by JavaScript can be scraped without Chromium. Starts one shared Lightpanda process per run.
- [Baimmmss/veilcrawl](https://github.com/Baimmmss/veilcrawl) - Crawls a website once, indexes it locally and lets AI agents search it over MCP, returning short snippets with emails and secrets redacted. Uses Lightpanda as its default headless browser over CDP.
- [push-in/pam-crawl-browser](https://github.com/push-in/pam-crawl-browser) - Plugin for the PAM Crawl PHP web crawler that renders JavaScript-only pages and adds screenshots and PDF. Uses Lightpanda when it is installed and falls back to Chrome over CDP for what Lightpanda lacks.
- [NiltonGarnica/web-data-engine](https://github.com/NiltonGarnica/web-data-engine) - Web data extraction engine for AI that keeps the raw page, cleans and dedups it, and builds reduced LLM context and datasets. Renders pages in Lightpanda over CDP.
- [tsyibochen-crypto/lightpanda-fetch](https://github.com/tsyibochen-crypto/lightpanda-fetch) - Python CLI that fetches pages as Markdown or HTML in batches, with per-page timeouts and failure reporting. Wraps `lightpanda fetch --dump` with telemetry off by default.
- [ranjancse26/lightpanda-kasaro-api](https://github.com/ranjancse26/lightpanda-kasaro-api) - FastAPI scraping service that returns pages as Markdown, HTML or JSON. Drives a local `lightpanda serve` CDP server through Playwright, with outbound traffic sent through a proxy via `--http-proxy`.
- [andriykohut/outages-fetcher](https://github.com/andriykohut/outages-fetcher) - Go service that reads Ukrainian power outage schedules and serves them as JSON files. Loads the pages through a Lightpanda container over CDP, with plain HTTP and Chrome as other strategies.
- [lesterppo/gi-guideline-fetch](https://github.com/lesterppo/gi-guideline-fetch) - Python CLI that fetches full-text gastroenterology and hepatology guidelines through society APIs and Europe PMC. Uses the Lightpanda binary as its last-resort headless browser leg.

## AI Agents and Automation
 
- [openclaw/openclaw](https://github.com/openclaw/openclaw) - Open-source AI assistant running on your own computer. Its browser extension ships a Lightpanda engine, with a pinned Docker sidecar for lightweight installs.
- [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) - Hermes supports Lightpanda as a local agent-browser option, with automatic Chrome fallback.
- [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) - Vercel's browser automation CLI for AI agents. Supports Lightpanda as an engine via `--engine lightpanda` as a faster, lighter alternative to Chrome. Written in Rust.
- [codeceptjs/CodeceptJS](https://github.com/codeceptjs/CodeceptJS) - End-to-end testing framework for Node.js. Ships a Lightpanda helper that starts `lightpanda serve` itself or attaches to a running instance.
- [tester-army/e2e](https://github.com/tester-army/e2e) - End-to-end testing framework for web and mobile apps. The `@e2e-dev/lightpanda` provider starts one `lightpanda serve` per worker.
- [bachdx2812/faster-e2e](https://github.com/bachdx2812/faster-e2e) - Playwright wrapper that queues and shares one browser across many AI coding agents on a machine. `FASTER_E2E_ENGINE=lightpanda` switches a suite to Lightpanda with no test changes.
- [webcoyote/sandvault](https://github.com/webcoyote/sandvault) - Run AI agents isolated in a macOS user account and sandbox-exec, with sandboxed access to Lightpanda.
- [ulpi-io/browse](https://github.com/ulpi-io/browse) - Browsing tool by ULPI for AI agent workflows, powered by Lightpanda.
- [nextlevelbuilder/goclaw](https://github.com/nextlevelbuilder/goclaw) - OpenClaw rebuilt in Go with multi-tenant isolation and native concurrency. Ships a Lightpanda sidecar overlay for docker-compose, with Lightpanda-aware remote browser handling.
- [irookanji/playwright-lightpanda-tests](https://github.com/irookanji/playwright-lightpanda-tests) - Playwright test automation framework with Lightpanda integration.
- [The-Adult-In-The-Room/poe2-tools](https://github.com/The-Adult-In-The-Room/poe2-tools) - Path of Exile 2 toolkit (weapon DPS calculator, currency rates) built with React. Its Playwright e2e suites start Lightpanda in global setup and connect over CDP instead of launching Chromium.
- [elchemista/spectre_lens](https://github.com/elchemista/spectre_lens) - Agent-first Elixir browser lens for Lightpanda.
- [LocalKinAI/kinbrowser](https://github.com/LocalKinAI/kinbrowser) - Markdown-native browser for AI agents with a three-tier waterfall system, HTTP → Lightpanda → chromedp.
- [hartmantexas/tb](https://github.com/hartmantexas/tb) - Hybrid approach using Lightpanda with Satori to convert DOM HTML to SVG, falling back to Chromium for pixels.
- [open-wa/wa-automate-nodejs](https://github.com/open-wa/wa-automate-nodejs) - Node.js framework for WhatsApp chatbots. Bots can swap to Lightpanda as a lightweight headless backend without runtime changes.
- [EratoLab/web-access-mcp](https://github.com/EratoLab/web-access-mcp) - Web access MCP server aimed at chat interfaces. Local browser launch supports Lightpanda alongside Chrome, and it ships a dedicated Lightpanda Dockerfile.
- [skatkov/opencode-lightpanda](https://github.com/skatkov/opencode-lightpanda) - A Lightpanda browser plugin/tool for OpenCode.
- [b-runz/llm-node](https://github.com/b-runz/llm-node) - Container image for an opencode coding workspace with Ghidra, Playwright and Node tooling. Bundles a checksum-pinned Lightpanda binary and the Lightpanda agent skill as web tools.
- [hasindu-madushan/slim-atlas-ai](https://github.com/hasindu-madushan/slim-atlas-ai) - An MCP server providing lightweight browser automation using Lightpanda for LLMs.
- [prokopis3/webrain](https://github.com/prokopis3/webrain) - Rust MCP server for LLM-driven browser automation and web scraping. Runs Chrome, Lightpanda and Obscura through a single CDP backend.
- [amurru/hakase](https://github.com/amurru/hakase) - Go AI research and navigation agent. Ships a `lightpanda` MCP server in its default tool configuration.
- [agentjido/jido_browser](https://github.com/agentjido/jido_browser) - Browser automation actions for Jido AI agents, with `mix jido_browser.install lightpanda` as a first-class driver.
- [Freakboy/pandamcp](https://github.com/Freakboy/pandamcp) - MCP bridge for Lightpanda/CDP browsers with stdio, SSE and Streamable HTTP transports.
- [maxwelljens/battlecruiser](https://github.com/maxwelljens/battlecruiser) - Terminal mail reader that renders HTML email through Lightpanda.
- [Brilhante29/lightpanda-mcp-server](https://github.com/Brilhante29/lightpanda-mcp-server) - Go MCP server for Lightpanda.
- [daanrongen/lightpanda-mcp](https://github.com/daanrongen/lightpanda-mcp) - TypeScript MCP server: navigate, extract, click, fill forms, screenshot, evaluate JS over stdio.
- [codedoga/lightpanda-mcp](https://github.com/codedoga/lightpanda-mcp) - Docker image exposing Lightpanda's native MCP server over Streamable HTTP via supergateway.
- [oussamaelfig/Reynard](https://github.com/oussamaelfig/Reynard) - Autonomous CTF and authorized web security testing agent with a Kali/Lightpanda tool runtime.
- [audityourcontracts/pi-lightpanda](https://github.com/audityourcontracts/pi-lightpanda) - Lightpanda headless browser extension for the `pi` coding agent.
- [Hexpy-Games/butler](https://github.com/Hexpy-Games/butler) - Local-first AI agent runtime for personal and project work. Lightpanda is a selectable web reader backend.
- [mahirfatih/techcrunch-news-agent](https://github.com/mahirfatih/techcrunch-news-agent) - TechCrunch News Agent - AI Summarizer with Lightpanda + Ollama
- [mur-run/mur](https://github.com/mur-run/mur) - Rust agent orchestration platform. Its sandboxed deep-research gateway drives `lightpanda fetch` natively as a render engine.
- [vellum-ai/browser](https://github.com/vellum-ai/browser) - Assistant plugin that acts as a browser. Its settings panel installs Lightpanda and sets it as the default engine alongside Chromium debugging.
- [Herbertofury/Ferrum-Browser](https://github.com/Herbertofury/Ferrum-Browser) - Agent-native application tester that runs Lightpanda as its direct-CDP fast web lane, alongside Playwright, Electron and Remote WebDriver lanes.
- [fontvu/hermes-agent-template](https://github.com/fontvu/hermes-agent-template) - Hermes Agent Docker template with a Lightpanda build-arg engine.
- [veerupandey/loomable](https://github.com/veerupandey/loomable) - Python deep-agent framework with a sandboxed shell layer and a bundled browser skill that drives the Lightpanda MCP server.
- [OthmaneBlial/web-task-agent](https://github.com/OthmaneBlial/web-task-agent) - TypeScript local-first research agent that turns a question into an auditable decision package with sources and contradictions attached.
- [0x13omb3r/0xroboros-browser](https://github.com/0x13omb3r/0xroboros-browser) - Hard fork building HNS/DANE resolution and agent-verdict features on top of Lightpanda, with its own OCI image and docs.
- [suissa/PurePanda-Positron-3P](https://github.com/suissa/PurePanda-Positron-3P) - Electron alternative for memory-safe desktop apps built on Lightpanda.
- [Raknaos/lightpanda-session-bridge](https://github.com/Raknaos/lightpanda-session-bridge) - Chrome extension and Python relay that hands authenticated sessions (Google OAuth, Passkeys, SSO, 2FA) from a real browser into an isolated Lightpanda CDP runtime for AI agents.
- [Cloudgeni-ai/opengeni](https://github.com/Cloudgeni-ai/opengeni) - Self-hostable agentic service platform. Drives Lightpanda as its managed browser engine, with process recovery and input/typing validation built into the CDP driver.
- [Privasys/container-app-lightpanda](https://github.com/Privasys/container-app-lightpanda) - Container app exposing Lightpanda as an MCP `browse` tool, deployable to hardware-attested TDX enclaves.
- [saitanay/panda97](https://github.com/saitanay/panda97) - Lightpanda browser automation for the pi coding agent, installable with `pi install npm:panda97`. Launches a separate Lightpanda process per tab over CDP.
- [harikishantk/mint-webmcp](https://github.com/harikishantk/mint-webmcp) - Headless WebMCP-style MCP server that compiles HTML forms into dynamic form tools via Lightpanda `detectForms`, with safe fill-before-submit and PandaScript export.
- [miraccan00/ig-follow-tracker](https://github.com/miraccan00/ig-follow-tracker) - Small local app built on Lightpanda that tracks Instagram unfollows.
- [Guibibi/pi-lightpanda-extension](https://github.com/Guibibi/pi-lightpanda-extension) - Extension for the `pi` coding agent with Lightpanda web tools, plus Playwright for screenshots.
- [bhumitschaudhry/Meleys](https://github.com/bhumitschaudhry/Meleys) - Rust runtime giving LLM agents control of Lightpanda and Chromium over MCP and REST.
- [lurissarie/local-agent-browser](https://github.com/lurissarie/local-agent-browser) - Local personal agent browser built on Lightpanda.
- [Tariq-Anjum/ai-web-agent-stack](https://github.com/Tariq-Anjum/ai-web-agent-stack) - Local AI web agent stack combining SearXNG, Crawl4AI and agent-browser running on Lightpanda.
- [outmost9271/pi-browser-switch](https://github.com/outmost9271/pi-browser-switch) - `pi` extension that switches between local Chrome and Lightpanda containers.
- [tonyputi/pi-lightpanda](https://github.com/tonyputi/pi-lightpanda) - Extension giving the `pi` coding agent a Lightpanda browser.
- [YuGiMob/pi-lightpanda-web](https://github.com/YuGiMob/pi-lightpanda-web) - Extension for the `pi` coding agent that provides `web_search` and `web_fetch` through a local Lightpanda browser, which loads every remote HTML page.
- [abdulaaly/omnifast-browser](https://github.com/abdulaaly/omnifast-browser) - Web agent with pluggable browser engines, including Lightpanda.
- [BIackFIame/canvastty-plugin-lightpanda](https://github.com/BIackFIame/canvastty-plugin-lightpanda) - Optional Lightpanda engine for background browsing by CanvasTTY agents.
- [stanleyrprose/mac-browser-plane](https://github.com/stanleyrprose/mac-browser-plane) - Browser execution service for agents running on a Mac mini (exposed over MCP) with Chrome and Lightpanda engines.
- [john-walks-slow/render-browser-gateway](https://github.com/john-walks-slow/render-browser-gateway) - Lightpanda browser gateway for AI agents, sized to run on free hosting tiers.
- [AnEntrypoint/agentplug-lightpanda-bin](https://github.com/AnEntrypoint/agentplug-lightpanda-bin) - WebAssembly build of an agentplug plugin for Lightpanda, published by CI.
- [profullstack/x402-client](https://github.com/profullstack/x402-client) - Client for x402 web payments, with adapters for Lightpanda over CDP and its CLI.
- [sscode/browserlab](https://github.com/sscode/browserlab) - Correctness and regression test suite for browser automation across Chrome and Lightpanda.
- [florianilch/lightpanda-gateway](https://github.com/florianilch/lightpanda-gateway) - Gateway for running agent and scripted Lightpanda workloads on private infrastructure, with process lifecycle and concurrency control.
- [barrionuevo-agustin/pandagang](https://github.com/barrionuevo-agustin/pandagang) - Rust gateway for self-hosting Lightpanda sessions. Exposes a CDP WebSocket for Playwright and runs one Lightpanda process per session, with queueing and proxy profiles.
- [andrey-usa/navigera](https://github.com/andrey-usa/navigera) - Rust CLI and MCP server that lets agents drive a browser, with Lightpanda as an experimental engine (`--engine lightpanda`).
- [mcc0nnell/lightpanda-agent-bridge](https://github.com/mcc0nnell/lightpanda-agent-bridge) - Local MCP stdio bridge for Lightpanda over Unix-domain CDP WebSockets.
- [YekaiY/lightpanda-skill](https://github.com/YekaiY/lightpanda-skill) - Agent skill that teaches AI agents to drive Lightpanda, installable with npx.
- [aakshintala/fiber-lightpanda](https://github.com/aakshintala/fiber-lightpanda) - Fiber extension adding a `web_render` tool that renders JavaScript pages to Markdown with Lightpanda.
- [LdwS123/Instonct](https://github.com/LdwS123/Instonct) - Self-hosted personal AI agent for Telegram and WhatsApp, in Python. Uses Lightpanda over MCP as its browser for web reading and form filling.
- [kuanbandu/dsh-lightpanda-mcp](https://github.com/kuanbandu/dsh-lightpanda-mcp) - DeepSeek Harness (DSH) plugin bundle that mounts `lightpanda mcp` as an MCP tool server for agents.
- [thiagoyb11/UTNFRSF-CampusVirtual-MCP](https://github.com/thiagoyb11/UTNFRSF-CampusVirtual-MCP) - MCP server for the UTN FRSF virtual campus that reads courses, calendars and resources and submits assignments, driving the site with Lightpanda.
- [fufay/dsh-lightpanda-skill](https://github.com/fufay/dsh-lightpanda-skill) - Headless browsing skill for DSH and Whale agents: stateless fetch plus stateful cookie and session work over CDP, with the Lightpanda binary downloaded and checked by sha256.
- [operatecenter/operator-starter](https://github.com/operatecenter/operator-starter) - Starter kit for autonomous AI agents with a console. Lightpanda is one of several pluggable browser runtimes, reached over CDP, alongside Steel, Chromium and MicroVMs.
- [AngelGalindo7/Stochastic-Monkey](https://github.com/AngelGalindo7/Stochastic-Monkey) - Monte Carlo Tree Search bug hunter for web apps that asks an LLM what each action should do and flags divergences. Lightpanda is one of its browser engines.
- [CatREFuse/sunabot](https://github.com/CatREFuse/sunabot) - Self-hosted multi-agent QQ bot service with memory, tools and web fetching. Its dynamic WebFetch renderer runs a native Lightpanda build on Linux and WSL.
- [claudianus/superliora](https://github.com/claudianus/superliora) - Terminal CLI for running autonomous AI coding agents, with a server, SDK and editor integration. Uses Lightpanda as a lightweight fallback runtime for browser use.
- [CN-big-cabbage/skill-lightpanda](https://github.com/CN-big-cabbage/skill-lightpanda) - Chinese-language agent skill for Lightpanda, with installation, quickstart, advanced usage and troubleshooting guides.
- [fastslack/mtw-e2e-runner](https://github.com/fastslack/mtw-e2e-runner) - AI-native E2E test runner where tests are plain JSON written through its MCP server. Lightpanda is one of its pluggable browser drivers for fast parallel runs.
- [filocosta46/dotaios](https://github.com/filocosta46/dotaios) - Local folder of personal context that AI assistants share across tools. Its CLI setup downloads Lightpanda and uses it to ingest web pages.
- [GuanceCloud/cliutils](https://github.com/GuanceCloud/cliutils) - Go utility library from Guance Cloud. Its dialtesting package runs browser synthetic tests with a Lightpanda engine.
- [jaikdhir1/lightpanda-web-browser](https://github.com/jaikdhir1/lightpanda-web-browser) - Browse-the-web-from-a-container project with two modes: a streamed full Chrome, or a Lightpanda CDP server from the `lightpanda/browser` image.
- [librefang/librefang](https://github.com/librefang/librefang) - Open-source Agent OS built in Rust. Its browser runtime can attach to a running Lightpanda over CDP.
- [lmthing/org](https://github.com/lmthing/org) - LLM agent runtime where the model drives programs by writing TypeScript in a QuickJS sandbox. Its CLI installs Lightpanda for its browser tools.
- [opencoredev/akeru-bot](https://github.com/opencoredev/akeru-bot) - Self-hosted app for running named Grok bots, forked from T3 Code, with Claude, Codex and OpenCode providers. Downloads and runs Lightpanda as its sandbox browser.
- [peteqian/agent-browser](https://github.com/peteqian/agent-browser) - TypeScript browser automation over raw CDP with an LLM decision loop. Supports Lightpanda as an engine with `--engine lightpanda`.
- [tyrliang/hermes-all-in-one](https://github.com/tyrliang/hermes-all-in-one) - One container that runs Hermes Agent with a web chat UI, admin panel and multi-channel gateway. Bakes in Lightpanda as a service the agent attaches to over CDP.
- [xcvzmoon/bamboo](https://github.com/xcvzmoon/bamboo) - Tauri, Rust and Nuxt desktop app for running and scheduling headless browser jobs on Lightpanda, with no bundled Chromium.
- [erictran308/tuitok](https://github.com/erictran308/tuitok) - Terminal TikTok client that shows one video at a time with its top comments, made for the Pepper terminal. Fetches the feed with Lightpanda, falling back to Chrome.
- [BradPita/Octop-LightPanda-Plugin-Install-Guide](https://github.com/BradPita/Octop-LightPanda-Plugin-Install-Guide) - Guide and plugin that install Lightpanda as an Octop plugin, used first for browsing with automatic fallback to Chrome.
- [caglarkc/agent-browser](https://github.com/caglarkc/agent-browser) - Experimental browser execution layer for AI agents: observes pages through DOM controls, lets JEV pick the next action and runs it on a patched Lightpanda build that hosts several pages in one process.
- [Nerqiva/uptimePanda](https://github.com/Nerqiva/uptimePanda) - Rust synthetic website monitor built on Lightpanda for 512 MB RAM and 0.15 vCPU, with a persistent Lightpanda child recycled by memory use.
- [leeguooooo/chrome-use](https://github.com/leeguooooo/chrome-use) - Drives your real, logged-in Chrome from any AI agent through a CLI and MCP server. Its `--engine lightpanda` option runs Lightpanda instead.
- [Amz34/stealth-browser-mesh](https://github.com/Amz34/stealth-browser-mesh) - MCP browser mesh for AI agents: Lightpanda handles fast markdown and DOM extraction, a Nodriver Chrome engine handles Cloudflare-protected pages.
- [mithmass89/wiraxplore](https://github.com/mithmass89/wiraxplore) - E2E testing harness that runs one spec suite on Lightpanda, Playwright or Puppeteer, with MCP tools and agent skills. `--engine lightpanda` drives Lightpanda over CDP for cheap smoke runs.
- [Zwart04/omnix](https://github.com/Zwart04/omnix) - Lightweight Rust desktop workbench for worktrees and agent sessions with indexed agent history. Uses Lightpanda as the headless CDP engine for agents (`omnix browser fetch`).
- [hardy-ayp/accounting-browser-pipeline](https://github.com/hardy-ayp/accounting-browser-pipeline) - Agent skill and Python pipeline that pulls financial reports from web ERP portals and reconciles them into SQL and spreadsheets. Uses Lightpanda over CDP for headless crawling.
- [kink80/datovka-skill](https://github.com/kink80/datovka-skill) - Claude Code plugin for reading a Czech data box (datová schránka) through a bank-identity login. Downloads a pinned Lightpanda build and drives it with `lightpanda serve` and Puppeteer.
- [arrufat/telegram-agent](https://github.com/arrufat/telegram-agent) - Telegram bot that hands each message to `lightpanda agent` and relays the answer. `/watch` saves a run with `--save` and replays it with `lightpanda run`, with no model call.
- [alialfredji/lightpanda-browser](https://github.com/alialfredji/lightpanda-browser) - Claude Code skill for headless browser automation with agent-browser. Picks Lightpanda as the default engine, detects and installs it, and falls back to Chrome when needed.
- [qualixar/qualixar-browse](https://github.com/qualixar/qualixar-browse) - Python CLI that routes agent browsing across HTTP, Lightpanda for JavaScript pages, NotebookLM, Gemini Ultra and Chrome.
- [SoraDimichi/searching-web-with-lightpanda](https://github.com/SoraDimichi/searching-web-with-lightpanda) - Agent skill for web research: finds pages with the agent's own web search, opens them with the `markdown` tool of the Lightpanda MCP server, and reads GitHub with `gh`.
- [atul9211/jarvis-fast-browser](https://github.com/atul9211/jarvis-fast-browser) - Shell wrapper for AI agents that pairs the agent-browser CLI with Lightpanda. Starts `lightpanda serve` on 127.0.0.1:9222 when needed and keeps a session open between commands.
- [4fuu/lpx](https://github.com/4fuu/lpx) - Terminal browser CLI for coding agents with named sessions, page snapshots and local article extraction. Runs Lightpanda, installed through the `@lightpanda/browser` npm package.
- [DuanZGit/duanz-browser](https://github.com/DuanZGit/duanz-browser) - Unified browser CLI for coding agents. Keeps `lightpanda serve` running for page reads and falls back to headless Chrome through a Playwright worker when a page blocks or returns nothing.
- [kaung-minkhant/dsh-browser-use-lightpanda](https://github.com/kaung-minkhant/dsh-browser-use-lightpanda) - Browser-use plugin for DSH agents. Attaches playwright-core over CDP to a self-hosted Lightpanda instance, with one connection and page per agent session.
- [blossomstack/browserd](https://github.com/blossomstack/browserd) - Rust browser-use daemon for AI agents with an origin-bound secret and TOTP broker. Escalates from plain HTTP to Lightpanda over CDP when a page needs JavaScript.
- [Danadev25L/pacenote](https://github.com/Danadev25L/pacenote) - MCP server, CLI and JavaScript library that lets AI agents navigate websites through short notes and remembers the way. Runs on Lightpanda, with Chrome as fallback.
- [Danadev25L/unsnag](https://github.com/Danadev25L/unsnag) - Tool where AI visitors try real tasks on a website and fix what blocks them with ARIA names and states. Runs its visitors in Lightpanda by default.
- [Danadev25L/crowfly](https://github.com/Danadev25L/crowfly) - MCP server, CLI and Rust library that answers one question with the exact control on a website and the way to it. Looks ahead through links and menus in Lightpanda, with Chrome as fallback.
- [Fogerqwak/leggero](https://github.com/Fogerqwak/leggero) - Local MCP browser for AI agents that keeps the user's signed-in accounts. Reads most pages with Lightpanda over CDP and switches to Chromium headless shell when a page needs it.

## Language Bindings and Drivers
 
- [navidemad/capybara-lightpanda](https://github.com/navidemad/capybara-lightpanda) - Capybara driver for Lightpanda, enabling Ruby integration testing with the Lightpanda headless browser.
- [ferdiunal/larapanda](https://github.com/ferdiunal/larapanda) - Type-safe Lightpanda SDK for Laravel and PHP with named instances, auto CLI/Docker runtime resolution, MCP integration, and strict markdown/semantic tree outputs.
- [marcoroth/lightpanda-ruby](https://github.com/marcoroth/lightpanda-ruby) - Ruby client for Lightpanda via CDP with a high-level browser automation API and Capybara driver.
- [tclesius/lightpanda-py](https://github.com/tclesius/lightpanda-py) - Python client for Lightpanda that bundles the binary and exposes APIs to fetch pages, start a CDP server, start an MCP server, and more.
- [u2i/lightpanda](https://github.com/u2i/lightpanda) - Elixir package for installing and running the Lightpanda headless browser.
- [u2i/wallabidi](https://github.com/u2i/wallabidi) - Concurrent Elixir browser testing over WebDriver BiDi. Lightpanda is the documented fast path, at roughly 50ms per test.
- [DamageBDD/DamageBDD](https://github.com/DamageBDD/DamageBDD) - Erlang BDD behaviour-verification platform with Lightpanda in its browser layer.
- [jonathanong/darkpanda](https://github.com/jonathanong/darkpanda) - TypeScript SDK for Lightpanda.
- [lessless/light_cdp](https://github.com/lessless/light_cdp) - Elixir CDP client that connects directly to Lightpanda over WebSocket. No Node.js required.
- [crayonnova/lightpanda-nix](https://github.com/crayonnova/lightpanda-nix) - Nix flake for Lightpanda browser.
- [tonyputi/traverse](https://github.com/tonyputi/traverse) - web browsing for Laravel. Lightpanda is the first driver, with markdown and semantic-tree output for agents.
- [deepwatrcreatur/nix-lightpanda](https://github.com/deepwatrcreatur/nix-lightpanda) - Nix package for Lightpanda.
- [surf-ex/surf_board](https://github.com/surf-ex/surf_board) - Elixir library driving Chrome or Lightpanda over CDP and WebDriver BiDi.
- [rcgeorge23/lightpanda-java](https://github.com/rcgeorge23/lightpanda-java) - Experimental Java binding built on the draft C embedding API proposed in [lightpanda-io/browser#3096](https://github.com/lightpanda-io/browser/pull/3096).
- [rcgeorge23/diglet](https://github.com/rcgeorge23/diglet) - Fluent Java library for testing HTTP endpoints and server-rendered pages without a real browser. Can run page JavaScript through an embedded Lightpanda via its C API.
- [Wyzix33/lightpanda-windows-native](https://github.com/Wyzix33/lightpanda-windows-native) - Windows port checkpoint with a vendored boringssl-zig and zig-v8-fork, plus CDP smoke tests and a live login test.
- [qidiai/lightpanda-windows-port](https://github.com/qidiai/lightpanda-windows-port) - Community port of Lightpanda to native Windows.
- [mattneel/lightpanda_ex](https://github.com/mattneel/lightpanda_ex) - Mix tasks to install and run Lightpanda from Elixir, modeled on the Phoenix `esbuild` package.
- [cimon-bkr/lightpanda-termux](https://github.com/cimon-bkr/lightpanda-termux) - Installer that runs the official Lightpanda aarch64 build on Android through Termux's glibc-runner, with a pinned SHA-256 check and a `lightpanda-serve` CDP command.
- [YZ-SI/lightpanda-windows-x64](https://github.com/YZ-SI/lightpanda-windows-x64) - Community port of Lightpanda 1.0.5 to native Windows x64, with a prebuilt ZIP release, CLI, CDP and MCP support, and the upstream test suite run on Windows.
- [thuan2802826/lightpanda-windows](https://github.com/thuan2802826/lightpanda-windows) - Windows port of Lightpanda that builds its Zig source natively for x86_64-windows-gnu, with a GitHub Actions build and smoke test.
- [obeli-sk/obelisknet-lightpanda](https://github.com/obeli-sk/obelisknet-lightpanda) - HTTP service that drives Lightpanda sessions with step batches, for Obelisk components that cannot speak CDP. Talks CDP to Lightpanda over a unix socket, with host allowlists and request interception.
- [wingyplus/wallaby_lightpanda](https://github.com/wingyplus/wallaby_lightpanda) - Wallaby driver for Elixir browser tests. Starts `lightpanda serve` and drives it over CDP, with a `mix lightpanda.install` task to download the binary.
- [shawnbaek/swiftheadlessbrowser](https://github.com/shawnbaek/swiftheadlessbrowser) - Swift package for macOS and Linux that opens a URL with Lightpanda and parses the rendered HTML with SwiftSoup selectors. Downloads Lightpanda on first run and calls `lightpanda fetch --dump html`.
- [MinatoAka/v-panda](https://github.com/MinatoAka/v-panda) - Puppeteer-style browser automation library for the V language. Drives Lightpanda over CDP and downloads a pinned, checksum-verified Lightpanda release on first launch.

## Resources
 
- [probably-not/lightpanda-wpt-analysis](https://github.com/probably-not/lightpanda-wpt-analysis) - Are We Lightpanda Yet? External tracking of web-platform-test conformance.
- [pleasedodisturb/web-agent-comparison](https://github.com/pleasedodisturb/web-agent-comparison) - Third-party reproducible benchmark of seven browser-automation MCP servers, including Lightpanda.
- [api-evangelist/lightpanda](https://github.com/api-evangelist/lightpanda) - Catalogue profile of Lightpanda, treating the CDP over WebSocket endpoint as the programmable surface, with APIs.json and MCP artifacts refreshed daily.
- [KemalG-u/karincaai-lightpanda-rehberi](https://github.com/KemalG-u/karincaai-lightpanda-rehberi) - Turkish getting-started guide covering which tasks suit Lightpanda and when to keep the Chrome path, with a self-run VPS A/B benchmark against Chrome and the raw data published.
- [fisheeplife-beep/cn-deploy-lightpanda](https://github.com/fisheeplife-beep/cn-deploy-lightpanda) - Unofficial Chinese deployment companion covering China-network installs, Docker, CDP smoke scripts, and common pitfalls.
- [triposat/browser-automation-bench](https://github.com/triposat/browser-automation-bench) - Benchmark comparing Playwright, Puppeteer, Selenium, WebDriver BiDi and Lightpanda.
- [laghoule/lightpanda_browser](https://github.com/laghoule/lightpanda_browser) - Helm chart deploying Lightpanda as a CDP and WebDriver server on Kubernetes.
- [Va55/lightpanda-static](https://github.com/Va55/lightpanda-static) - Fully static musl builds of Lightpanda for x86_64 and 32-bit x86, CI-built, reproducible and attested, with the i386 port patches and build recipe.
- [sidalit/lightpanda-snap](https://github.com/sidalit/lightpanda-snap) - Snap packaging for Lightpanda.
- [handsomejackson/lightpanda-zh](https://github.com/handsomejackson/lightpanda-zh) - Unofficial Chinese tutorial covering install, a first fetch, Puppeteer over CDP, and a memory comparison between Lightpanda and Chrome.
- [Ezra-Zhao/lightpanda-cheatsheet-es-pt](https://github.com/Ezra-Zhao/lightpanda-cheatsheet-es-pt) - One-page Lightpanda cheatsheet in Chinese, English, Spanish and Portuguese: fetch, serve, agent and mcp modes, CDP quickstart and install.
- [linmoxi33/lightpanda-cdp-noop-guard](https://github.com/linmoxi33/lightpanda-cdp-noop-guard) - Offline CI tool that checks CDP traces for methods Lightpanda accepts but silently ignores, with links to the upstream source.
- [KingOfKalk/devcontainer-features](https://github.com/KingOfKalk/devcontainer-features) - Collection of devcontainer features, including one that installs Lightpanda (CDP, fetch, MCP) with telemetry off.
- [Xavier577/lightpanda-scrapper-example](https://github.com/Xavier577/lightpanda-scrapper-example) - Web scraping examples with Lightpanda and Puppeteer, using the `@lightpanda/browser` npm package.
- [two-workspaces/lightpanda](https://github.com/two-workspaces/lightpanda) - Railway template that deploys Lightpanda behind a token gate, started with `--block-private-networks`.
- [arjunkomath/lightpanda-browser-railway](https://github.com/arjunkomath/lightpanda-browser-railway) - Railway deploy template running Lightpanda as a private CDP server with `lightpanda serve --advertise-host`, pinned to the latest stable release.
- [wgross19/fastcrw-aio](https://github.com/wgross19/fastcrw-aio) - Unraid container that runs fastCRW with a bundled Lightpanda renderer on internal port 9222.
- [wheat0r/lightpanda_docker_image](https://github.com/wheat0r/lightpanda_docker_image) - Third-party nightly Docker images of Lightpanda, built from the official Dockerfile.
- [EtanDct/browser-benchmark](https://github.com/EtanDct/browser-benchmark) - Benchmark of headless browsers and frameworks on anti-bot bypass, performance and fidelity. Lightpanda runs as a `lightpanda serve` CDP server driven by Puppeteer.
- [test-aitest/lightpanda-bench](https://github.com/test-aitest/lightpanda-bench) - Benchmark of Lightpanda against headless Chrome on 26 real pages (memory, time and network), with the method and scripts to rerun it.
- [talelboussetta/agent-browser-bench](https://github.com/talelboussetta/agent-browser-bench) - Benchmark of Playwright, Crawl4AI, Lightpanda 1.0.4 and agent-browser on a local test site, with a 1,000-navigation endurance run.
- [cognitive-unload/headless-browsers-vs-chrome](https://github.com/cognitive-unload/headless-browsers-vs-chrome) - Reproduction kit benchmarking Chrome, Obscura, Moli and Lightpanda on one fixed Kan board script and a 100-run shop-page memory test.
- [wolvever/browser-startup-lab](https://github.com/wolvever/browser-startup-lab) - Cold-start benchmark lab comparing Chrome for Testing, Chrome Headless Shell and Lightpanda through Puppeteer and agent-browser, with raw results and a cross-platform CI workflow.
- [anuxlab/AI_native_Brower_Engines](https://github.com/anuxlab/AI_native_Brower_Engines) - Benchmark suite on GitHub Actions that runs lightweight AI-native browser engines, including Lightpanda over CDP, through a difficulty ladder and breaking-point ramps against Chromium.
- [hajeesam/chrome-ringan](https://github.com/hajeesam/chrome-ringan) - Node.js benchmark comparing the idle and peak memory, cold fetch and CDP startup of Lightpanda, chrome-headless-shell and Chrome with "light" flags.
- [BeLazy167/browser-benchmark](https://github.com/BeLazy167/browser-benchmark) - Benchmark of browser tools for coding agents on seven tasks on a local test site, with scripted and model-driven runs. Runs Lightpanda as an engine through agent-browser.
- [wvw-labs/localAI](https://github.com/wvw-labs/localAI) - German tutorial for a local AI stack in Docker on llama.cpp with GPU acceleration. Lightpanda is installed in the llama image and offered to the model as an MCP tool through `lightpanda mcp`.
- [MaTriXy/browser-benchmarks](https://github.com/MaTriXy/browser-benchmarks) - Benchmark of Lightpanda 1.0.11, Blood Browser and Chromium on 15 live sites, a 933-page crawl and shopping automation, with raw records and scripts to rerun it.
- [gainflow-ai/real-web-browser-benchmark](https://github.com/gainflow-ai/real-web-browser-benchmark) - Benchmark of Lightpanda, Blood Browser, Chrome Headless Shell, Camoufox and plain HTTP on 30 live public pages, with scripts and raw results.
- [ranjancse26/wikipedia_lightpanda_benchmark](https://github.com/ranjancse26/wikipedia_lightpanda_benchmark) - Benchmark of Wikipedia scraping bandwidth and cost on 100 articles, recording every request over CDP from hosted Lightpanda through Kasaro residential proxies.
- [Lightpanda Browser](https://github.com/lightpanda-io/browser) - Lightpanda browser repo.
- [Lightpanda Docs](https://github.com/lightpanda-io/docs) - Documentation.
- [Lightpanda Demo](https://github.com/lightpanda-io/demo) - Demo repository with Puppeteer examples and benchmarks.
- [Lightpanda Cloud](https://console.lightpanda.io/) - Managed cloud service.
- [@lightpanda/browser](https://www.npmjs.com/package/@lightpanda/browser) - npm package.
- [Docker Image](https://hub.docker.com/r/lightpanda/browser) - Docker image.
- [Lightpanda Agent Skill](https://github.com/lightpanda-io/agent-skill) - Browser skill for OpenClaw AI agents.
- [Homebrew Tap](https://github.com/lightpanda-io/homebrew-browser) - Install Lightpanda via Homebrew on macOS.
 
---
 
## Contributing
 
Contributions are welcome! Please read the [contribution guidelines](contributing.md) first.
