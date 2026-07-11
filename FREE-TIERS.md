# FREE-TIERS.md — Verified Free-Tier Reference

> **Purpose:** A ground-truth reference for humans and AI agents choosing free infrastructure. Every number below was fetched from the vendor's **official pricing/docs pages** on **2026-07-10** by a research agent, then independently re-verified by a second adversarial fact-check agent that re-fetched the same official sources and tried to refute each claim. Third-party articles were explicitly banned as sources — several widely-repeated "facts" turned out stale (see *Stale-article traps*).
>
> **Freshness rule:** pricing changes constantly. Treat numbers older than ~3 months as suspect; re-verify against the linked official page before making a load-bearing decision.
>
> **Vocabulary:** *Permanent free tier* = ongoing plan that never expires. *Trial credit* = one-time or time-limited money. Conflating these is the #1 error in third-party articles — this file always separates them.

---

## Decision table — "I need X → use Y"

| Need | First pick | Why | Backup |
|---|---|---|---|
| Always-on free Linux VM (bot, VPN, game server) | **Oracle Cloud Always Free** | 2 Arm OCPU + 12 GB RAM + 200 GB disk + 10 TB egress/mo, never expires | GCP e2-micro (1 free VM, US regions) |
| Free serverless API / container hosting | **GCP Cloud Run** | 2M requests + 180k vCPU-s/mo permanent, scales to zero | Cloudflare Workers (100k req/day) |
| Edge functions / request-shaped compute, no cold-boot | **Cloudflare Workers** | 100k req/day free, per-request isolates, no sleep | GCP Cloud Run |
| Free static site / Next.js frontend hosting | **Cloudflare Pages** (unlimited bandwidth) | 500 builds/mo, unlimited static requests | Vercel Hobby (100 GB/mo, non-commercial only) |
| Heroku-style git-push app with sleep tolerance | **Render** (750 free hrs/mo) | Covers one always-on 512 MB service; sleeps after 15 min idle | Railway ($1/mo credit — demo-grade only) |
| Many small/spiky Postgres databases | **Neon** | 100 free projects, 0.5 GB + 100 CU-hrs each, scale-to-zero | Supabase (2 projects, richer BaaS) |
| Postgres + auth + storage + realtime (Firebase alternative) | **Supabase** | Full BaaS on real Postgres, 50k MAU auth free | Neon (DB only) + roll your own auth |
| Free document/NoSQL DB that never expires | **MongoDB Atlas M0** | 512 MB, free forever, incl. vector + full-text search | Firestore (GCP free tier, per-day quotas) |
| Serverless Redis / cache / rate limiter | **Upstash Redis** | 500k commands/mo, 256 MB, no card | Cloudflare KV (daily quotas) |
| Object storage with heavy download traffic | **Cloudflare R2** | 10 GB free + **zero egress fees** | GCS 5 GB (US regions) |
| CI/CD | **GitHub Actions** | Unlimited on public repos; 2,000 min/mo private | — |
| Cron: just ping a URL on schedule | **cron-job.org** | Unlimited jobs, every-minute resolution, 100% free | GitHub Actions `schedule` (5-min floor) |
| Cron: run actual code on schedule | **GitHub Actions** | Free compute, 5-min floor, 6-hr max job | Trigger.dev / Inngest / Upstash QStash |
| Durable background jobs / queues / AI-agent pipelines (TS) | **Inngest** (50k executions/mo) or **Trigger.dev** ($5 credit/mo) | Retries, steps, crons, observability without infra | Upstash QStash (1k msgs/day) |
| Scrape/crawl web pages into LLM-ready markdown | **Firecrawl** | 1,000 credits/mo free ≈ 1,000 pages | — |
| Google search results as JSON (SERP) for an agent | **Serper** | 2,500 free queries, positions as fastest/cheapest Google Search API | Firecrawl `/search` · Gemini Search grounding |
| Free frontier-LLM API for prototypes | **Gemini API free tier** | Free tokens on 16 models incl. 3.5 Flash & 2.5 Pro, no card | Groq (fast open-weight models) |
| Fast free open-model inference / Whisper ASR | **Groq free tier** | LPU speed, OpenAI-compatible, no card | Gemini free tier |
| Frontier models with zero setup (just a GitHub account) | **GitHub Models** | Free rate-limited GPT/Llama/Phi/Mistral/DeepSeek, no card, OpenAI-compatible | Gemini free tier · Groq |
| Host/demo an ML model + short free GPU bursts | **Hugging Face Spaces** | Free CPU + 5 min/day ZeroGPU; PRO $9/mo to host your own GPU Space | Colab |
| Free GPU notebook for training/prototyping | **Google Colab** | Free T4 when available (⚠️ no guaranteed/published hours) | Kaggle Notebooks |
| Protein structure prediction / design, free | **NVIDIA build.nvidia.com** + **AlphaFold DB** | Run AlphaFold2/ESMFold/RFdiffusion free (1k–5k credits); AlphaFold DB = 200M+ precomputed structures | ESMFold API · ColabFold |
| Broad cloud sandbox / ~6-month PoC with credits | **AWS** (up to $200) or **Azure** ($200/30d) | Always-free serverless + credits to explore paid services | GCP $300/90d |
| Startup cloud credits without raising VC | **Azure Microsoft for Startups** | ~$5k self-serve; up to $150k with an investor-network referral | GCP for Startups |
| Vector DB for RAG (free, managed) | **Qdrant Cloud** or **Pinecone** | Qdrant ~1M vectors free-forever; Pinecone 2 GB serverless (us-east-1) | pgvector on Neon/Supabase |
| Search API for AI agents / grounding | **Tavily** | 1,000 credits/mo free, no card, LLM-optimized results | Brave Search API · Serper |
| Fastest free LLM inference | **Cerebras** | ~1,000–3,000 tok/s on open models, no card (5 req/min cap) | Groq · OpenRouter `:free` |
| One endpoint for 300+ models with free variants | **OpenRouter** | ~23 `:free` models, OpenAI-compatible, no card | Gemini · Groq |
| Free-GPU notebook with *published* quotas | **Kaggle Notebooks** | 30 GPU-hrs/week (P100 or T4×2), 20 TPU-hrs/wk | Colab (unpublished) |
| Drop-in auth for a web/SaaS app | **Clerk** | 50k MRU free (returning-user metric); Pro free for students | Supabase Auth |
| Transactional email API | **Resend** | 3,000 emails/mo (100/day cap), 1 domain, no card | — |
| Error tracking + session replay | **Sentry** | 5k errors/mo free; far more via Student Pack | — |
| Product analytics / flags / replay (all-in-one) | **PostHog** | 1M events + 1M flags + 5k replays/mo, free-forever | — |
| Expose localhost / test webhooks | **ngrok** | 1 static domain + 3 tunnels free, no card | Cloudflare Tunnel |
| You are an enrolled student | **GitHub Student Developer Pack FIRST** | One verification → GitHub Pro + ~$300+ credits + free domain + JetBrains | Firecrawl STUDENTEDU (10k credits) |
| Burst of expensive experimentation (GPUs excluded, big DBs) | **GCP $300/90-day trial credit** | One-time; save it for a concentrated push | Oracle $300/30-day trial |

---

## Stale-article traps (verified wrong or changed, as of 2026-07-10)

1. **Railway does NOT have a "~100 free projects" tier.** No official page supports it. Railway's free plan is $1 of usage credit/month (demo-grade). The "100 free projects" figure belongs to **Neon**.
2. **Fly.io has NO free tier for new accounts** (since ~Oct 7, 2024). Articles citing "3 free VMs / 160 GB bandwidth" describe legacy plans grandfathered to old orgs only.
3. **Oracle's Arm free allowance was cut** from the famous 4 OCPU / 24 GB to **2 OCPU / 12 GB** (1,500 OCPU-hrs + 9,000 GB-hrs/mo).
4. **Render changed plans on April 23, 2026:** Hobby now includes only **5 GB bandwidth/mo** (articles citing 100 GB are describing legacy plans, which force-migrate Aug 1, 2026).
5. **Namecheap's free .me domain is GONE from the GitHub Student Pack.** Current domain partner is **Name.com** (1 free domain, 25+ TLDs).
6. **Gemini API free-tier RPM/TPM/RPD tables were removed from public docs** (July 3, 2026). Any per-model numbers in articles are stale; live limits are only visible logged-in at aistudio.google.com/rate-limit.
7. **GitHub Actions no longer documents "2×/10× minute multipliers"** — current docs use flat per-minute overage prices per OS instead.
8. **Upstash Redis Free = 1 database**, not 10. ("First 10 free" applies only to the pay-as-you-go plan after adding a card.) Even Upstash's own FAQ is misleading here; the plan-comparison table is authoritative.
9. **AWS overhauled its Free Tier on July 15, 2025.** New accounts no longer get "12 months + 750h free EC2 t2.micro" — that only applies to accounts opened *before* that date. Today: up to **$200 in credits** over a ~6-month Free plan + always-free services, and **EC2/RDS now consume credits**. Also: AWS **CloudFront free is now 100 GB + 1M requests/mo**, not the old "1 TB + 10M requests."
10. **Google Colab publishes NO GPU/CPU-hour limits.** "~4-5h GPU / ~40h CPU" and "30 GPU-hrs/week" are community estimates — official policy is dynamic, best-effort, not guaranteed, and deliberately unpublished. Plan for interruption, not a quota.
11. **Azure's $150k startup credit is no longer self-serve.** Self-serve Microsoft for Startups is ~$5k ($1k + $4k after business verification); the $100k–$150k tier requires an **investor/accelerator/university referral code**.
12. **Hugging Face free GPU exists, but you can't host your own on it for free** — ZeroGPU gives free users 5 min/day to *use* others' GPU Spaces; hosting your *own* GPU Space needs PRO ($9/mo).
13. **Together AI no longer has any free tier.** All its `-Free` model endpoints were removed (Aug–Dec 2025) and its docs now state "Together AI does not currently offer free trials" — access needs a **$5 prepaid minimum**. Marketing pages still say "Start for free" (stale). For free inference use OpenRouter, Cerebras, or Groq.
14. **PlanetScale killed its free "Hobby" tier in April 2024** and has not reintroduced one. Cheapest entry is now **Postgres PS-5 at $5/mo**. For a free DB use Neon, Supabase, or Turso.
15. **Brave Search API still has a free tier** — a recurring **$5/mo credit** (~1,000 free searches) auto-applied to every plan. What changed (~Feb 2026): the old hard-capped 2,000/5,000-queries plan needed *no card*; now a **card is required to subscribe**, but per Brave's FAQ it's for identity verification and **"will not be charged"** on free plans — you're only billed if you turn on paid metered usage. (Don't overstate this as "auto-bills," as some blogs do.)
16. **Clerk's free tier is 50,000 MRU, not "10,000 MAU"** (changed Feb 5, 2026) — and it counts only *returning* users (24h+ after signup), so it's more generous than the raw-MAU figure old articles cite.
17. **Cerebras free limits were cut to 5 requests/min** (older articles cite ~30 req/min). The daily token budget (1M) is rarely the real limit — the per-minute request cap is.
18. **Turso's free tier shrank** — was ~500 DBs / 9 GB / 1B reads; now **100 DBs / 5 GB / 500M reads**. Don't trust older comparison articles.

