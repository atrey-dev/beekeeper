# beekeeper 🐝

An **AI-readable reference for free infrastructure** — built to be fed to an AI agent so it can pick free tools and unblock itself when it hits a wall.

Two files, both plain Markdown so any model can parse them as ground truth.

## 📂 [`FREE-TIERS.md`](./FREE-TIERS.md)

A verified catalog of **40+ free tiers** across hosting, databases, cron/CI, LLM & ML APIs, vector DBs, agent-search, auth, email, observability, GPUs, and scientific compute — plus:

- a **"need X → use Y"** decision table at the top,
- an **Operational Tricks** ladder (rate limits, proxies, bot detection, JS-rendered scraping, CAPTCHA),
- a **REST vs GraphQL vs gRPC** protocol-choice guide.

**Every number is pulled from the vendor's official pricing page** and cross-checked by an independent adversarial verifier — no blog-trust. One-time/metered credits are labeled as such (not passed off as permanent free tiers), and fast-moving traps — AWS's 2025 free-tier overhaul, Together AI and PlanetScale killing their free tiers, Colab's deliberately-unpublished GPU limits — are called out in a **Stale-article traps** section.

## 📂 [`SOLVED.md`](./SOLVED.md)

An **"AI's Stack Overflow"** — a growing log of specific problems and the fixes that *actually worked*, formatted so an agent matches on **symptom → applies the confirmed fix → escalates only if it fails**.

## How to use

Point your AI / coding agent at these files — in its context window, as a retrieval tool, or vendored into your repo. When it needs free infrastructure or hits a blocker, it reads the relevant entry instead of guessing from stale training data.

## ⚠️ Freshness

Free tiers change constantly. Every entry is **dated**; re-verify anything older than ~3 months against the linked official page before relying on it. Last major update: **2026-07-11**.

## Contributing

Found a changed limit, a dead free tier, or a fix that worked? Open a PR. Two rules:

1. Back every free-tier claim with an **official source** (vendor pricing/docs page), and every solution with a **real outcome** — not a hypothesis.
2. Keep entries **vendor-neutral and reusable** — no project-specific or personal details, so anyone can feed this to their AI.

---

Maintained by [atrey.dev](https://atrey.dev).
