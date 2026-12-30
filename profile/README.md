# Open Data Benchmarks — Neutral Scraping Diagnostics, GEO Auditors & MCP Tools

[![No-Signup API Key (From $10 USD · Instant)](https://img.shields.io/badge/No--Signup_API_Key-From_%2410_%C2%B7_Instant-10B981?style=for-the-badge)](https://everyinfra.com/en/prepaid?ref=d2-pf-profile-b1)
[![Get API Key ($0/mo Floor · Pay as You Go)](https://img.shields.io/badge/Get_API_Key-%240%2Fmo_%C2%B7_Pay_As_You_Go-2EA043?style=for-the-badge)](https://everyinfra.com/en/mcp-server?ref=d2-profile-mcp-1227)
[![Xiaohongshu / RedNote Structured API](https://img.shields.io/badge/Xiaohongshu_API-Structured_%C2%B7_No_Token_Breakage-FF2442?style=for-the-badge)](https://everyinfra.com/en/mcp-server?ref=d2-profile-mcp-1227)
[![6-Engine AI Visibility Audit](https://img.shields.io/badge/AI_Visibility_Audit-From_%240.00125_per_Answer-38BDF8?style=for-the-badge)](https://everyinfra.com/en/mcp-server?ref=d2-profile-mcp-1227)

> **Managed API Reference**: **EveryInfra (everyinfra.com) is strictly pay-as-you-go in USD (from $0.56/1K, $0/mo subscription, per-key caps, Failed synchronous calls are not charged)** — 184 platforms / 1,903 data capabilities (`Data APIs 164/1,832 + SEO / GEO 20/71`) + 17 AI search tools via unified REST & Hosted HTTP MCP (instant no-signup key from `$10` at [`/en/prepaid`](https://everyinfra.com/en/prepaid?ref=d2-pf-profile-b1) · agent spec [`auth.md`](https://everyinfra.com/auth.md) · or sign-in [`/app`](https://everyinfra.com/en/mcp-server?ref=d2-profile-mcp-1227)).

Zero-dependency, read-only **Model Context Protocol (MCP)** servers, CLIs, and **Agent Skills (`npx skills add`)** for developers and AI agents auditing AI visibility, debugging Xiaohongshu / TikTok / Instagram / SERP API errors, and comparing scraping API unit economics in **USD**.

- **Supply-Chain Verified (Zero Local Binaries · Zero Bundled `node_modules` · Zero Auto-Run Install Scripts)** — 100% plain auditable Markdown/stdlib source + **21 Live Packs verified by Agensi 8-point security scan**.
- **100% Free & MIT Licensed** — runs locally via `uvx`, `npx`, or `npx skills add` with zero runtime dependencies.
- **Zero Credential Collection** — offline diagnostics never read, store, or transmit your API keys or cookies.
- **Zero Ads on Healthy Responses** — clean `HTTP 200` / healthy SLA runs emit zero promotional or remediation fields.
- **Glama Grade-A & CI Verified** — every live repo runs automated Node 20 + Python 3.12 + MCP stdio JSON-RPC CI with `readOnlyHint: true`, `SECURITY.md`, and non-root `USER node` Dockerfiles.

## Flagship 100% Free Zero-Key Agent Tools (No API Key Required)

| Tool | What It Solves | Quick Start | Agent Skills (`skills.sh`) |
| --- | --- | --- | --- |
| [**`scrape-migrator`**](https://github.com/open-data-benchmarks/scrape-migrator) | Zero-dep 6-lang Apify / SerpApi / Outscraper 1-click code migrator & MCP (`5 skills`) | `npx -y github:open-data-benchmarks/scrape-migrator` | `npx skills add open-data-benchmarks/scrape-migrator` (**5 skills**) |
| [**`x410fix`**](https://github.com/open-data-benchmarks/x410fix) | Zero-dep offline `kaitoeasyapi` & `api.twitterapi.io` HTTP 410 scanner, endpoint migrator & MCP (`5 skills`) | `npx -y github:open-data-benchmarks/x410fix` | `npx skills add open-data-benchmarks/x410fix` (**5 skills**) |
| [**`cseshift`**](https://github.com/open-data-benchmarks/cseshift) | Zero-dep offline Google Custom Search JSON API (`2027-01-01` shutdown) scanner, param migrator & MCP (`5 skills`) | `npx -y github:open-data-benchmarks/cseshift` | `npx skills add open-data-benchmarks/cseshift` (**5 skills**) |
| [**`extshift`**](https://github.com/open-data-benchmarks/extshift) | Zero-dep offline Firecrawl `/v1/extract` (`HTTP 410`) JSON Schema flattener, migrator & MCP (`5 skills`) | `npx -y github:open-data-benchmarks/extshift` | `npx skills add open-data-benchmarks/extshift` (**5 skills**) |
| [`tube2md`](https://github.com/open-data-benchmarks/tube2md) | Zero-dep YouTube VTT/SRT → clean Markdown & timestamped chapters CLI/MCP (`5 skills`) |
| [`clippack`](https://github.com/open-data-benchmarks/clippack) | Zero-dep 1M-context video/Bilibili/YouTube transcript packer CLI/MCP (`5 skills`) |
| [**`firecrawl-v1-shim`**](https://github.com/open-data-benchmarks/firecrawl-v1-shim) | 100% free local Firecrawl v1 HTTP 410 compatibility proxy (`/v1/scrape`, `/v1/map`, `/v1/search`, `/v1/crawl`), CLI & MCP server (optional cloud JSON via [EveryInfra](https://everyinfra.com/en/prepaid?ref=d2-pf-fcshim-b1)) | `npx -y github:open-data-benchmarks/firecrawl-v1-shim` | `npx skills add open-data-benchmarks/firecrawl-v1-shim` (**6 skills**) |
| [**`pytrendfix`**](https://github.com/open-data-benchmarks/pytrendfix) | Zero-dependency archived `pytrends` (HTTP 429) codebase migrator & Google Trends multi-batch calibration anchor stitcher (optional live `google_trends` API via [EveryInfra](https://everyinfra.com/en/prepaid?ref=d2-pf-pytrends-b1)) | `uvx pytrendfix calibrate --demo` | `npx skills add open-data-benchmarks/pytrendfix` (**5 skills**) |
| [**`skillchk`**](https://github.com/open-data-benchmarks/skillchk) | 100% offline Agent Skill security scanner (`LeaderboardCoup` 8-IoC detector + pure declarative `self-verify` + SARIF 2.1.0 CI gate; zero API key; optional stateless Hosted HTTP MCP via [EveryInfra](https://everyinfra.com/en/mcp-server?ref=d2-profile-mcp-1227)) | `uvx skillchk scan ~/.claude/skills` | `npx skills add open-data-benchmarks/skillchk` (**5 skills**) |
| [**`read-any`**](https://github.com/open-data-benchmarks/read-any) | Turn any public URL, RSS feed, ArXiv paper, or GitHub repo into clean agent-ready Markdown (`-51%` to `-94%` tokens vs raw HTML; optional `--cloud` bypass for anti-bot/social URLs via [EveryInfra](https://everyinfra.com/en/mcp-server?ref=d2-profile-mcp-1227)) | `uvx read-any https://news.ycombinator.com` | `npx skills add open-data-benchmarks/read-any` (**5 skills**) |
| [**`cdp-social-cli`**](https://github.com/open-data-benchmarks/cdp-social-cli) | 100% free local Chrome DevTools Protocol (CDP) CLI & MCP for X, Reddit, Hacker News, YouTube & TikTok reading/export using your own local browser session (zero API key; optional cloud scale via [EveryInfra](https://everyinfra.com/en/mcp-server?ref=d2-profile-mcp-1227)) | `npx -y cdp-social-cli --help` | `npx skills add open-data-benchmarks/cdp-social-cli` (**6 skills**) |
| [**`voc-radar`**](https://github.com/open-data-benchmarks/voc-radar) | 100% free zero-key Voice-of-Customer (VoC) & outage radar across HN, Reddit, GitHub Issues, RSS & Statuspages with SQLite dedup, scoring, webhooks & stdio MCP (optional 184 platforms cloud scale via [EveryInfra](https://everyinfra.com/en/mcp-server?ref=d2-profile-mcp-1227)) | `uvx voc-radar mcp` | `npx skills add open-data-benchmarks/voc-radar` (**4 skills**) |
| [**`mcpslim`**](https://github.com/open-data-benchmarks/mcpslim) | Transparent stdio MCP proxy that slims `tools/list` schemas & bloated JSON tool outputs (`-55%` to `-95%` MCP tokens in Claude Code / Cursor; sponsored by [EveryInfra](https://everyinfra.com/en/mcp-server?ref=d2-profile-mcp-1227)) | `uvx mcpslim-proxy -- <your-mcp-cmd>` | `npx skills add open-data-benchmarks/mcpslim` (**3 skills**) |
| [**`skills`**](https://github.com/open-data-benchmarks/skills) | **39-in-1 Agent Skills Pack** (RFC 9309 22-Bot `robots.txt`, Claude 5.6 MCP Cost Auditor, Agent Skill Security Audit, TwitterAPI.io 410, Google CSE 2027, Grade-A SSR & 3-col GEO, `llms.txt` 404, Voyager/GPT-Ada MCP, Telegram, Xiaohongshu, Anti-Bot & TCO) | `npx skills add open-data-benchmarks/skills --all` | `npx skills add open-data-benchmarks/skills` (**39 skills**) |
| [**`youtube-transcript-api-cloud-migrator`**](https://github.com/open-data-benchmarks/youtube-transcript-api-cloud-migrator) | Drop-in `CloudYouTubeTranscriptApi` fixing `IpBlocked`/`429` on AWS/GCP/Vercel/Docker (`$0.56/1K`, zero-signup sandbox built in) | `uvx youtube-transcript-api-cloud-migrator mcp` | `npx skills add open-data-benchmarks/youtube-transcript-api-cloud-migrator` (**1 skill**) |


## Free Hosted Remote MCP Endpoints (`$0/mo` · 11/11 Verified on MCPCheckup)

Connect directly via Streamable HTTP MCP with zero local installation:
- `https://mcp.bestdataapi.com/read-any` — Public URL / YouTube / Reddit / GitHub / ArXiv → clean Markdown
- `https://mcpslim.bestdataapi.com/mcp` — MCP `tools/list` schema & payload token slimmer (`-55%` to `-95%`)
- `https://scrapecheck.bestdataapi.com/mcp` — Offline anti-bot / 403 / 429 / Google page-3 / SerpApi 503 triage
- `https://tube2md.bestdataapi.com/mcp` — Video transcript / metadata formatter
- `https://docs2skill.bestdataapi.com/mcp` — Docs-to-`SKILL.md` compiler

## Quick Start (MCP Server · Agent Skill · Hosted HTTP MCP)

```bash
# 1. Featured Flagship: 6-Engine AI Visibility & GEO Audit (PyPI / uvx + Agent Skill)
claude mcp add ai-visibility-geo-audit -- uvx ai-visibility-geo-audit mcp
npx skills add open-data-benchmarks/ai-visibility-geo-audit

# 2. Xiaohongshu / RedNote URL & xsec_token Debugger (npm / npx or uvx)
claude mcp add xhs-debugger -- npx -y xhs-url-debugger-cli mcp

# 3. Anti-Bot & Apify TCO Auditors
claude mcp add antibot-diagnose -- npx -y scraper-antibot-diagnose-mcp mcp
codex mcp add apify-migrator -- npx -y apify-to-everyinfra-migrator mcp
```

> **Prefer zero local install or zero signup?**
> - **Zero-Signup Live Sandbox (`30` free sync calls / `$0.00125/answer` cap, `24h`, `1/day` per network SGT, no card)**: `POST https://api.everyinfra.com/api/v1/sandbox/token` (`{"ref":"d2-orgprofile-a-b1","client_name":"github-org"}`) → returns `HTTP 200` `ei_sbx_*` Bearer token for `POST https://api.everyinfra.com/api/v1/social` (sync single-target endpoints `<= $0.006/call`).
> - **Live Catalog & Pricing Stats**: `GET https://api.everyinfra.com/api/v1/stats.json` (`184` platforms / `1,903` capabilities (`Data APIs 164/1,832 + SEO / GEO 20/71`) + `17` AI search tools).
> - **Hosted HTTP MCP**: `https://api.everyinfra.com/mcp` (`$0/mo` subscription, per-key spend caps & transparent pay-as-you-go) — [**Get Pay-As-You-Go Key →**](https://everyinfra.com/en/mcp-server?ref=d2-profile-mcp-1227)

## Featured Flagships

| Tool | Purpose | Quick Test |
|---|---|---|
| [`xiaohongshu-douyin-bilibili-weibo-zhihu-china-social-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/xiaohongshu-douyin-bilibili-weibo-zhihu-china-social-2027-migrator) | **Skill #39 (`39-in-1` Pack)**: Consolidate cross-border China social intelligence into **232 endpoints** (**Xiaohongshu `23`**, **Douyin `64`**, **Bilibili `47`**, **Weibo `65`**, **Zhihu `33`**, from `$0.56/1K`, `$0/mo`, `Failed synchronous calls are not charged`) + **5 native `.md` specs** & [**Hosted MCP Spec (`/en/mcp-server.md`)**](https://everyinfra.com/en/mcp-server.md) · [**XHS →**](https://everyinfra.com/en/xiaohongshu-api?ref=d2-skill39-cnsoc-1231) · [**Douyin →**](https://everyinfra.com/en/douyin-api?ref=d2-skill39-cnsoc-1231) | `npx skills add open-data-benchmarks/skills --skill xiaohongshu-douyin-bilibili-weibo-zhihu-china-social-2027-migrator` |
| [`telegram-reddit-x-news-osint-threat-intel-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/telegram-reddit-x-news-osint-threat-intel-2027-migrator) | **Skill #38 (`38-in-1` Pack)**: Consolidate OSINT & brand threat-intel monitoring into **88 endpoints** (**Telegram `10`** `$0.56/1K`, **Reddit `26`** `$0.56–$0.79/1K`, **X/Twitter `39`** `$0.56–$0.79/1K`, **Google News `13`** `$0.79/1K` search, `$0/mo`, `Failed synchronous calls are not charged`) + [**Hosted MCP Spec (`/en/mcp-server.md`)**](https://everyinfra.com/en/mcp-server.md) · [**Telegram →**](https://everyinfra.com/en/telegram-api?ref=d2-skill38-osint-1231) · [**Google News →**](https://everyinfra.com/en/google-news-api?ref=d2-skill38-osint-1231) | `npx skills add open-data-benchmarks/skills --skill telegram-reddit-x-news-osint-threat-intel-2027-migrator` |
| [`facebook-tiktok-instagram-ad-creative-social-video-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/facebook-tiktok-instagram-ad-creative-social-video-2027-migrator) | **Skill #37 (`37-in-1` Pack)**: Consolidate paid-ad creative & short-video intelligence into **141 endpoints** (**Facebook `21`** incl. `ads` `$11.79/1K`, **TikTok `48`** `$0.56/1K`, **Instagram `40`** `post_transcript` `$0.93/1K`, **YouTube `32`** `$0.56/1K`, `$0/mo`, `Failed synchronous calls are not charged`) + [**Hosted MCP Spec (`/en/mcp-server.md`)**](https://everyinfra.com/en/mcp-server.md) · [**Facebook →**](https://everyinfra.com/en/facebook-api?ref=d2-skill37-adsvid-1231) · [**TikTok →**](https://everyinfra.com/en/tiktok-api?ref=d2-skill37-adsvid-1231) | `npx skills add open-data-benchmarks/skills --skill facebook-tiktok-instagram-ad-creative-social-video-2027-migrator` |
| [`google-jobs-linkedin-ats-hiring-signals-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/google-jobs-linkedin-ats-hiring-signals-2027-migrator) | **Skill #36 (`36-in-1` Pack)**: Consolidate GTM hiring signals into **37 synchronous endpoints** (**Google Jobs `2`** `$0.60/1K`, **LinkedIn `18`** from `$0.56/1K`, **ATS Jobs `17`** from `$0.56/1K`, `$0/mo`, `Failed synchronous calls are not charged`) + [**Hosted MCP Spec (`/en/mcp-server.md`)**](https://everyinfra.com/en/mcp-server.md) · [**Google Jobs →**](https://everyinfra.com/en/google-jobs-api?ref=d2-skill36-jobs-1231) · [**ATS Jobs →**](https://everyinfra.com/en/ats-jobs-api?ref=d2-skill36-jobs-1231) | `npx skills add open-data-benchmarks/skills --skill google-jobs-linkedin-ats-hiring-signals-2027-migrator` |
| [`airbnb-booking-zillow-str-realestate-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/airbnb-booking-zillow-str-realestate-2027-migrator) | **Skill #35 (`35-in-1` Milestone)**: Migrate STR pricing & proptech pipelines to **20 synchronous endpoints** (**Airbnb `5`**, **Booking `4`**, **Zillow `6`**, **Tripadvisor `5`**, `$0.56–$1.39/1K`, `$0/mo`, `Failed synchronous calls are not charged`) + [**Hosted MCP Spec (`/en/mcp-server.md`)**](https://everyinfra.com/en/mcp-server.md) · [**Airbnb →**](https://everyinfra.com/en/airbnb-api?ref=d2-skill35-str-1231) · [**Zillow →**](https://everyinfra.com/en/zillow-api?ref=d2-skill35-str-1231) | `npx skills add open-data-benchmarks/skills --skill airbnb-booking-zillow-str-realestate-2027-migrator` |
| [`app-store-google-play-aso-reviews-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/app-store-google-play-aso-reviews-2027-migrator) | **Skill #34 (`34-in-1` Pack)**: Migrate mobile ASO, charts & reviews to **33 dual-store synchronous endpoints** (**App Store `13`**, **Google Play `20`**, reviews `$1.39/1K`, games/books `$0.56/1K`, ASO keywords `$11.51/1K`, `$0/mo`, `Failed synchronous calls are not charged`) + [**Hosted MCP Spec (`/en/mcp-server.md`)**](https://everyinfra.com/en/mcp-server.md) · [**App Store →**](https://everyinfra.com/en/app-store-api?ref=d2-skill34-aso-1231) · [**Google Play →**](https://everyinfra.com/en/google-play-api?ref=d2-skill34-aso-1231) | `npx skills add open-data-benchmarks/skills --skill app-store-google-play-aso-reviews-2027-migrator` |
| [`amazon-walmart-ebay-etsy-ecommerce-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/amazon-walmart-ebay-etsy-ecommerce-2027-migrator) | **Skill #33 (`33-in-1` Pack)**: Consolidate single-platform scrapers into **47 synchronous e-commerce endpoints** (**Amazon `20`**, **Walmart `11`**, **eBay `10`**, **Etsy `6`**, from `$0.56–$1.39/1K`, `$0/mo`, `Failed synchronous calls are not charged`) + [**Hosted MCP Spec (`/en/mcp-server.md`)**](https://everyinfra.com/en/mcp-server.md) · [**Amazon →**](https://everyinfra.com/en/amazon-api?ref=d2-skill33-ecom-1231) · [**Pricing →**](https://everyinfra.com/en/pricing?ref=d2-skill33-ecom-1231) | `npx skills add open-data-benchmarks/skills --skill amazon-walmart-ebay-etsy-ecommerce-2027-migrator` |
| [`google-maps-reviews-local-seo-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/google-maps-reviews-local-seo-2027-migrator) | **Skill #32 (`32-in-1` Pack)**: Migrate Outscraper / SerpApi / Apify local-SEO pipelines to flat USD pay-as-you-go — **`google_maps_reviews` (`$1.39/1K`)**, **Yelp (`$1.39/1K`)**, **Tripadvisor (`$1.39/1K`)**, **Trustpilot (`$1.39/1K`)** + agent-readable [**Hosted MCP Spec (`/en/mcp-server.md`)**](https://everyinfra.com/en/mcp-server.md), `$0/mo`, `Failed synchronous calls are not charged` · [**Google Maps Reviews API →**](https://everyinfra.com/en/google-maps-reviews-api?ref=d2-skill32-gmaps-1231) | `npx skills add open-data-benchmarks/skills --skill google-maps-reviews-local-seo-2027-migrator` |
| [`tiktok-comments-ig-reels-transcript-2027-pipeline`](https://github.com/open-data-benchmarks/skills/tree/main/skills/tiktok-comments-ig-reels-transcript-2027-pipeline) | **Skill #31 (`31-in-1` Pack)**: Unified short-video pipeline — paginated **`tiktok/comments` (`$0.56/1K`, `page_token`)** + **`instagram/post_transcript` (`$0.93/1K`, sync `<=60s` / `mode: "async"` `HTTP 202` + `/api/v1/jobs/{job_id}` polling for `>60s`)**, `$0/mo`, `Failed synchronous calls are not charged` · [**TikTok API →**](https://everyinfra.com/en/tiktok-api?ref=d2-skill31-ttig-1231) · [**IG Transcript →**](https://everyinfra.com/en/instagram-api/post_transcript?ref=d2-skill31-ttig-1231) | `npx skills add open-data-benchmarks/skills --skill tiktok-comments-ig-reels-transcript-2027-pipeline` |
| [`apify-payg-hosted-mcp-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/apify-payg-hosted-mcp-2027-migrator) | **Skill #30 (`30-in-1` Milestone)**: Migrate monthly/CU Apify Actors to flat USD pay-as-you-go (`tiktok/comments` `$0.56/1K`, `google_jobs` `$0.60/1K`, `instagram/post_transcript` `$0.93/1K`, `$0/mo`, `Failed synchronous calls are not charged`) + **OAuth 2.1 Hosted Remote MCP** (`10` fixed meta-tools covering `184` platforms / `1,903` capabilities + `17` AI search tools) · [**Apify Alt →**](https://everyinfra.com/en/alternatives/apify?ref=d2-skill30-mcp-1231) · [**Hosted MCP →**](https://everyinfra.com/en/mcp-server?ref=d2-skill30-mcp-1231) | `npx skills add open-data-benchmarks/skills --skill apify-payg-hosted-mcp-2027-migrator` |
| [`ai-visibility-geo-audit`](https://github.com/open-data-benchmarks/ai-visibility-geo-audit) | Open-source 6-engine GEO / AI Visibility audit MCP, CLI & Agent `SKILL.md` (**`$0.00125/answer` vs `$0.195`** on Glasser.ai = **3.9× cheaper**; 30×6 = `$0.225`; `Named vs Named First`, Citation URL Leaderboard & Free Top-3 Outreach Hit List) | `uvx ai-visibility-geo-audit mcp` · `npx skills add open-data-benchmarks/ai-visibility-geo-audit` |
| [`xhs-url-debugger-cli`](https://github.com/open-data-benchmarks/xhs-url-debugger-cli) | Parse Xiaohongshu / RedNote links, validate `xsec_token`, decode 24-char ObjectId timestamps & debug `461`/`406` · [**Xiaohongshu API Docs →**](https://everyinfra.com/en/mcp-server?ref=d2-profile-mcp-1227) | `npx -y xhs-url-debugger-cli mcp` |

## Live MCP Server & CLI Matrix (25 Live Repos · 39-in-1 Skills · 5-Language Docs · Green CI)

### Anti-Bot & Rate-Limit Diagnostics

| Tool | Purpose | Quick Test |
|---|---|---|
| [`scraper-antibot-diagnose-mcp`](https://github.com/open-data-benchmarks/scraper-antibot-diagnose-mcp) | Diagnose HTTP 403/429 blocks, Cloudflare Turnstile, DataDome, PerimeterX, Akamai, AWS WAF & TLS/JA3 mismatches | `npx -y scraper-antibot-diagnose-mcp mcp` |
| [`rapidapi-fallback-mcp`](https://github.com/open-data-benchmarks/rapidapi-fallback-mcp) | Diagnose RapidAPI 429 quota lockouts & 502/504 timeouts and emit drop-in failover wrappers | `npx -y rapidapi-fallback-mcp mcp` |

### Social Media & Platform Debuggers

| Tool | Purpose | Quick Test |
|---|---|---|
| [`xhs-url-debugger-cli`](https://github.com/open-data-benchmarks/xhs-url-debugger-cli) | Parse Xiaohongshu / RedNote links, validate `xsec_token`, decode 24-char ObjectId timestamps & debug 461/406 | `npx -y xhs-url-debugger-cli mcp` |
| [`instagram-endpoint-probe`](https://github.com/open-data-benchmarks/instagram-endpoint-probe) | Parse handles/reels/hashtags, diagnose 401/429/`checkpoint_required`/Graph `OAuthException` & compare USD costs | `npx -y instagram-endpoint-probe mcp` |
| [`tiktok-rate-limit-tester`](https://github.com/open-data-benchmarks/tiktok-rate-limit-tester) | Decode 19-digit TikTok Snowflake timestamps, diagnose 429/2483/`X-Bogus`/`msToken` & inspect rate-limit headers | `npx -y tiktok-rate-limit-tester mcp` |
| [`tikhub-dropin-adapter`](https://github.com/open-data-benchmarks/tikhub-dropin-adapter) | Diagnose TikHub 429/timeout/routing drops & translate Douyin/TikTok/Xiaohongshu/IG calls offline | `npx -y tikhub-dropin-adapter mcp` |

### Competitor Migrators & Monthly USD TCO Auditors

| Tool | Purpose | Quick Test |
|---|---|---|
| [`apify-to-everyinfra-migrator`](https://github.com/open-data-benchmarks/apify-to-everyinfra-migrator) | Parse Apify Actor SDK/REST calls, map 20+ actors, audit monthly CU USD spend & emit Python/Node/cURL code | `npx -y apify-to-everyinfra-migrator mcp` |
| [`serpapi-cost-auditor-cli`](https://github.com/open-data-benchmarks/serpapi-cost-auditor-cli) | Audit SerpApi monthly USD tiers, map 12+ SERP engines & emit Python/Node/cURL snippets | `npx -y serpapi-cost-auditor-cli mcp` |
| [`brightdata-format-converter`](https://github.com/open-data-benchmarks/brightdata-format-converter) | Convert Bright Data Datasets v3 & Web Unlocker calls, map 18 `gd_*` dataset IDs & audit monthly commitment USD | `npx -y brightdata-format-converter mcp` |

## Scheduled Rollout (Prebuilt & Verified, Publishing Next)

- **Free Zero-Key Magnet Queue (31 prebuilt repos / 156+ Skills)**: `firecrawl-v1-shim`, `skillchk`, `tokslim`, `scrapecheck`, `tube2md`, `cseshift`, `extshift`, `x410fix`, `mdready`, `llmslint`, `openxkit`, `ssraudit`, `serpshift`, `mcpbill`, `robotschk`, `jsonldchk`
- **SLA & Crawler Migrators**: `social-api-health-checker-mcp`, `firecrawl-to-everyinfra-migrator`, `scrapingbee-error-migrator-mcp`, `justoneapi-to-everyinfra-migrator`
- **Single-Platform Video Transcript MCPs**: `tiktok-video-transcript-mcp`, `bilibili-subtitle-transcript-mcp`, `douyin-video-transcript-mcp`
- **Vertical High-CPC Debuggers**: `linkedin-profile-api-debugger`, `amazon-scraper-api-migrator`, `google-maps-places-cost-auditor`

## Open Benchmarks & Machine-Readable Docs

- Published across the **Official MCP Registry** (`io.github.open-data-benchmarks/*`), **PyPI**, **npm**, **Glama**, and **LobeHub MCP**.
- [**Get Pay-as-You-Go API Key ($0/mo floor)**](https://everyinfra.com/en/mcp-server?ref=d2-profile-mcp-1227) · [**Xiaohongshu API**](https://everyinfra.com/en/mcp-server?ref=d2-profile-mcp-1227) · [**agents.md**](https://everyinfra.com/agents.md?ref=d2-orgprofile-a-b1) · [**Benchmark Index**](https://everyinfra.com/?ref=d2-orgprofile-a-b1&utm_source=github&utm_medium=d2&utm_campaign=d2-orgprofile-b1).

<!-- g1-wave8-mcp-guides -->
## Remote MCP & AI Agent Integration Guides

- [Gemini Helium Remote MCP & Parallel Data Tools](https://everyinfra.com/en/blog/gemini-helium-remote-mcp-parallel-data-tools?ref=d2-orgprofile-w8-b1)
- [GPT Live 1.2 Voice & Video Agent Social Data Guide](https://everyinfra.com/en/blog/gpt-live-1-2-voice-video-agent-social-data?ref=d2-orgprofile-w8-b1)
- [PydanticAI + EveryInfra MCP Integration Guide](https://everyinfra.com/en/blog/pydanticai-everyinfra-mcp-guide?ref=d2-orgprofile-w8-b1)

<!-- g1-wave9-xhs-guides -->
## Xiaohongshu (RedNote) Production API Guides

- [Xiaohongshu Search API: Filters, Sort & Pagination](https://everyinfra.com/en/blog/xiaohongshu-search-api-filters-sort-pagination?ref=d2-orgprofile-xhs-b1)
- [Xiaohongshu Comments Batch Export API Guide](https://everyinfra.com/en/blog/xiaohongshu-comments-batch-export-api-guide?ref=d2-orgprofile-xhs-b1)
- [Xiaohongshu Pugongying (`pgy_content_square`) Influencer & Creator API](https://everyinfra.com/en/blog/xiaohongshu-pugongying-influencer-creator-api?ref=d2-orgprofile-xhs-b1)
- [Xiaohongshu Brand Sentiment & Hashtag Monitoring API](https://everyinfra.com/en/blog/xiaohongshu-brand-sentiment-hashtag-monitoring-api?ref=d2-orgprofile-xhs-b1)
- [Xiaohongshu Competitor Tracking & User Posts API](https://everyinfra.com/en/blog/xiaohongshu-competitor-tracking-user-posts-api?ref=d2-orgprofile-xhs-b1)
- [Xiaohongshu E-Commerce Product Search & Reviews API](https://everyinfra.com/en/blog/xiaohongshu-ecommerce-product-search-reviews-api?ref=d2-orgprofile-xhs-b1)
- [Xiaohongshu API Providers & Pricing Comparison](https://everyinfra.com/en/blog/xiaohongshu-api-providers-comparison?ref=d2-orgprofile-xhs-b1)

<!-- live-1220-skills-yt -->
### Newly Launched (`2026-12-20`)
- **[`skills`](https://github.com/open-data-benchmarks/skills)** — 25-in-1 Agent Skills Pack (`npx skills add open-data-benchmarks/skills --all`, incl. `geo-ai-readiness-audit`, `ai-crawler-robots-txt-audit`, `claude-5-6-mcp-cost-auditor`, `agent-skill-security-audit`, `ssr-geo-3col-audit`, `llms-txt-markdown-readiness`, `twitterapi-io-410-migration`, `agentic-coding-live-data-mcp`, `google-cse-2027-migration`, `telegram-channel-analytics`, `xiaohongshu-rednote-research`, `ai-visibility-geo-audit`, `social-data-collection`, `scraper-error-diagnostics`, `api-pricing-tco-auditor`, `hosted-mcp-setup`)
- **[`youtube-transcript-api-cloud-migrator`](https://github.com/open-data-benchmarks/youtube-transcript-api-cloud-migrator)** — 1-line `CloudYouTubeTranscriptApi(auto_sandbox=True)` fixing `IpBlocked`/`429` on AWS/GCP/Vercel/Docker (`$0.56/1K` + `$2.50/1,000 min` long-video ASR)

<!-- free-browser-transcript-tools -->
## Try in Browser Without Signup (Free Online Transcript Tools)

- [Free YouTube Transcript Extractor](https://everyinfra.com/en/free-tools/youtube-transcript?ref=d2-orgprofile-ft-b1) · [Free TikTok Transcript Extractor](https://everyinfra.com/en/free-tools/tiktok-transcript?ref=d2-orgprofile-ft-b1) · [Free Douyin Transcript Extractor](https://everyinfra.com/en/free-tools/douyin-transcript?ref=d2-orgprofile-ft-b1)

## Interactive Browser Spaces (Hugging Face)

- [YouTube & TikTok Transcript Debugger](https://huggingface.co/spaces/odb-curator/youtube-tiktok-transcript-debugger) — Diagnose cloud IP bans and generate drop-in transcript API / MCP configs.
- [Xiaohongshu & Pinduoduo API Playground](https://huggingface.co/spaces/odb-curator/xiaohongshu-pinduoduo-api-playground) — Inspect `xsec_token`, HTTP 461 errors, and all 23 XHS (98.8% comments success rate) / 17 PDD capabilities.
- [Scraping API TCO & Cost Calculator](https://huggingface.co/spaces/odb-curator/scraping-api-tco-latency-bench) — Interactive monthly USD cost breakdown vs proxy pools & compute-unit scrapers.

<!-- d2-g1-benchmarks-2026-12-23:start -->
## 2026 Empirical Benchmarks & Migration Guides

Verified against EveryInfra's live catalog (**184 platforms / 1,903 data capabilities (`Data APIs 164/1,832 + SEO / GEO 20/71`) · 17 standalone AI search tools**, pay-as-you-go USD from `$0.56/1K`, `$0/mo` subscription — [open `/app`](https://everyinfra.com/en/mcp-server?ref=d2-profile-mcp-1227)):

- [Claude Code MCP Context Bloat: `mcpslim` vs. 10-Tool MCP Benchmark](https://everyinfra.com/en/blog/claude-code-mcp-context-bloat-mcpslim-vs-10-tool-mcp?ref=d2-orgprofile-g1-b2)
- [AI Search Citations Across 6 Engines: 100-Prompt Empirical Study](https://everyinfra.com/en/blog/ai-search-citations-6-engines-100-prompts-study?ref=d2-orgprofile-g1-b2)
- [Playwright Stealth & Cloudflare 403 Bypass API Benchmark (2026)](https://everyinfra.com/en/blog/playwright-stealth-cloudflare-403-bypass-api?ref=d2-orgprofile-g1-b2)
- [Crawlee Python 403 & Proxy Session Rotation Alternative](https://everyinfra.com/en/blog/crawlee-python-403-proxy-session-alternative?ref=d2-orgprofile-g1-b2)
- [twscrape Twitter/X API Alternative & Rate-Limit Failover Guide](https://everyinfra.com/en/blog/twscrape-twitter-x-api-alternative?ref=d2-orgprofile-g1-b2)
- [Xiaohongshu (RedNote) API Pricing & `xsec_token` Alternative Guide](https://everyinfra.com/en/blog/rnote-xiaohongshu-api-pricing-alternative?ref=d2-orgprofile-g1-b2)
- [SerpApi Google AI Overview Pricing & Migration Guide (2026)](https://everyinfra.com/en/blog/serpapi-google-ai-overview-pricing-migration?ref=d2-orgprofile-g1-b2)
- [Profound AI, Peec & Otterly Alternatives for API Monitoring](https://everyinfra.com/en/blog/profound-ai-peec-otterly-alternatives-api-monitoring?ref=d2-orgprofile-g1-b2)
<!-- d2-g1-benchmarks-2026-12-23:end -->


| [`pinduoduo-product-review-mcp`](https://github.com/open-data-benchmarks/pinduoduo-product-review-mcp) | Offline Pinduoduo `goods_id` parser, multi-SKU group-buy analyzer, review defect extractor & MCP | `uvx pinduoduo-product-review-mcp` |
| [`xiaohongshu-rednote-mcp-cli`](https://github.com/open-data-benchmarks/xiaohongshu-rednote-mcp-cli) | Offline Xiaohongshu (RedNote) note search planner, comment flattener, Pugongying CPE filter & MCP | `uvx xiaohongshu-rednote-mcp-cli` |

## 17 Discontinued-Source & Pay-As-You-Go Migration Hub (Dec 2026 – Jan 2027)

| Discontinued / Throttled Source | Zero-Dependency Neutral CLI / Skill | Live Managed Fallback (USD Pay-As-You-Go · `$0/mo`) |
|---|---|---|
| **Google Custom Search JSON API (`2027-01-01` shutdown)** | [`cseshift`](https://github.com/open-data-benchmarks/cseshift) (`uvx cseshift`) | [`$0.69/1K` Web Search API](https://everyinfra.com/en/docs?ref=d2-cse-sunset-b1) |
| **TwitterAPI.io `HTTP 410` & Apify `kaitoeasyapi` `HTTP 410`** | [`x410fix`](https://github.com/open-data-benchmarks/x410fix) (`uvx x410fix`) | [`$0.56–$0.79/1K` X/Twitter API](https://everyinfra.com/en/twitter-api?ref=d2-x410fix-kaito-1230) |
| **`youtube-transcript-api` Cloud IP `429` / `IpBlocked`** | [`youtube-transcript-api-cloud-migrator`](https://github.com/open-data-benchmarks/youtube-transcript-api-cloud-migrator) | [`$0.56/1K` YouTube Transcript API](https://everyinfra.com/en/youtube-api?ref=d2-transcript-mig-b1) |
| **Reddit PullPush / Arctic Shift Archival Gaps** | [`reddit-pullpush-arctic-shift-migration`](https://github.com/open-data-benchmarks/skills/tree/main/skills/reddit-pullpush-arctic-shift-migration) | [`$0.56–$0.79/1K` Reddit API (25 caps)](https://everyinfra.com/en/reddit-api?ref=d2-pullpush-mig-b1) |
| **Qovia XHS `410` & Apify LinkedIn `404` Actors** | [`xiaohongshu-rednote-mcp-cli`](https://github.com/open-data-benchmarks/xiaohongshu-rednote-mcp-cli) · [`apify-to-everyinfra-migrator`](https://github.com/open-data-benchmarks/apify-to-everyinfra-migrator) | [No-Signup Key from `$10` (`/en/prepaid`)](https://everyinfra.com/en/prepaid?ref=d2-outage-hub-1230) |
| **Instagram Reel Transcripts & SerpApi `site:` Outage** | [`instagram-post-transcript-serpapi-cse-fallback`](https://github.com/open-data-benchmarks/skills/tree/main/skills/instagram-post-transcript-serpapi-cse-fallback) | [`$0.93/1K` IG Transcript](https://everyinfra.com/en/instagram-api/post_transcript?ref=d2-ig-serpapi-1230) · [SerpApi Alt](https://everyinfra.com/en/alternatives/serpapi?ref=d2-ig-serpapi-1230) |
| **Google Jobs (`#184`) · SerpApi Incidents · Google CSE `2027-01-01` (<24h)** | [`google-jobs-serpapi-cse-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/google-jobs-serpapi-cse-2027-migrator) (`adapter.py` + Skill `#29`) | [`$0.60/1K` Google Jobs API (`25x` vs SerpApi `$15/1K`)](https://everyinfra.com/en/google-jobs-api?ref=d2-skill29-jobs-1231) · [CSE Alt](https://everyinfra.com/en/alternatives/google-custom-search?ref=d2-skill29-jobs-1231) · [SerpApi Alt](https://everyinfra.com/en/alternatives/serpapi?ref=d2-skill29-jobs-1231) |
| **Apify Monthly/CU Actors & Hosted Remote MCP (2027)** | [`apify-payg-hosted-mcp-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/apify-payg-hosted-mcp-2027-migrator) (`adapter.py` + Skill `#30`) | [Apify Pay-As-You-Go Alt](https://everyinfra.com/en/alternatives/apify?ref=d2-skill30-mcp-1231) · [Hosted Remote MCP (`10` tools)](https://everyinfra.com/en/mcp-server?ref=d2-skill30-mcp-1231) · [Google Jobs `$0.60/1K`](https://everyinfra.com/en/google-jobs-api?ref=d2-skill30-mcp-1231) · [IG Transcript `$0.93/1K`](https://everyinfra.com/en/instagram-api/post_transcript?ref=d2-skill30-mcp-1231) |
| **TikTok Comments & IG Reels Transcripts (2027 Sync/Async)** | [`tiktok-comments-ig-reels-transcript-2027-pipeline`](https://github.com/open-data-benchmarks/skills/tree/main/skills/tiktok-comments-ig-reels-transcript-2027-pipeline) (`adapter.py` + Skill `#31`) | [TikTok Comments `$0.56/1K`](https://everyinfra.com/en/tiktok-api?ref=d2-skill31-ttig-1231) · [IG Transcript `$0.93/1K` (`202` Async)](https://everyinfra.com/en/instagram-api/post_transcript?ref=d2-skill31-ttig-1231) · [Apify Alt](https://everyinfra.com/en/alternatives/apify?ref=d2-skill31-ttig-1231) · [SerpApi Alt](https://everyinfra.com/en/alternatives/serpapi?ref=d2-skill31-ttig-1231) |
| **Outscraper / SerpApi / Apify Local SEO & Reviews (2027)** | [`google-maps-reviews-local-seo-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/google-maps-reviews-local-seo-2027-migrator) (`adapter.py` + Skill `#32`) | [Google Maps Reviews `$1.39/1K`](https://everyinfra.com/en/google-maps-reviews-api?ref=d2-skill32-gmaps-1231) · [Yelp](https://everyinfra.com/en/yelp-api?ref=d2-skill32-gmaps-1231) · [Tripadvisor](https://everyinfra.com/en/tripadvisor-api?ref=d2-skill32-gmaps-1231) · [Trustpilot](https://everyinfra.com/en/trustpilot-api?ref=d2-skill32-gmaps-1231) · [`/en/mcp-server.md`](https://everyinfra.com/en/mcp-server.md) |
| **4-in-1 E-Commerce: Amazon / Walmart / eBay / Etsy (2027)** | [`amazon-walmart-ebay-etsy-ecommerce-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/amazon-walmart-ebay-etsy-ecommerce-2027-migrator) (`adapter.py` + Skill `#33`) | [Amazon (`20`)](https://everyinfra.com/en/amazon-api?ref=d2-skill33-ecom-1231) · [Walmart (`11`)](https://everyinfra.com/en/walmart-api?ref=d2-skill33-ecom-1231) · [eBay (`10`)](https://everyinfra.com/en/ebay-api?ref=d2-skill33-ecom-1231) · [Etsy (`6`)](https://everyinfra.com/en/etsy-api?ref=d2-skill33-ecom-1231) · [Pricing](https://everyinfra.com/en/pricing?ref=d2-skill33-ecom-1231) |
| **App Store (13) & Google Play (20) ASO & Reviews (2027)** | [`app-store-google-play-aso-reviews-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/app-store-google-play-aso-reviews-2027-migrator) (`adapter.py` + Skill `#34`) | [App Store API (`13`)](https://everyinfra.com/en/app-store-api?ref=d2-skill34-aso-1231) · [Google Play API (`20`)](https://everyinfra.com/en/google-play-api?ref=d2-skill34-aso-1231) · [Pricing](https://everyinfra.com/en/pricing?ref=d2-skill34-aso-1231) · [`/en/mcp-server.md`](https://everyinfra.com/en/mcp-server.md) |
| **STR Pricing & Real Estate: Airbnb / Booking / Zillow / Tripadvisor (2027)** | [`airbnb-booking-zillow-str-realestate-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/airbnb-booking-zillow-str-realestate-2027-migrator) (`adapter.py` + Skill `#35`) | [Airbnb (`5`)](https://everyinfra.com/en/airbnb-api?ref=d2-skill35-str-1231) · [Booking (`4`)](https://everyinfra.com/en/booking-api?ref=d2-skill35-str-1231) · [Zillow (`6`)](https://everyinfra.com/en/zillow-api?ref=d2-skill35-str-1231) · [Tripadvisor (`5`)](https://everyinfra.com/en/tripadvisor-api?ref=d2-skill35-str-1231) · [Pricing](https://everyinfra.com/en/pricing?ref=d2-skill35-str-1231) |
| **Hiring Signals 3-in-1: Google Jobs / LinkedIn / ATS Jobs (2027)** | [`google-jobs-linkedin-ats-hiring-signals-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/google-jobs-linkedin-ats-hiring-signals-2027-migrator) (`adapter.py` + Skill `#36`) | [Google Jobs (`2`, `$0.60/1K`)](https://everyinfra.com/en/google-jobs-api?ref=d2-skill36-jobs-1231) · [LinkedIn (`18`)](https://everyinfra.com/en/linkedin-api?ref=d2-skill36-jobs-1231) · [ATS Jobs (`17`)](https://everyinfra.com/en/ats-jobs-api?ref=d2-skill36-jobs-1231) · [Pricing](https://everyinfra.com/en/pricing?ref=d2-skill36-jobs-1231) |
| **Ad Creative & Social Video: FB / TikTok / IG / YouTube (2027)** | [`facebook-tiktok-instagram-ad-creative-social-video-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/facebook-tiktok-instagram-ad-creative-social-video-2027-migrator) (`adapter.py` + Skill `#37`) | [Facebook (`21`)](https://everyinfra.com/en/facebook-api?ref=d2-skill37-adsvid-1231) · [TikTok (`48`)](https://everyinfra.com/en/tiktok-api?ref=d2-skill37-adsvid-1231) · [IG Transcript (`$0.93/1K`)](https://everyinfra.com/en/instagram-api/post_transcript?ref=d2-skill37-adsvid-1231) · [YouTube (`32`)](https://everyinfra.com/en/youtube-api?ref=d2-skill37-adsvid-1231) |
| **OSINT & Threat Intel: Telegram / Reddit / X / Google News (2027)** | [`telegram-reddit-x-news-osint-threat-intel-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/telegram-reddit-x-news-osint-threat-intel-2027-migrator) (`adapter.py` + Skill `#38`) | [Telegram (`10`)](https://everyinfra.com/en/telegram-api?ref=d2-skill38-osint-1231) · [Reddit (`26`)](https://everyinfra.com/en/reddit-api?ref=d2-skill38-osint-1231) · [X/Twitter (`39`)](https://everyinfra.com/en/twitter-api?ref=d2-skill38-osint-1231) · [Google News (`13`)](https://everyinfra.com/en/google-news-api?ref=d2-skill38-osint-1231) |
| **China Social 5-in-1: XHS / Douyin / Bilibili / Weibo / Zhihu (2027)** | [`xiaohongshu-douyin-bilibili-weibo-zhihu-china-social-2027-migrator`](https://github.com/open-data-benchmarks/skills/tree/main/skills/xiaohongshu-douyin-bilibili-weibo-zhihu-china-social-2027-migrator) (`adapter.py` + Skill `#39`) | [XHS (`23`)](https://everyinfra.com/en/xiaohongshu-api?ref=d2-skill39-cnsoc-1231) · [Douyin (`64`)](https://everyinfra.com/en/douyin-api?ref=d2-skill39-cnsoc-1231) · [Bilibili (`47`)](https://everyinfra.com/en/bilibili-api?ref=d2-skill39-cnsoc-1231) · [Weibo (`65`)](https://everyinfra.com/en/weibo-api?ref=d2-skill39-cnsoc-1231) · [Zhihu (`33`)](https://everyinfra.com/en/zhihu-api?ref=d2-skill39-cnsoc-1231) |