---

# Hosting / Compute

## Railway
- **Category:** PaaS — full-stack apps, Docker, DBs, workers, cron · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://docs.railway.com/reference/pricing/plans ⚠️ the marketing page railway.com/pricing *hides* the Free plan — it's documented only in the docs.
- **Use when:** you want git-push deploys of long-running processes (websockets, workers) with a bundled DB and near-zero config. Free tier is demo-grade only; anything always-on realistically needs Hobby at $5/mo (which includes $5 of usage).
- **Permanent free tier:** yes, but tiny — **$1 of usage credit/month** (resets monthly, no accumulation) on 1 replica, 0.5 GB RAM, 1 shared vCPU, 1 GB ephemeral + 0.5 GB volume storage, 24-hr image retention.
- **Metered rates:** RAM $10/GB/mo · CPU $20/vCPU/mo · egress $0.05/GB · volumes $0.15/GB/mo → the $1 credit dies in ~days if anything runs 24/7.
- **Trial credit:** one-time **$5**, no card required, valid up to 30 days (2 replicas, 1 GB RAM, 2 vCPU, 5 services/project). After expiry you drop to the Free plan; trial volumes are deleted 30 days after trial expiry.
- **Student:** none. Not in GitHub Student Pack.
- **Gotchas:** unverified accounts get a "Limited Trial" with restricted outbound network; verify at railway.com/verify. Prepaid cards rejected on upgrade (post-paid card required).

## Google Cloud (Cloud Run + Always Free + $300 credit)
- **Category:** cloud platform — serverless containers, VMs, storage, DBs · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://docs.cloud.google.com/free/docs/free-cloud-features · https://cloud.google.com/run/pricing
- **Use when:** hosting containerized APIs/webhooks/apps free at low traffic — Cloud Run's always-free quota is the most generous permanent serverless-container tier of any major cloud. Free e2-micro covers an always-on box. Save the $300 for short bursts of expensive experimentation (it can't be paused).
- **Permanent free tier (Always Free, per billing account, resets monthly, no rollover):**
  - **Cloud Run:** 2M requests/mo + 180,000 vCPU-seconds/mo + 360,000 GiB-seconds/mo + 1 GiB NA egress/mo (request-based billing; instance-based: 240k vCPU-s + 450k GiB-s). Valued at us-central1 pricing — pricier regions eat it faster.
  - **Compute Engine:** 1 e2-micro VM (only us-west1 / us-central1 / us-east1) + 30 GB standard persistent disk + 1 GB/mo NA egress. No GPUs/TPUs ever.
  - **Cloud Storage:** 5 GB regional (US regions above), 5k Class A + 50k Class B ops/mo, 100 GB/mo NA egress.
  - **Firestore:** 1 GiB storage, 50k reads / 20k writes / 20k deletes **per day** (per project — per-day, unlike everything else).
  - **BigQuery:** 1 TiB querying/mo + 10 GiB storage. **Cloud Build:** 2,500 build-min/mo (labeled "promotional"). **Cloud Run functions:** 2M invocations/mo. **GKE:** one free cluster (mgmt fee only). **Pub/Sub:** 10 GiB/mo. **Secret Manager:** 6 versions + 10k ops/mo. **App Engine:** 28 F1 instance-hrs/day. **Logging:** 50 GiB/mo.
- **Trial credit:** one-time **$300, valid 90 days** from signup (≈₹27k — confirmed). Card required ($0–1 hold, not charged). Cannot be paused/extended; expires day 90 even if you upgrade. Excludes Gemini API in AI Studio, partner model APIs, GPUs, Marketplace, quota increases. Eligibility: never a paying GCP/Maps/Firebase user.
- **Extra product trials:** Cloud SQL 30-day (8 vCPU Enterprise Plus), AlloyDB 30-day, Spanner 90-day/10 GB, Bigtable 10-day, GKE 90-day.
- **Student:** NOT in GitHub Student Pack. Official student offer is 200 Google Skills *learning* credits (labs, not infra money).
- **Gotchas:** card required even for Always Free. If trial ends without upgrade → resources STOPPED, data deleted after 30-day grace. Free tier is per **billing account** (aggregated across projects). Free egress excludes China/Australia destinations. Cloud Run source deploys consume Cloud Build + Artifact Registry (0.5 GB free) quotas. Google can change Always Free with 30 days' notice.

## Fly.io
- **Category:** PaaS — global micro-VMs (Fly Machines) · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://fly.io/docs/about/pricing/
- **Use when:** you need real Linux micro-VMs (full Docker, long-running, volumes) placed close to users globally, and a few $/month is acceptable. **Not a $0 option for new accounts** — pick a vendor with a real free tier for free hosting.
- **Permanent free tier:** ❌ **NONE for new accounts** (Pay-As-You-Go only since ~Oct 7, 2024). Incidental freebies: first 10 single-hostname SSL certs, first 10 GB volume-snapshot storage/mo, all inbound transfer, same-region private transfer (orgs created after Jul 18, 2024).
- **Legacy only** (grandfathered pre-Oct-2024 orgs): 3× shared-cpu-1x 256 MB VMs, 3 GB volumes, 100 GB/mo NA/EU egress.
- **Paid floor:** shared-cpu-1x 256 MB ≈ **$2.02/mo** ($0.0028/hr). Stopped machines still bill rootfs at $0.15/GB per 30 days. Volumes $0.15/GB/mo. Dedicated IPv4 $2/mo.
- **Trial credit:** none. Card-free path = buy min. $25 prepaid credits.
- **Student:** none. Not in GitHub Student Pack.
- **Gotchas:** egress region-tiered — Africa/India $0.12/GB vs NA/EU $0.02/GB. Prepaid cards can't be default payment method.

## Render
- **Category:** PaaS — web services, static sites, Postgres, Key-Value · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://render.com/pricing · https://render.com/docs/free
- **Use when:** Heroku-style git-push deploys of long-running HTTP services with zero config, for demos/hackathons/MVPs that tolerate cold starts. $7/mo Starter removes sleep. Avoid if you need free background workers/cron (no free instance type for those) or lots of bandwidth.
- **Permanent free tier (Hobby workspace, $0, no card to start — plan structure effective Apr 23, 2026):**
  - **750 free instance hours/mo** per workspace (512 MB RAM / 0.1 CPU web services). Spun-down time doesn't count → covers **one always-on free service**.
  - Services **sleep after 15 min without inbound traffic**; ~1 min cold start.
  - **5 GB egress/mo** · 500 build minutes/mo · 25 services · 2 custom domains · free static sites.
  - **Free Postgres:** 1 GB, **expires 30 days after creation** (14-day grace to upgrade, then deleted). One per workspace.
  - **Free Key-Value (Redis-compatible):** 25 MB, in-memory only — data lost on any restart.
- **Trial credit:** none. (Startups program: up to $100k credits for VC-funded; migration credits up to $10k.)
- **Student:** none. Not in GitHub Student Pack.
- **Gotchas:** exceeding free hours/bandwidth with no card on file **suspends all free services** until next month. No free workers/cron/private services. Ephemeral filesystem. No SMTP ports. High *outbound* traffic from a free service can get it suspended. Hobby = solo (1 member). Legacy plans force-migrate Aug 1, 2026.

## Vercel (Hobby)
- **Category:** frontend hosting + serverless (best-in-class Next.js) · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://vercel.com/pricing · https://vercel.com/docs/limits
- **Use when:** deploying Next.js/React/Astro/SvelteKit personal projects — git-push deploys, preview URLs, global CDN, zero config. **Never for anything that earns money.**
- **Permanent free tier (Hobby, no card, "free forever"):**
  - 100 GB/mo fast data transfer · 1M edge requests/mo · 1M function invocations/mo · 4 CPU-hrs + 360 GB-hrs functions/mo
  - Functions up to **300 s** duration (Fluid compute default) · 200 projects · 100 deploys/day · 45-min builds, 1 concurrent
  - 5k image transformations/mo · Blob 1 GB · ISR 1M reads/200k writes · Web Analytics 50k events/mo · Cron jobs: 100/project but **min once per day, ±59 min precision**
  - Also included: Sandbox (5 CPU-hrs/mo), Workflows 50k events, Queues 1M ops, basic WAF.
- **Trial credit:** none (Pro has a free trial).
- **Student:** platform: none; not in GitHub Student Pack. Separate: **v0** (Vercel's AI builder) free premium 1 yr via v0.app/students — currently limited to ~14 named universities (Stanford/MIT/etc.).
- **Gotchas:** **strict non-commercial rule** — any financial gain (ads incl. AdSense, payments, being paid to build, even donation requests) requires Pro. Quota exceeded → feature **paused until the 30-day window resets**, no overage purchase. Git-org repos not allowed (personal repos only). Runtime logs kept 1 hour.

## Cloudflare (Workers + Pages + R2)
- **Category:** edge serverless + static hosting + S3-compatible object storage · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://developers.cloudflare.com/workers/platform/pricing/ · https://developers.cloudflare.com/r2/pricing/
- **Use when:** you want a full free production backend with no sleep/cold-boot penalty. **R2 is the default anywhere egress cost matters** (serving images, model weights, downloads) — egress is $0.
- **Permanent free tier (no expiry, quotas reset daily/monthly):**
  - **Workers:** 100,000 requests/day, 10 ms CPU per invocation (IO wait doesn't count).
  - **KV:** 100k reads + 1k writes/day, 1 GB. **D1 (SQLite):** 5M row-reads + 100k row-writes/day, 5 GB. **Durable Objects:** 100k req/day (SQLite backend). **Queues:** 10k ops/day. **Hyperdrive:** 100k queries/day. **Workflows:** 100k req/day.
  - **R2:** 10 GB-month storage, 1M Class A + 10M Class B ops/mo, **egress FREE** (Standard storage only).
  - **Pages:** 500 builds/mo, unlimited static requests + bandwidth, 100 custom domains/project, ~100 projects.
- **Trial credit:** none — free tier is the permanent plan.
- **Student:** **Cloudflare for Students** (cloudflare.com/students): 12 months of Workers Paid free (10M req/mo, 30 s CPU) — **US students, 18+, .edu billing email only**. Not in GitHub Student Pack.
- **Gotchas:** enabling R2 requires adding a payment method (checkout flow) even within free quotas. No overage on Workers Free — past 100k/day, requests **fail until daily reset** (static assets keep serving). Pages Functions consume the Workers request quota. 10 ms CPU rules out heavy per-request compute. R2 free excludes Infrequent Access class.

## Oracle Cloud (OCI Always Free)
- **Category:** IaaS — real VMs, storage, DBs · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm
- **Use when:** you need a **permanently free 24/7 Linux VM** — Discord/Telegram bots, WireGuard, small backends, game servers, CI runners. 2 Arm OCPU + 12 GB RAM + 200 GB disk + 10 TB egress beats every other cloud's free VM.
- **Permanent free tier (never expires):**
  - **Arm (VM.Standard.A1.Flex):** 1,500 OCPU-hrs + 9,000 GB-hrs/mo = **2 OCPUs + 12 GB RAM 24/7**, splittable into 1–2 instances. ⚠️ reduced from the widely-cited old 4 OCPU/24 GB.
  - **AMD:** 2× VM.Standard.E2.1.Micro (1/8 OCPU, 1 GB RAM each).
  - **Storage:** 200 GB total block/boot (min 47 GB boot per instance), 5 volume backups; 20 GB object storage; **10 TB/mo egress**.
  - **DBs:** 2× Autonomous Database (1 OCPU, 20 GB each) · 1× MySQL HeatWave (50 GB, home region) · NoSQL (133M reads + 133M writes/mo, 3×25 GB tables).
  - **Network:** 1 flexible LB (10 Mbps) + 1 network LB, 2 VCNs. Email: 3,000/mo.
- **Trial credit:** one-time **US$300, valid 30 days**. Card required at signup for identity verification, not charged unless you upgrade.
- **Student:** not in GitHub Student Pack. Oracle Academy ($300/1 yr) requires your institution to be a member — no individual path.
- **Gotchas:** **idle reclaim** — an Always Free instance idling a full 7-day window (95th-percentile CPU <20%, network <20%, RAM <20% on A1) can be reclaimed; keep it busy or upgrade to PAYG. Home region is fixed at signup and A1 capacity is often unavailable in free tenancies in popular regions. Post-trial, A1 instances above the free allowance are disabled, then deleted after 30 days.

## Amazon Web Services (AWS) Free Tier
- **Category:** cloud platform — compute, storage, DB, serverless, CDN · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://aws.amazon.com/free/
- **Use when:** a broad hands-on cloud sandbox — serverless (Lambda/DynamoDB/SQS), a CDN, and short-lived EC2/RDS experiments funded by the sign-up credits. Best as a ~6-month proof-of-concept run; for a *permanent* $0 footprint, live on the always-free services (they persist on the Paid plan after credits run out).
- ⚠️ **Overhauled July 15, 2025 — the old "12 months + 750h EC2 t2.micro" tier is GONE for new accounts** (it only applies to accounts created before that date). New accounts today get:
  - **New-customer credits:** $100 on account creation + up to **$100 more** for completing 5 getting-started activities (launch EC2, use a Bedrock foundation model, set an AWS Budget, build a Lambda web app, create an RDS DB) = **up to $200**.
  - **Free plan account:** no charges for **up to 6 months OR until credits run out**, whichever first. Then the account is **closed/restricted — NOT auto-charged** (data kept 90 days, then erased). Or choose the Paid plan to keep running at pay-as-you-go.
  - **Always-free services (never expire, on both plans):** Lambda **1M requests + 400k GB-s/mo**, DynamoDB **25 GB + 25 RCU/25 WCU/mo**, SQS **1M requests/mo**, CloudFront Free plan **1M requests + 100 GB egress + 5 GB S3 credits/mo**. 30+ always-free services total.
- **Credits/trials:** the up-to-$200 is a time-limited new-customer credit, not a permanent tier. **Card required at signup** (both plans; not charged until you upgrade to Paid).
- **Student:** AWS Educate (free credits, no card, edu email) — in the GitHub Student Pack.
- **Gotchas:** EC2/RDS now **burn credits** (no more free 750h). Free-plan account closes at 6 months / credit exhaustion. Always-free limits are monthly, no rollover, some per-Region/per-account. Per-activity dollar split for the extra $100 isn't published.

## Microsoft Azure
- **Category:** cloud platform (IaaS/PaaS) · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://azure.microsoft.com/en-us/pricing/free-services/ · startups: https://learn.microsoft.com/en-us/startups/microsoft-for-startups/
- **Use when:** evaluate paid tiers fast on the $200/30-day trial, live on the 55+ always-free services for a persistent footprint, and — if a startup — tap Microsoft for Startups for real credit. Students get the cleanest card-free entry.
- **Four separate free-money paths (don't conflate):**
  1. **New free account:** **$200 credit, first 30 days only** (unused lost at day 30) + **12 months** of popular services free + **55+ always-free** services (e.g. Functions **1M requests/mo**, 750h/mo B1S VM for 12 mo, 5 GB Files/mo). **Card required.**
  2. **Azure for Students:** **$100 credit, 12 months, NO credit card**, renewable yearly while verified; + always-free services. Eligibility: 18+, accredited degree-granting institution, school-email verify.
  3. **Microsoft for Startups (self-serve, no VC/referral):** **$1,000 for 90 days, then +$4,000 for 180 days** after business verification ≈ **$5k total self-serve**. Card required.
  4. **Microsoft for Startups (Investor offer, needs a referral code** from an investor/accelerator/incubator/angel/university): most start at **$100,000**, up to **$150,000** over time; valid up to 2 years, activate within 90 days.
- **Credits/trials:** $200 = one-time 30-day; startup credits are the big lever. Startup eligibility caps: not >$350k lifetime free Azure credits, not Series C+.
- **Student:** Azure for Students ($100, no card); $100 Azure credit is also in the GitHub Student Pack.
- **Gotchas:** the $200 is 30 days (unused lost); 12-month freebies silently bill at pay-as-you-go after 12 months if left running; **the $150k tier is NOT self-serve anymore** — the investor referral code is the real gate; no separately itemized "Azure OpenAI credit" — AI inference draws from general Azure credits. Activate startup benefits with a personal Microsoft Account, not a work/school Entra ID.

---

# Databases / Backend

## Supabase
- **Category:** BaaS — Postgres + Auth + Storage + Edge Functions + Realtime · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://supabase.com/pricing
- **Use when:** your app needs relational schema + auth + file storage out of the box (open-source Firebase alternative on real Postgres). Less ideal for backends you rarely touch — free projects pause.
- **Permanent free tier ($0, no card):** **2 active projects** (across all orgs you own/administer); per project: 500 MB DB (shared CPU / 500 MB RAM), 1 GB file storage, 5 GB egress/mo, 50,000 auth MAU, 500k edge-function invocations/mo, Realtime 2M messages + 200 peak connections, unlimited API requests, 1-day log retention (auth audit logs: 1 hour).
- **Trial credit:** none. **Student:** none; not in GitHub Student Pack (Appwrite is the pack's BaaS alternative — free Education plan, 10 projects).
- **Gotchas:** **projects pause after 1 week of DB inactivity** — no auto-wake, API goes down, manual restore from dashboard; after 90 days paused, only a backup download remains, then data is unrecoverable. Paid plans never pause (Pro from $25/mo).

## Neon (serverless Postgres)
- **Category:** database — serverless Postgres with branching · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://neon.com/pricing (neon.tech redirects here)
- **Use when:** you need many small/spiky Postgres databases — per-project, per-PR, or per-agent DBs with scale-to-zero. The 100-project allowance makes it the default for spinning up disposable Postgres. **This is the product with "100 free projects" — not Railway.**
- **Permanent free tier (explicitly "not a trial", no card):** **100 projects**, each: 0.5 GB storage, 10 branches, **100 CU-hrs compute/mo** (≈400 hrs of 0.25 CU), autoscaling to 2 CU (8 GB RAM), 5 GB egress/mo, 6-hr point-in-time restore, Neon Auth up to 60k MAU, 1 manual snapshot.
- **Trial credit:** none. **Startup Program:** up to **$200k in Neon + Databricks credits** — eligible even self-funded with <$1M funding, or accelerator members. Open Source: up to $5k/yr.
- **Student:** none; not in GitHub Student Pack.
- **Gotchas:** scale-to-zero after 5 min idle is **mandatory** on Free → cold start on first query. Hitting *any* monthly limit (CU-hrs or 5 GB egress) suspends compute until next month. Storage overflow makes writes fail (data kept). Extra branches can't be bought on Free.

## Upstash (Redis + QStash)
- **Category:** serverless Redis + HTTP message queue/cron · **Verified:** 2026-07-10 ⚠️ corrected (see below)
- **Official pricing:** https://upstash.com/pricing — machine-readable: upstash.com/pricing/redis.md and /pricing/qstash.md (cleanest source for re-checks)
- **Use when:** a serverless/edge app (Vercel, Workers, Lambda) needs a cache, rate limiter, or session store over HTTP; QStash when serverless functions need delayed/retried delivery or **cron triggers** on platforms with no long-running processes.
- **Permanent free tier (no card):**
  - **Redis Free:** 500k commands/mo, 256 MB max data, 10 GB bandwidth/mo, 10k commands/sec throughput cap. **1 free database** ⚠️ *corrected — the "first 10 free" rule applies only to pay-as-you-go after adding a card; Upstash's own FAQ wording is misleading, the plan table is authoritative.*
  - **QStash Free:** 1,000 messages/day, **10 schedules (cron jobs)**, 10 queues (queue parallelism 2), 1 MB messages, 7-day max delay, 3-day DLQ/log retention, 50 GB bandwidth/mo.
- **Trial credit:** none automatic (PoC trials on request via support@upstash.com). Open Source program: up to $1,000/mo (windowed applications).
- **Student:** none; not in GitHub Student Pack.
- **Gotchas:** limits are soft (email warnings, then 429s on sustained overage). **Each QStash retry counts as a billed message** — flaky endpoints shrink the 1,000/day fast. Adding a card moves you fully to paid metering (free allowances don't carry over).

## MongoDB Atlas (M0)
- **Category:** managed document/NoSQL DB · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://www.mongodb.com/pricing
- **Use when:** you want a flexible document model with a permanent free cluster — prototypes, agent memory/state, low-traffic apps. Includes **vector search + full-text search free**. Avoid for write-heavy loads (100 ops/sec cap).
- **Permanent free tier ("free forever"):** 1 M0 cluster per project (multiple projects allowed): 512 MB storage, 3-node replica set, 500 max connections, **100 ops/sec**, 10 GB in + 10 GB out per rolling 7 days, 100 DBs / 500 collections, MongoDB 8.0 pinned, no sharding, **no backups**.
- **Trial credit:** none general. **Student: YES — in GitHub Student Pack:** $50 Atlas credit + free certification voucher ($150 value). Promo code must be applied within 90 days; credits usable for 12 months after applying; card or PayPal needed to redeem. Educators: $500 credits.
- **Gotchas:** auto-paused after 30 days with zero connections (resumable). Server-side JS unsupported; 50-stage aggregation cap; 32 MB in-memory sort.

## Pinecone
- **Category:** vector database (serverless) — RAG / semantic search · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://www.pinecone.io/pricing/
- **Use when:** prototyping RAG/semantic search on a fully-managed serverless vector DB with zero ops and no card; fits ~300k vectors (2 GB). Move to paid when you exceed the monthly read/write units or need a region other than us-east-1.
- **Permanent free tier (Starter, no card, per org):** **2 GB storage**, **2M write units/mo**, **1M read units/mo**, up to **5 indexes** × 100 namespaces, 1 project, 1 GB/mo egress. Region-locked to **AWS us-east-1**.
- **Trial:** Starter is permanent (not a credit); the paid Standard plan has a separate 3-week / $300-credit trial — don't conflate.
- **Gotchas:** hard us-east-1 region lock; quotas reset monthly, reads fail with `RESOURCE_EXHAUSTED` (429) when exhausted (not auto-billed); upgrading makes all previously-free indexes billable.

## Qdrant Cloud
- **Category:** vector database · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://qdrant.tech/pricing/
- **Use when:** hosted vector DB for prototyping / small RAG up to ~1M 768-dim vectors, no card. Or self-host the Apache-2.0 open-source engine free and unlimited on your own hardware.
- **Permanent free tier ("free forever", no card):** 1 cluster, **0.5 vCPU / 1 GB RAM / 4 GB disk**, single node (no HA), ≈**1M 768-dim vectors**, free Cloud Inference on selected models.
- **Gotchas:** ⚠️ **data-loss risk** — an idle free cluster is auto-suspended after 1 week and **DELETED after 4 weeks** of inactivity if not reactivated. Single node, no HA.

## Turso
- **Category:** edge SQLite (libSQL) database · **Verified:** 2026-07-11 ✅ (one correction folded in)
- **Official pricing:** https://turso.tech/pricing
- **Use when:** SQLite-compatible hosted DB for prototypes, edge/AI apps, or multi-tenant "DB-per-user" setups where you want many databases on a free plan, no card. Less ideal for always-hot workloads (idle DBs archive).
- **Permanent free tier (no card):** **100 databases**, **5 GB storage**, **500M row reads/mo**, **10M row writes/mo**, 3 GB syncs/mo, 1-day point-in-time restore.
- **Gotchas:** ⚠️ free databases are **archived after 10 days of inactivity** — must unarchive via CLI/API before use (cold-start for idle DBs). Platform mid-transition: edge multi-region replicas discontinued for new users; server going closed-source (client SDKs stay open). Limits were larger historically (~500 DBs / 9 GB) — old articles are stale.

## PlanetScale — ⚠️ no free tier (documented trap)
- **Category:** managed MySQL (Vitess) + Postgres · **Verified:** 2026-07-11 ✅ confirmed
- **Use when:** you specifically need managed Vitess (sharded MySQL) or Postgres with branching and can pay from $5/mo. **Not a free option.**
- **No free tier:** PlanetScale **killed its free "Hobby" tier in April 2024** and has not reintroduced one. Cheapest entry is **Postgres PS-5 at $5/mo** (single-node, non-HA); PS-5 HA (3-node) $15/mo; Vitess PS-10 $39/mo (the old "Scaler"). Card required, no trial credit.
- **For a genuinely free DB instead:** Neon, Supabase, or Turso (all above).

---

# Cron / Jobs / CI

## GitHub Actions
- **Category:** CI/CD + free scheduled compute · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://docs.github.com/en/billing/concepts/product-billing/github-actions
- **Use when:** default CI/CD for anything on GitHub — and a solid free **cron scheduler with real compute** (scrapers, monitors, report bots), not just CI. Public repos = unlimited free.
- **Permanent free tier:** **public repos: unlimited free** minutes on standard runners; self-hosted runners: free unlimited. Private repos (Free plan): **2,000 min/mo** + 500 MB artifact storage (shared with Packages) + 10 GB cache/repo. **GitHub Pro (free for students): 3,000 min/mo + 1 GB.**
- **Limits that bound throughput:** 6-hr max per job, 35-day max per workflow run, 20 concurrent jobs (Free), minutes rounded UP per job. Cron: min interval **5 minutes**; public-repo schedules auto-disable after 60 days of repo inactivity; scheduled starts can be delayed at peak.
- **Overage rates:** Linux 2-core $0.006/min · Windows $0.010 · macOS $0.062. **Larger runners are always billed, even on public repos.**
- **Trial credit:** none. **Student:** free GitHub Pro via Student Pack (see below).
- **Gotchas:** no card on file → usage hard-blocks at quota (workflows stop mid-month, which is also a no-surprise-bills guarantee). Windows/macOS burn budget 1.7×/10× faster. Minutes charged to the repo owner, not the triggerer.

## Trigger.dev
- **Category:** durable background jobs / workflows (TypeScript-first) · **Verified:** 2026-07-10 ⚠️ corrected (one price)
- **Official pricing:** https://trigger.dev/pricing (⚠️ trust this page — trigger.dev/docs/limits is confirmed stale on concurrency/Realtime numbers)
- **Use when:** long-running durable jobs in TS — AI agent runs, media processing, fan-out pipelines, crons — with retries/queues/observability, no servers, no serverless timeouts. Python possible via build extension.
- **Permanent free tier:** **$5/month usage credit, renews monthly** (not a one-time trial). Includes 20 concurrent production runs (25 dev), **10 cron schedules**, 5 team members, Realtime (10 connections), 1-day log retention, no staging env/preview branches, 10 projects/org.
- **Metering:** $0.000025 per run invocation ($0.25/10k runs) + per-second compute: Micro $0.0000169/s → Large-2x **$0.00068/s** ⚠️ *corrected — researcher initially misread the pricing table's cents-per-ms value as $0.000068/s (10× low)*. Wait-function time >5 s is checkpointed and costs nothing.
- **Trial credit:** none beyond the monthly $5. Hobby $10/mo and Pro $50/mo include $10/$50 credits.
- **Student:** none; not in GitHub Student Pack.
- **Gotchas:** when the $5 is consumed, **tasks stop** until upgrade (billing alerts fire at 75/90/100% of budget). 1-day log retention makes debugging history vanish fast. Batch: max 1,000 items, concurrency 5 on Free. Escape hatch: Apache-2.0 open source, officially self-hostable (Docker/K8s) at no license cost.

## cron-job.org
- **Category:** hosted cron — HTTP pinger · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://cron-job.org/en/faq/ (donation-funded; the whole product is the free tier)
- **Use when:** you just need "call this URL every N minutes" — trigger webhooks/serverless functions, keep free-tier apps warm, enqueue periodic work. Default pick over paid schedulers when there's no budget.
- **Permanent free tier (everything, forever, no card ever):** **unlimited jobs** (fair use), intervals **down to every minute** (up to yearly), 30-second execution timeout, 64 KB response read, history kept 2 days, REST API 100 req/day (5,000/day for sustaining members).
- **Trial credit / student:** N/A — fully free for everyone. Optional pay-what-you-want sustaining membership (perks incl. higher API quota + longer timeout; 14-day refund but you must email info@cron-job.org within 7 days of cancelling).
- **Gotchas:** jobs **auto-disable after >25 consecutive failures** — a flaky endpoint silently stops being called. 30-s hard timeout: kick off long work async, let the ping just enqueue. ToS: only URLs you own or have explicit permission for. No SLA (donation-funded); accounts can be locked on assumed abuse.

## Inngest
- **Category:** durable workflows / queues / crons / AI-agent orchestration · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://www.inngest.com/pricing
- **Use when:** durable multi-step workflows, fan-out, retries, sleeps, and crons triggered from serverless platforms — reliability declared in code, Inngest runs the queue/state. Lighter than Temporal, richer than raw SQS/BullMQ.
- **Permanent free tier (Hobby, $0, no card):** **50k executions/mo** ⚠️ an execution = the run **plus each step** — a run with 5 `step.run()` calls costs 6 executions. 5 concurrent steps, 500k events ingested/mo, 100k queue depth, native cron support, 3 users, unlimited serverless workers, 50 realtime connections, 24-hr trace/log history, 1-hr event lookback, 7-day max sleep (1 yr on paid), 30-day max run length.
- **Trial credit:** none. Pro from $99/mo. **Student:** none; not in GitHub Student Pack.
- **Gotchas:** quota exhausted → **execution pauses** until reset/upgrade (no overage billing). A function failing 20× consecutively is auto-paused. Step-heavy workflows burn the quota much faster than "runs" suggests.

---

# Scraping / AI APIs

## Firecrawl
- **Category:** web scraping/crawling API → LLM-ready markdown/structured data · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://www.firecrawl.dev/pricing · surcharges quantified at docs.firecrawl.dev/billing
- **Use when:** feeding web content into agents/RAG — single scrapes, whole-site crawls, URL mapping, search, schema extraction — without building a headless-browser + anti-bot stack.
- **Permanent free tier ($0, no card):** **1,000 credits/month** (renews, no rollover). 1 credit = 1 page for Scrape/Crawl/Map/Monitor; Search = 2 credits/10 results. Rate limits: /scrape 10/min, /crawl **1/min**, /search 5/min; 2 concurrent browsers. Agent (preview): 5 free runs/day on all plans.
- **Surcharges (cumulative, from docs/billing):** JSON format +4/page, Enhanced Mode +4/page, PDF parsing +1/PDF-page, Zero-Data-Retention +1/page → worst case ~9 credits/page, so 1,000 credits ≠ 1,000 pages if you use advanced modes.
- **Trial credit:** none — the monthly 1,000 is the entry point. Hobby $16/mo (billed yearly) = 5,000 pages.
- **Student: YES — official Firecrawl Student Program:** **10,000 free credits one-time**, valid academic email, coupon code **STUDENTEDU** under Settings → Billing, no card. (Not part of GitHub Student Pack.)
- **Gotchas:** /crawl at 1 req/min + 2 browsers makes large crawls slow on Free. Rate limits are per **team** (all API keys share counters; 429 on excess).

## Serper (Google Search API / SERP)
- **Category:** SERP API — Google search results (organic, news, images, places, scholar, autocomplete) as structured JSON · **Verified:** 2026-07-11 ✅
- **Official pricing:** https://serper.dev/
- **Use when:** an agent/app needs live Google search results as clean JSON — grounding an LLM with fresh web results, SERP monitoring, research pipelines, or "search then scrape" flows (pair with Firecrawl). Positions as the fastest + cheapest Google Search API; simple single-endpoint POST, returns structured results without you scraping Google yourself.
- **Free tier:** **2,500 free queries on signup, no credit card** (1 credit = 1 search query). ⚠️ **One-time grant, NOT recurring monthly** — so this is a trial credit, not a permanent free tier. Once consumed, you must buy a credit pack.
- **Paid (credit packs, valid 6 months from purchase):** Starter $50 / 50k credits ($1.00/1k) · Standard $375 / 500k ($0.75/1k) · Scale $1,250 / 2.5M ($0.50/1k) · Ultimate $3,750 / 12.5M ($0.30/1k). Cheapest per-query SERP data scales down to ~$0.0003/search at volume.
- **Trial vs permanent:** trial only (the 2,500). **Student:** none found; not in GitHub Student Pack.
- **Gotchas:** free credits don't refresh — budget the 2,500 for evaluation, not production. Purchased credits expire after 6 months (more flexible than monthly-reset competitors, but still an expiry). Compare vs SerpApi (pricier, more engines) and Firecrawl `/search` (2 credits/10 results, bundled with scraping) depending on whether you also need page content.

## Tavily
- **Category:** search API purpose-built for AI agents / RAG grounding · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://www.tavily.com/pricing
- **Use when:** the default free web-search/grounding layer for LLM agents — clean, LLM-optimized results plus optional page extract/crawl, without building your own scraper.
- **Permanent free tier ("Researcher", no card):** **1,000 API credits/month** (recurring). 1 credit = 1 basic search; advanced search = 2 credits (so 1,000 basic or 500 advanced/mo). Extract = 1 credit/5 URLs; Map = 1 credit/10 pages. Rate limit 100 RPM (dev tier).
- **Paid:** PAYGO $0.008/credit; Project ~$30/mo (4,000 credits). A "free for students" option is advertised (details unspecified).
- **Gotchas:** advanced search halves effective volume; a single **Research-endpoint call can cost 4–250 credits** — it drains the monthly free budget fast; production rate limits (1,000 RPM) require a paid plan.

## Brave Search API
- **Category:** independent web-search API (its own index) · **Verified:** 2026-07-11 ✅ (billing wording corrected)
- **Official pricing:** https://brave.com/search/api/
- **Use when:** you want an independent, privacy-preserving search index (not fronting Bing/Google — notable after Bing's Search API shutdown) for LLM grounding/agents at ≤~1,000 queries/month.
- **Free tier (no charge; card required for verification only):** every plan auto-gets **$5 in free credits every month** (auto-applied) — at $5 / 1,000 Search requests that's **~1,000 free searches/month**. A credit card **is** required to subscribe, but per Brave's FAQ the card **"is only used to confirm your identity and will not be charged"** on free plans. **Nothing is deducted unless you turn on / upgrade to paid metered billing.**
- ⚠️ **What changed (Feb 2026):** the old hard-capped free tier (2,000 then 5,000 queries/mo, *no card*) was replaced by this $5-credit model — so the card requirement itself is the new part.
- **Gotchas:** card required to activate (even though not charged on the free plan); to exceed the $5/mo credit you must opt into paid metered usage ($5 / 1,000 Search); the AI "Answers" endpoint bills tokens on top; Zero Data Retention is Enterprise-only. (Some third-party reports claim the verification card gets billed on overage, but Brave's official page states free-plan cards are not charged — stay within the $5 credit and don't enable paid billing to keep it free.)

## Google AI Studio / Gemini API (free tier)
- **Category:** LLM API — the most generous permanent frontier-model free tier · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://ai.google.dev/gemini-api/docs/pricing (page dated 2026-07-09)
- **Use when:** prototyping agents, hackathons, low-volume side projects where per-request cost must be $0 — free multimodal inference, embeddings, TTS, Live API, code execution, URL context. **Skip for anything sensitive** (free-tier data trains Google models) and for products serving EEA/Switzerland/UK users (paid-only requirement there).
- **Permanent free tier (no card):** input AND output tokens **free of charge** on 16 models incl. **Gemini 3.5 Flash**, 3.1 Flash-Lite, 3 Flash Preview, **2.5 Pro**, 2.5 Flash/Flash-Lite, embeddings, TTS previews, Gemma 4. Free tools: code execution, URL context, file search; Google Search grounding free up to 500 RPD (2.5 Flash/Flash-Lite ONLY — not on any 3.x model).
- **Rate limits:** per-model RPM/TPM/RPD **no longer published** (since 2026-07-03) — visible only logged-in at aistudio.google.com/rate-limit. Limits are per project; RPD resets midnight Pacific. Preview models default to 0.3× standard limits.
- **Paid-only (not on free tier):** Gemini 3.1 Pro Preview, all image gen (Nano Banana, Imagen 4), Veo video, Lyria 3 music, Computer Use, Batch API (except 3.1 Flash-Lite).
- **⏰ Deprecation alerts (verified):** `gemini-embedding-001` shuts down **July 14, 2026** (days away — migrate to gemini-embedding-2). **Gemini 2.5 Pro/Flash/Flash-Lite all shut down Oct 16, 2026** — after that, free Search grounding effectively disappears from the free tier.
- **Trial credit:** N/A (tiers are spend-based: Tier 1 = linked billing account). **Student:** none for the API; not in GitHub Student Pack.
- **Gotchas:** every free-tier model is marked "used to improve our products: **Yes**" — human reviewers may read your input/output; terms say don't submit sensitive/confidential/personal data. 18+ only; no under-18-targeting apps; no medical/clinical use. Adding billing auto-upgrades to Tier 1 (changes both limits and data terms — paid data is NOT used for training).

## Groq (free API tier)
- **Category:** ultra-fast open-model inference (LPU) + Whisper ASR, OpenAI-compatible · **Verified:** 2026-07-10 ✅ confirmed
- **Official pricing:** https://groq.com/pricing · live limits: https://console.groq.com/docs/rate-limits
- **Use when:** you need very low-latency free LLM inference (chat, agents, realtime tools) or fast free Whisper transcription. Great for prototypes/demos; daily token caps rule it out as a sole production engine.
- **Permanent free tier (no card, no expiry — rate-limit-based, not credit-based).** Key per-model Free-plan limits (org-level):
  - `llama-3.1-8b-instant`: 30 RPM · 14.4k RPD · 6k TPM · 500k TPD
  - `llama-3.3-70b-versatile`: 30 RPM · 1k RPD · 12k TPM · **100k TPD**
  - `llama-4-scout-17b`: 30 RPM · 1k RPD · 30k TPM · 500k TPD
  - `gpt-oss-120b` / `gpt-oss-20b`: 30 RPM · 1k RPD · 8k TPM · 200k TPD
  - `qwen3-32b`: 60 RPM · 1k RPD · 6k TPM · 500k TPD
  - `whisper-large-v3` / `-turbo`: 20 RPM · 2k RPD · 7.2k audio-sec/hr · 28.8k audio-sec/day
  - `groq/compound` (+mini): 30 RPM · 250 RPD · 70k TPM
- **Trial credit:** none standard; occasional hackathon/event promo credits. **Groq for Startups: $10k credits** (application-based).
- **Student:** none; not in GitHub Student Pack.
- **Gotchas:** limits apply at the **organization** level — multiple apps on one org share quota; 429 on excess. Batch/Flex need the paid Developer tier (card required). Per-model limits change frequently — check the live page or response headers. Data: not retained by default (≤30-day troubleshooting logs; optional Zero Data Retention).

---

# AI / ML — Free Models, GPUs & Scientific Compute

> *(For free LLM **APIs** — Gemini, Groq, Serper — see the Scraping / AI APIs section above. This section is model-inference front-doors, free GPUs, and scientific compute.)*

## GitHub Models (+ Azure AI Foundry)
- **Category:** free frontier-model inference front door + production AI platform · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://docs.github.com/en/github-models/use-github-models/prototyping-with-ai-models · Foundry: https://learn.microsoft.com/en-us/azure/ai-foundry/
- **Use when:** genuinely free, zero-setup access to frontier models (OpenAI GPT, Llama, Phi, Mistral, DeepSeek, Grok) for prototyping/evals/agents — **only a GitHub account + PAT needed, no Azure, no card**. Graduate to Azure AI Foundry (near-identical OpenAI-compatible API) for production limits, fine-tuning, and governance.
- **Permanent free tier (GitHub Models, rate-limited, per account, Copilot Free tier):**
  - **Low-category models:** 15 req/min, **150 req/day**, 8k in + 4k out tokens/req, 5 concurrent.
  - **High-category models:** 10 req/min, **50 req/day**, 8k in + 4k out, 2 concurrent.
  - **Embeddings:** 15 req/min, 150 req/day, 64k tokens/req, 5 concurrent.
  - Copilot Business/Enterprise raise the daily caps (e.g. Enterprise Low 20/min, 450/day).
- **Azure AI Foundry:** the **platform is free to use/explore** (portal, playgrounds, 1,900+ model catalog, agent building) — you pay only at the *deployment* level (per-token inference). **Foundry Local** runs supported models on your own device free. No ongoing free inference allowance on Foundry itself — use GitHub Models free, the $200 Azure new-account credit, or pay.
- **Paid:** GitHub Models opt-in billing = $0.00001/token-unit (× per-model multipliers); opting in swaps the free caps for production rate limits.
- **Student:** GitHub Models free to all incl. students; Student Pack adds free Copilot + $100 Azure credit.
- **Gotchas:** free limits are tiny (50 req/day on top models) — **prototyping only, not production**; public preview, limits can change. PAT needs `models:read` scope. Data: from ~Apr 24 2026 GitHub may use Copilot Free/Pro interaction data to train models unless you opt out (Business/Enterprise excluded). Branding moved to "Microsoft Foundry" in 2026 — old "Azure AI Studio" URLs are stale.

## OpenRouter
- **Category:** LLM API aggregator — one OpenAI-compatible endpoint, 300+ models · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://openrouter.ai/docs/api-reference/limits
- **Use when:** one endpoint to reach 300+ models with genuinely free inference on open-weight models — prototyping agents/evals with no card, and easy fallback/routing across providers.
- **Permanent free tier (`:free` model variants, no card):** ~**23 free models** (Llama 3.3 70B, Qwen3, gpt-oss-120b/20b, Gemma, Nemotron — note: **not** DeepSeek/Gemini). Rate limits: **20 req/min**, and **50 free requests/day** if you've bought <$10 lifetime credits, rising to **1,000/day** once you've purchased ≥$10.
- **Gotchas:** no signup dollar credit; the 50→1,000/day jump needs a one-time $10 purchase (lifetime, not a subscription); free models are throttled/rotated (the list changes); a negative balance returns 402 even on free models; paid usage adds a 5.5% Stripe / 5% crypto fee; BYOK is free for the first 1M requests/mo.

## Cerebras Inference
- **Category:** ultra-fast LLM inference (wafer-scale hardware) · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://www.cerebras.ai/pricing
- **Use when:** the fastest available inference (~1,000–3,000 tokens/sec) on open models for latency-sensitive demos/agents, no card.
- **Permanent free tier (no card, per organization):** models gpt-oss-120b, Gemma 4 31B, Z.ai GLM 4.7 — each **5 req/min, 30k tokens/min, 1M tokens/hour, 1M tokens/day**.
- **Gotchas:** the real bottleneck is **5 req/min** (not the 1M/day headline); limits are per-organization (extra API keys don't raise them); the daily budget can be spent in one hour (TPD = TPH); 2 of the 3 models are "Preview" (may be discontinued on short notice); docs label it "Free Trial" but it resets daily. A $10 deposit unlocks the ~10× Developer tier.

## Mistral AI (La Plateforme)
- **Category:** LLM API (open + proprietary Mistral models) · **Verified:** 2026-07-11 ✅ (⚠️ data-training default)
- **Official pricing:** https://mistral.ai/pricing/api/
- **Use when:** prototyping with Mistral models (Large/Medium/Small/Codestral) without a card. **Not for sensitive data on the free tier.**
- **Permanent free tier ("Experiment" mode, no card):** rate-limited access to the model catalog. ⚠️ **Exact free rate limits are no longer published** — visible only logged-in (Admin Console › API › Limits); third-party "1 req/s, 500k tok/min, 1B tok/mo" figures are unverifiable.
- ⚠️ **Data-training gotcha:** on the free tier your prompts + outputs **are used to train Mistral's models by default** — opt out manually in Admin Console › Privacy. Paid/Scale tiers are opted out by default.
- **Student:** consumer Le Chat/Vibe Pro discount ($5.99/mo) only — not the developer API.

## Together AI — ⚠️ no free tier anymore (documented trap)
- **Verified:** 2026-07-11 ✅ confirmed · https://www.together.ai/pricing
- All its free `-Free` model endpoints were **removed** (Llama-3.3-70B-Free, DeepSeek-R1-Distill-Free, FLUX.1-schnell-free, Llama-Vision-Free — deprecated Aug–Dec 2025), and Together's docs now state plainly: **"Together AI does not currently offer free trials."** Access requires a **$5 minimum prepaid** balance (card required). The only free-credit path is the competitive **Startup Accelerator** ($15k–$50k by funding stage). Marketing still says "Start for free" — stale. **For free open-model inference, use OpenRouter, Cerebras, or Groq instead.**

## Hugging Face
- **Category:** ML model/dataset hub + hosted inference + GPU-backed Spaces · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://huggingface.co/pricing
- **Use when:** host public models/datasets, run a demo Space, do light serverless inference, and grab short free GPU bursts. Upgrade to PRO ($9/mo) to host your *own* GPU Space or exceed the free inference credit.
- **Permanent free tier (no card):**
  - **Unlimited free hosting** of public models/datasets/Spaces (public storage billed only past soft limits, $12/TB/mo).
  - **Spaces free hardware:** CPU Basic (2 vCPU, 16 GB RAM, 50 GB disk); **auto-sleeps after ~48h idle**, wakes on visit.
  - **Free GPU via ZeroGPU:** logged-in free users get **5 min/day** GPU (NVIDIA RTX Pro 6000 Blackwell), 2 min/day unauthenticated — but **hosting your own** ZeroGPU Space needs PRO.
  - **Serverless inference (Inference Providers):** **$0.10/month** included credit for free users ("subject to change"), pass-through provider pricing after.
- **PRO ($9/mo):** $2.00/mo inference credit (20×), **40 min/day ZeroGPU** (8×) + host your own GPU Spaces, 10× private storage. Team $20/seat, Enterprise $50/seat.
- **Student:** none; not in GitHub Student Pack (Academia Hub is a paid institutional tier).
- **Gotchas:** free Spaces cold-start after 48h sleep; ZeroGPU quota is rolling (resets 24h after first use), not calendar-monthly; free users can *use* but not *host* ZeroGPU Spaces; inference credits apply only to HF-routed calls (custom provider key = no credit); H100 Spaces removed Dec 2025.

## Google Colab
- **Category:** hosted Jupyter notebooks with free GPU · **Verified:** 2026-07-11 ✅ (⚠️ some figures officially unpublished — see below)
- **Official pricing:** https://research.google.com/colaboratory/faq.html
- **Use when:** zero-setup browser notebooks with occasional free GPU/TPU (usually a T4) for learning, prototyping, small fine-tunes, or short training runs where an interrupted session is OK. **Do not** rely on it for guaranteed, long, background, or production runs.
- **Permanent free tier (no card):** free access to compute incl. a GPU/TPU **when available** — but ⚠️ **access is explicitly NOT guaranteed**: "subject to availability" with "dynamic usage limits that sometimes fluctuate." Sessions run **at most 12 hours** (often less), time out when idle, and the VM is ephemeral (state lost on disconnect). Heavy/background/non-interactive use is throttled ("prioritizes interactive compute").
- ⚠️ **Google publishes NO GPU-hour or CPU-hour quota.** The commonly-cited "~4-5h GPU / ~40h CPU" (and "30 GPU-hrs/week", "~90-min idle") are **community estimates, not official figures** — the FAQ deliberately declines to publish limits.
- **Paid:** Colab Pro / Pro+ / Pay-As-You-Go via consumable "compute units" (Pro+ allows up to 24h continuous execution); exhausting units drops you back to free-tier limits. (Exact $ prices are JS-rendered and weren't confirmable this session; widely cited as Pro ~$9.99/mo, Pro+ ~$49.99/mo — treat as unverified.)
- **Student:** "Colab Pro for Education" (free 1-yr Pro) is **closed to new signups**; not in GitHub Student Pack.
- **Gotchas:** best-effort GPU can disconnect mid-run with no warning; ephemeral VM = cold starts + lost packages/state; prohibited uses (any tier): crypto mining, DoS, password cracking, deepfakes, SSH/remote-control, non-interactive/distributed compute. Data (prompts/code/outputs/feedback) retained up to 18 months. Backup for free GPU: **Kaggle Notebooks**.

## Kaggle Notebooks
- **Category:** free GPU/TPU notebooks — the honest, *published-quota* counterpart to Colab · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://www.kaggle.com/docs/notebooks
- **Use when:** you need concrete, published free GPU hours for notebook ML training, no card — where Colab refuses to state quotas.
- **Permanent free tier (no card, phone verification required):** **30 GPU-hours/week** (NVIDIA P100 or 2× T4), **20 TPU-hours/week** (TPU v3-8), sessions up to **12h** (9h TPU), 4 CPU cores + ~29–30 GB RAM, 20 GB persistent disk. **Quotas reset weekly and are published** (unlike Colab).
- **Gotchas:** **phone verification required** to unlock accelerators + internet; GPU availability best-effort (queue at peak); only `/kaggle/working` (20 GB) persists — everything else is wiped on session end; P100 and T4×2 share the same weekly pool; official pages disagree on idle timeout (20 vs 60 min). Linking Colab Pro/Pro+ adds +15/+30 GPU-hrs/week (paid add-on).

## Free protein structure prediction & design
- **Category:** scientific / bio-ML — protein folding + de-novo design · **Verified:** 2026-07-11 ✅ (⚠️ partial on some per-service quotas)
- **Use when:** you need to fold or design proteins without local GPUs. Four genuinely-free paths — pick by need:
  - **NVIDIA build.nvidia.com / BioNeMo** (best all-rounder) — hosted API endpoints for **AlphaFold2, ESMFold, RFdiffusion, ProteinMPNN, Boltz-2, DiffDock**; free via NVIDIA Developer Program credits: **1,000 on signup, expandable to 5,000** (add a business email to activate a free 90-day AI Enterprise license). No card; login + `nvapi` key required. Covers *both* prediction and design. Credits deplete by use (one-time pool, not renewing). Official page: https://build.nvidia.com/explore/biology
  - **AlphaFold Protein Structure DB (EBI/DeepMind)** — **200M+ precomputed structures**, permanently free, no login, no card, CC-BY-4.0 (commercial OK). Best when the protein already exists in UniProt (lookup — can't fold novel/mutant sequences). https://alphafold.ebi.ac.uk
  - **ESMFold public API (esmatlas.com)** — free, no API key, **400-residue max/sequence**. Quick single folds; shared endpoint (don't bulk-fold), history of downtime.
  - **Tamarind Bio** — permanent Free plan, 250+ models (AlphaFold, Boltz, RFdiffusion, ProteinMPNN) in-browser, login, no card; ~10 jobs/mo (unverified — JS page). Free Academic plan (more jobs) for university/gov/non-profit email.
  - **ColabFold** — free AlphaFold2/ESMFold via a Colab notebook (subject to Colab's free-GPU limits above).
- **Gotchas:** NVIDIA credits are a finite pool that deplete, then require self-hosting the NIM or paying; ESMFold's 400-residue cap + reliability; AlphaFold DB is lookup-only with attribution required; Tamarind's Free plan is positioned for non-proprietary data.

---

# Backend Services & Dev Tools

## Clerk
- **Category:** auth / user management (drop-in prebuilt UI) · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://clerk.com/pricing
- **Use when:** drop-in prebuilt auth (sign-in/up, user profiles, org management) for a web/SaaS app — especially React/Next.js — expecting under ~50k returning users.
- **Permanent free tier (Hobby, no card):** **50,000 MRU** (Monthly Retained Users) + 100 organizations per app, 3 social/OAuth connections, 3 dashboard seats. ⚠️ MRU, not MAU — a user counts only if they return **24h+ after signup**, so throwaway signups don't count (changed from 10k MAU on Feb 5, 2026).
- **Free auth methods:** email codes/links, username/password, Web3. **Pro-gated ($25/mo):** passkeys, SMS codes, **MFA**, custom email templates, custom session lifetime, remove-branding.
- **Student:** ✅ **Clerk Pro FREE via GitHub Student Pack** (~$240/yr value — MFA, 1 enterprise connection, custom branding included; SMS excluded).
- **Gotchas:** MFA is NOT free (Pro-gated — surprises people expecting basic 2FA); free tier shows Clerk branding; overage past 50k MRU starts at $0.02/MRU/mo.

## Resend
- **Category:** transactional + marketing email API (developer-first) · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://resend.com/pricing
- **Use when:** a developer-first email API for auth emails/receipts/notifications on a side project or MVP — seconds to integrate (React Email + clean SDK), no card.
- **Permanent free tier (no card):** **3,000 emails/month** with a **100 emails/day** hard cap, **1 domain**, 30-day retention, 10k automation runs/mo, 1,000 marketing contacts. Default rate limit 10 req/s per team.
- **Gotchas:** the binding constraint is **100/day** — you can't burst the full 3,000; 1 domain only; each recipient (To/CC/BCC) counts toward quota, and received (inbound) emails count too. Pro $20/mo (50k emails, no daily cap).

## Sentry
- **Category:** error monitoring / tracing / session replay · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://sentry.io/pricing/
- **Use when:** real error tracking plus light tracing/replay for a solo dev or single project.
- **Permanent free tier (Developer, $0, 1 user):** **5k errors/mo**, 5M tracing spans/mo, 50 session replays/mo, 1 cron + 1 uptime monitor, 5 GB logs, 1 GB attachments, 30-day retention, 10 dashboards.
- **Student:** ✅ **far more generous via GitHub Student Pack** — free 1 year with **unlimited members, 50k errors, 500 replays, $20/mo Seer credits**. Use this if you're a student.
- **Gotchas:** single user only (collaboration needs paid Team); 30-day retention; every new account auto-starts a 14-day Business trial that reverts to Developer (don't assume those features persist); the spans model replaced the old "transactions" — stale-article numbers don't apply.

## PostHog
- **Category:** all-in-one product analytics / session replay / feature flags / error tracking / data warehouse · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://posthog.com/pricing
- **Use when:** one free-forever stack for analytics + replay + flags + experiments + surveys + error tracking + data warehouse instead of stitching separate tools.
- **Permanent free tier (free-forever monthly allotment per product, no card):** **1M analytics events/mo**, **5,000 web session replays/mo** (2,500 mobile), **1M feature-flag requests/mo**, 1,500 survey responses, 1M data-warehouse rows, 100k error events, 50 GB logs. Set a **$0 billing limit per product to never be charged**.
- **Startups:** $50,000 credits (12 months) if <2 years old and <$5M raised (+ ~$12k partner perks).
- **Gotchas:** usage-based — exceeding a product's free allotment auto-bills unless you set the $0 cap; pick US or EU region at signup (can't easily migrate data later); some newer products (Logs, Inbox, Workflows) are beta with changeable limits.

## ngrok
- **Category:** secure tunnels — expose localhost / webhooks to the internet · **Verified:** 2026-07-11 ✅ confirmed
- **Official pricing:** https://ngrok.com/pricing
- **Use when:** expose a local dev server or webhook receiver to the public internet fast (demos, callback testing, local integration work).
- **Permanent free tier (no card; account + authtoken required):** **1 static `*.ngrok-free.app` domain** (name auto-assigned), up to **3 concurrent tunnels/agents**, **1 GB/mo egress**, 20k HTTP requests/mo, 5k TCP connections/mo, 1 user.
- **Gotchas:** every free HTTP endpoint shows a **browser interstitial warning** (bypass with the `ngrok-skip-browser-warning` header); you can't choose your subdomain name; TCP endpoints require card verification; TLS endpoints unavailable. The "$5 one-time credit" is a trial, not the permanent tier. Alternative: Cloudflare Tunnel (free, no interstitial).

---

# Student Benefits

## GitHub Student Developer Pack
- **Category:** the master student bundle — **the single highest-leverage free-infra move for any enrolled student** · **Verified:** 2026-07-10 ✅ confirmed
- **Official page:** https://education.github.com/pack
- **Eligibility:** 13+, currently enrolled in a degree/diploma-granting course, verified via school email and/or dated proof of enrollment (GitHub Global Campus). Re-verification is periodic; benefits lapse at graduation.
- **Headline offers (verified on the pack page itself):**
  | Offer | Value | Duration/notes |
  |---|---|---|
  | GitHub Pro | free | while a student — 3,000 Actions min/mo, 180 Codespaces core-hrs/mo, 2 GB Packages |
  | GitHub Copilot Student | free | ⚠️ new plan sign-ups **temporarily paused** at fetch time; auto model selection only; eligibility rechecked monthly |
  | DigitalOcean | **$200 credit** | promo through **7/31/26**; excludes all GPU/inference products |
  | Microsoft Azure | $100 credit + 25+ free services | 18+ only (13–17 get services, no credit) |
  | Heroku | $13/month credit | for 24 months (~$312 total) |
  | MongoDB Atlas | $50 credit + $150 cert voucher | apply code within 90 days; credits usable 12 months |
  | Name.com | 1 free domain | 25+ TLDs (.dev, .app, .live…) — **Namecheap is gone** |
  | JetBrains | all IDEs free | renewed annually while a student |
  | Sentry | 50k errors, 100k transactions | 1 year, renewable; on-demand spend disabled |
  | Datadog | Pro, 10 servers | 2 years |
  | Frontend Masters | all courses | 6 months |
  | Stripe | fee waiver | on first $1,000 processed |
  | Also: GitKraken 6 mo, DataCamp 3 mo, Educative 6 mo, Travis CI private builds, Bootstrap Studio, Notion Education+AI | | |
- **Gotchas:** partner checkouts (DigitalOcean, Heroku) may still require a card on their side. Time-boxed offers start burning when activated — activate when you'll actually use them, not all at once.
- **Not in the pack (verified absent, despite stale articles):** Google Cloud, Railway, Fly.io, Render, Vercel, Cloudflare, Supabase, Neon, Upstash, Trigger.dev, Inngest, Firecrawl, Groq, Gemini, Oracle. The pack's DB partner is MongoDB; BaaS partner is Appwrite; scraping partner is Zyte.

## Other student/education offers found (outside the pack)
- **Firecrawl Student Program:** 10,000 one-time credits, code `STUDENTEDU`, academic email (see Firecrawl above).
- **Cloudflare for Students:** 12 months of Workers Paid free — US-only, 18+, .edu billing email.
- **MongoDB for Educators:** $500 Atlas credits (educators, not students).
- **v0 (Vercel) students:** 1 year premium free, but limited to ~14 named universities so far.
- **Google:** 200 Google Skills *learning* credits (labs, not infra).

---

## Non-student "free money" programs worth knowing (all verified on official pages)
- **Neon Startup Program:** up to $200k Neon + Databricks credits — self-funded startups with <$1M qualify.
- **Render for Startups:** up to $100k credits (VC-funded); migration credits up to $10k.
- **Groq for Startups:** $10k credits, application-based.
- **Upstash Open Source:** up to $1,000/mo cost coverage (windowed applications).
- **Neon Open Source:** up to $5k/yr. · **Neon Creator Program:** fully sponsored Scale-plan account.

---

# Operational Tricks — Common Scraping / Probing Problems & Fixes

> When you hit a wall scraping, probing, or hammering a free tier, the block lives at a *specific layer* — find the layer and beat **that**, don't give up on the whole job. Each problem below lists options as an **escalation ladder: cheapest/lowest-effort first**, only climb when the layer above fails. Verified 2026-07-11.
>
> **Scope:** for targets you own or have permission to test (your own apps, contracted pentest scope, CTF, public data you're allowed to collect). Rotate ethically — the point is beating *technical* rate limits and fingerprinting, not evading authorization.
>
> **Core resources referenced below (keep these handy):**
> - **Webshare free proxies** — 10 proxies + 1 GB bandwidth/month, **permanent, no credit card**, HTTP + SOCKS5, 50+ countries, same 99.97% uptime as paid: https://www.webshare.io/features/free-proxy
> - **User-agent pool** — rotate through a list of ~100 real browser User-Agents (desktop + mobile Chrome/Safari/Edge/Android). Maintained public sources: `github.com/microlinkhq/top-user-agents` (auto-updated real browser UAs, also on npm), `useragents.me` (most-common UAs as JSON/CSV), or the Python `fake-useragent` library. Load the list, pick a random one per session.

## The mental model (one line)

Every block sits at a layer: **quota → IP → HTTP fingerprint (headers/UA) → TLS fingerprint → JS/browser fingerprint → CAPTCHA/WAF challenge.** Match your effort to the layer that's actually blocking you; over-tooling (spinning a stealth browser when a header fix would do) is slow and wasteful.

---

## Problem 1 — Rate limited (HTTP 429 / "quota exceeded" / free-tier cap hit)

**Symptom:** `429 Too Many Requests`, `Retry-After` headers, sudden empty responses, or a free-tier daily/monthly quota exhausted mid-job.

**Why:** the service is counting requests per IP, per API key, per account, or per project and you crossed the threshold.

**Options (climb only as needed):**
1. **Backoff + jitter first.** Exponential backoff (1s → 2s → 4s → 8s…) with random jitter, and honor the `Retry-After` header if present. Fixes transient/burst limits with zero infra. This alone clears most "soft" limits (Upstash, cron-job.org, most APIs).
2. **Throttle deliberately** — put work through a queue/scheduler so you never exceed the rate: **Upstash QStash** (1k msgs/day free) or **Inngest** (50k executions/mo free, concurrency control) to pace calls under the limit instead of racing into 429s.
3. **Rotate IPs** (when the limit is per-IP) — route requests through **Webshare's 10 free proxies** round-robin; each proxy = a fresh rate-limit bucket. See Problem 3 for the proxy setup.
4. **Rotate keys/accounts** (when the limit is per-key or per-project) — many free tiers count per project/org (Gemini per-project, Groq per-org, GitHub per-repo-owner). Multiple free projects = multiplied quota. *Load-bearing caveat: a torched account is yours to lose — one flag, then decide; ToS-sensitive, so keep it to targets/services where multi-account is allowed.*
5. **Spread across providers** — for LLM calls, fan out across Gemini free + Groq free + others; for scraping, across Webshare + a free scraping-API tier (Problem 4). No single bucket gets hammered.
6. **Cache aggressively** — dedupe identical requests; never re-fetch a URL you already have. The cheapest request is the one you don't make.

---

## Problem 2 — Flagged / blocked as a bot while scraping or probing (403, silent block, fingerprinted)

**Symptom:** `403 Forbidden`, endless redirects, a "please enable JavaScript" shell, or subtly wrong/empty data even though the URL works in your real browser.

**Why:** the site fingerprints you above the IP layer — default `python-requests`/`curl` User-Agent, missing/implausible headers, a non-browser TLS handshake, or an automation-driven browser (`navigator.webdriver`, CDP artifacts).

**Options (climb only as needed):**
1. **Rotate the User-Agent** — the first thing every WAF checks. Pull from a pool of ~100 real browser UAs (see the public sources in the resource note above), pick a random one per session. *But UA alone is weak in 2026* — a mobile-Safari UA over a Python TLS handshake is an instant tell, so pair it with the next step.
2. **Send a full, consistent header set** — real `Accept`, `Accept-Language`, `Accept-Encoding`, `Referer`, `Sec-CH-UA` client hints, and cookies that *match* the UA you claim (a Chrome UA needs Chrome's header order/values). Mismatch = flagged.
3. **Impersonate the TLS fingerprint** — this is the layer most scrapers get blocked on and don't realize. Use **`curl_cffi`** (Python) or **`got-scraping`** (Node) to send Chrome/Safari's exact TLS + HTTP/2 fingerprint. Independent 2026 benchmarks: this is the highest-ROI fix, fast, and defeats the layer that plain header-spoofing can't. **Try this before reaching for any browser.**
4. **Human-like pacing** — randomized delays, no perfectly-uniform intervals, don't parallelize 200 requests from one identity. Behavioral analysis catches metronomic traffic.
5. **Stealth browser** (only when JS execution is genuinely required) — **`nodriver`** (Python; by the undetected-chromedriver author, custom DevTools, no `navigator.webdriver` tell — won a 2026 Cloudflare benchmark with zero blocked targets) or **Camoufox** (Firefox with C++-level fingerprint spoofing, beats JS/TLS layers). Skip legacy Selenium/`undetected-chromedriver` and vanilla Playwright — Playwright forks fail on automation-protocol detection regardless of patching.
6. **Combine** — hardest targets need TLS spoofing **+** stealth browser **+** residential proxy (Problem 3) **+** realistic behavior together. No single trick beats a modern WAF alone.

---

## Problem 3 — IP banned / blocked entirely (whole IP or subnet blacklisted)

**Symptom:** every request from your IP fails (even in a real browser), or works elsewhere but not from your server/cloud IP (datacenter ranges are often pre-banned).

**Why:** the target blacklisted your specific IP after abuse detection, or blocks entire cloud/datacenter ASNs on sight.

**Options (climb only as needed):**
1. **Webshare free proxies (start here)** — 10 rotating proxies + 1 GB/mo, permanent, no card. Round-robin them; each request exits from a different IP. Enough for light/medium jobs. Datacenter IPs, so fine for lenient targets.
2. **Free public proxy lists** (throwaway, low-stakes only) — **ProxyScrape** free API (`api.proxyscrape.com`, HTTP/SOCKS4/SOCKS5 lists), free-proxy-list.net, geonode free list. Free but slow, short-lived, and often already-banned — validate each proxy before use and expect high failure rates.
3. **Tor** — free rotating exit IPs (`torsocks` / SOCKS5 on `127.0.0.1:9050`, `NEWNYM` to rotate). Effectively free residential-ish egress, but slow and many sites hard-block known Tor exit nodes.
4. **Rotate cloud egress** — cheap trick if self-hosting: redeploy across regions or recycle instances on Fly.io / Cloud Run to get fresh IPs; or front requests through Cloudflare Workers (100k req/day free) so traffic exits Cloudflare's trusted ranges, not your flagged IP.
5. **Residential / mobile proxies** (when datacenter IPs are auto-banned) — the real fix for hard targets that block all datacenter ASNs. Paid (Webshare residential, IPRoyal pay-as-you-go, Bright Data). No meaningful permanent free tier here — budget a few dollars when the target demands it.

**Datacenter vs residential rule of thumb:** free/Webshare = datacenter IPs → fine for lenient sites, instantly flagged by aggressive WAFs (Cloudflare, DataDome, PerimeterX). Those need residential/mobile IPs to look like a real user.

---

## Problem 4 — Content is JavaScript-rendered (HTML comes back empty / no data)

**Symptom:** the page shows data in a real browser, but your fetched HTML is a near-empty shell — the content loads via JS after page load.

**Why:** it's a SPA (React/Vue/etc.); data arrives through a background XHR/GraphQL call and gets rendered client-side, so the raw HTML has nothing.

**Options — and option 1 is almost always the right one:**
1. **Reverse-engineer the API (do this first).** Open DevTools → **Network tab** → filter XHR/Fetch → reload → find the JSON/GraphQL request that actually carries the data. Hit *that* endpoint directly: it's faster, cleaner (structured JSON, no HTML parsing), and skips rendering entirely. *"No public API" is where the work starts, not where it stops* — the internal API is right there in the Network tab. Copy as cURL, replay, strip to the minimal required headers/tokens.
2. **Headless browser** (when the API is obfuscated, token-signed, or truly requires JS) — **Playwright** or **`nodriver`** to render the page and read the DOM after hydration. Heavier and slower than option 1 — only when reverse-engineering the endpoint isn't worth the time.
3. **Managed scraping API with JS rendering** (offload the browser fleet) — free tiers that render JS for you:
   - **ScraperAPI** — **1,000 credits/month recurring free** (5 concurrent), JS render + proxy rotation bundled — the only one with a *recurring* free tier.
   - **ScrapingBee** — 1,000 credits (one-time trial, no recurring free).
   - **ScrapingDog** — 200 free credits to start.
   - **Firecrawl** — 1,000 credits/mo free (see main reference above), returns LLM-ready markdown, best when feeding an AI/RAG pipeline.
4. **Mobile app endpoints** — if the web is locked down, the mobile app often hits a cleaner, less-defended internal API. Proxy the app through mitmproxy/Charles/Burp to read its calls, then replay them.

---

## Problem 5 — CAPTCHA / Cloudflare / WAF challenge wall (interstitial, "checking your browser", hCaptcha/Turnstile)

**Symptom:** a Cloudflare "checking your browser" interstitial, a CAPTCHA, an hCaptcha/reCAPTCHA/Turnstile widget, or a JS challenge (IUAM) blocking the page.

**Why:** the target runs an active anti-bot WAF (Cloudflare, DataDome, PerimeterX, hCaptcha) that demands a challenge before serving content.

**Options (climb only as needed):**
1. **Don't trigger it in the first place** — most challenges fire *because* you already failed Problems 2/3. Combine a good residential IP + TLS impersonation + realistic headers and the challenge often never appears. Fix the fingerprint before fighting the wall.
2. **Find the API behind the wall** — the challenge usually guards the HTML page, not necessarily every internal API endpoint. Check the Network tab (Problem 4): sometimes the JSON API is reachable directly with a valid session cookie once, or isn't challenge-gated at all.
3. **Reuse a solved session** — solve the challenge *once* in a real browser, export the `cf_clearance` / session cookies, and replay them (they're valid for a window). Pair with the *same* IP + UA + TLS fingerprint used to solve it, or the cookie is rejected.
4. **Stealth browser to auto-pass** — **`nodriver`** or **Camoufox** pass most Cloudflare IUAM/JS challenges outright (the 2026 benchmark leader for exactly this). **FlareSolverr** is a self-hostable proxy that solves Cloudflare IUAM automatically — free, though it lags Cloudflare's newest challenge versions (cat-and-mouse).
5. **CAPTCHA solver services** (last resort, for actual image/checkbox CAPTCHAs) — **2Captcha** or **CapMonster** / **CapSolver** via API; cheap (~$1–3 per 1,000 solves) but not free. Only worth it when a human-solvable CAPTCHA is unavoidable and the data justifies the cost.

**Reality check:** aggressive WAFs are an active arms race — no method is permanent, and a stack that works today may break next month. Budget for iteration, keep `nodriver`/Camoufox updated, and always try the "reach the underlying API" route before committing to a browser-based bypass.

---

# Choosing an API Protocol — REST vs GraphQL vs gRPC

> **TL;DR default:** **REST** for anything public, browser-facing, or simple. **GraphQL** when many different clients need to shape their own queries over a complex, related data graph. **gRPC** for internal service-to-service calls that are high-frequency, low-latency, or streaming. Most real systems end up **mixing them**: gRPC between backend services, REST or GraphQL at the edge for clients.

## Quick decision table

| Your situation | Pick | Why |
|---|---|---|
| Public API third parties will consume | **REST** | Universal tooling, curl-able, HTTP caching, everyone already knows it |
| Browser/mobile frontend, simple CRUD | **REST** | Simplest; HTTP caching + CDN work out of the box |
| One backend, many clients (web + iOS + Android) each needing different fields | **GraphQL** | Each client queries exactly what it needs — no over/under-fetching, no per-view backend endpoints |
| Deeply related/nested data, avoid many round-trips | **GraphQL** | Fetch a whole object graph in one request |
| Rapidly evolving frontend, don't want to ship a backend endpoint per screen | **GraphQL** | Frontend reshapes queries without backend changes |
| Internal microservice ↔ microservice, high call volume | **gRPC** | Binary Protobuf + HTTP/2 = lower latency + throughput at scale |
| Real-time streaming (telemetry, bidirectional) | **gRPC** | Native client/server/bidirectional streaming |
| Polyglot backend needing a strict, versioned contract | **gRPC** | Protobuf `.proto` = single source of truth, generates typed clients in every language |
| Public API **or** direct browser client | **NOT gRPC** | Browsers can't speak gRPC natively (needs a gRPC-Web + Envoy proxy); not curl-friendly |

## "Is gRPC's speed really that good?" — honest answer: **yes, but only where it matters**

The speed advantage is **real and measurable**, and it comes from three concrete things, not hype:
1. **Protobuf binary serialization** — smaller payloads and faster encode/decode than JSON (JSON is text, parsed at runtime; Protobuf is a compact binary schema).
2. **HTTP/2 multiplexing** — many concurrent streams over one persistent connection, no per-call TCP/TLS handshake, no HTTP-level head-of-line blocking.
3. **Streaming** — push data as it's produced instead of poll-and-response.

In chatty internal-RPC benchmarks gRPC commonly shows **~2–10× higher throughput / lower latency** than JSON-over-REST. **But the win shrinks or vanishes when:**
- Call volume is low (a few requests/sec) — the serialization/transport savings are microseconds you'll never notice.
- The payload is one big blob (transfer time dominates; Protobuf's parsing edge barely helps).
- **The real bottleneck is elsewhere** — a slow DB query, an external API, or disk I/O. gRPC makes the *transport* fast; it does nothing for a 300 ms database call. For a typical CRUD app dominated by DB time, switching REST→gRPC often moves the needle by single-digit milliseconds — invisible to users.

**So:** reach for gRPC when you have **high-frequency internal calls or streaming**, where transport overhead is a genuine share of latency. Don't adopt it for a public API, a browser client, or a low-traffic service and expect a meaningful speedup — there you're paying gRPC's real costs (proxy for browsers, harder debugging — it's binary, not curl-able, needs `grpcurl`/reflection; worse ecosystem for external consumers) to shave microseconds nobody feels. **REST's simplicity, cacheability, and universal tooling usually win at the edge.**

## When to choose GraphQL vs REST (the more common decision)

**Choose GraphQL when:**
- Multiple clients need **different shapes** of the same data (web wants 5 fields, mobile wants 2) — one query language serves all, no `?fields=` hacks or per-client endpoints.
- Data is a **connected graph** (user → posts → comments → authors) and REST would force 4 round-trips or a bespoke aggregate endpoint — GraphQL fetches it in one.
- The **frontend iterates fast** and you don't want a backend deploy every time a screen needs a new field.
- You want a **strongly-typed, self-documenting, introspectable** schema clients can explore.

**Choose REST when:**
- The API is **public** / consumed by third parties — REST is the lingua franca; GraphQL raises the learning curve for consumers.
- Data needs are **simple and stable** (basic CRUD) — GraphQL is overkill; a few REST endpoints are clearer.
- You lean hard on **HTTP caching / CDNs / ETags** — REST caches per-URL for free; GraphQL POSTs everything to one endpoint, so caching needs extra machinery (persisted queries, client-side normalized caches like Apollo/urql).
- You want **operational simplicity** — plain HTTP semantics, easy monitoring, easy rate-limiting.

**GraphQL's real costs (don't ignore):** harder caching; the **N+1 query problem** on the server (needs DataLoader-style batching or your DB gets hammered); rate-limiting and abuse protection need **query depth/complexity analysis** (a malicious deep nested query can DoS you); file uploads are awkward; and it's genuinely more moving parts than REST. If you can't articulate a specific over-fetching or multi-client pain GraphQL solves, **start with REST** — you can always add a GraphQL layer later.

## Applying this to common project types
- **AI agents / MCP servers / LLM tool-calling:** the ecosystem is JSON over HTTP (MCP itself is JSON-RPC over stdio/HTTP/SSE). Use **REST/JSON** for tool endpoints — universal, model-friendly, debuggable. gRPC gives you nothing here and models emit JSON natively.
- **Public / customer-facing SaaS API:** → **REST** with an OpenAPI spec (drives docs + typed SDKs). Add GraphQL only if a rich dashboard with many varied data shapes justifies the caching/complexity cost.
- **Robotics / IoT / drones:** ROS 2 uses **DDS** (not gRPC) for its pub/sub; but for a ground-station ↔ services control plane or high-rate telemetry streaming, **gRPC's streaming** is a strong fit. REST/GraphQL for the operator-facing web console on top.

---

*Generated 2026-07-10; expanded 2026-07-11 across four rounds — tricks + API-protocol guide; Serper; AWS/Azure/GitHub Models+Foundry/Hugging Face/Colab/protein-servers; and a builder/AI batch (OpenRouter, Together, Mistral, Cerebras, Pinecone, Qdrant, Tavily, Brave, Clerk, Resend, Sentry, PostHog, Turso, ngrok, Kaggle, PlanetScale). Method: every free-tier number is pulled from official vendor pages and cross-checked by an independent adversarial verifier per product. Corrections the verify pass caught and folded in (flagged ⚠️): Upstash free DB count, Trigger.dev Large-2x price, Mistral Scale-tier labels, Cerebras vision spec, Turso phantom "active DB" cap. One-time/metered credits (Serper, AWS/Azure signup, NVIDIA protein, Brave $5/mo, ngrok $5) are labeled as such, not as permanent free tiers. Fast-moving traps — AWS's July-2025 overhaul, Colab's unpublished GPU limits, and the Together AI / PlanetScale free-tier removals — are in Stale-article traps. Tricks section verified against Webshare, public user-agent lists, current scraping-API free tiers, and a 2026 anti-bot benchmark. Protocol section is architectural guidance, not vendor pricing.*
