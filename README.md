<p align="center">
  <img src="assets/banner.svg" alt="Troy Shimkus: I direct AI to ship real software." width="100%">
</p>

<p align="center">
  <a href="https://troyshimkus.com"><img alt="troyshimkus.com" src="https://img.shields.io/badge/troyshimkus.com-1A7FAA?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/troyshimkus"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-troyshimkus-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://serendipitytechnology.com"><img alt="Serendipity Technology" src="https://img.shields.io/badge/Serendipity_Technology-1F2937?style=flat-square"></a>
  <img alt="Open to senior engineering roles" src="https://img.shields.io/badge/open_to-senior_engineering_roles-F7B06A?style=flat-square">
</p>

## Hi, I'm Troy

I'm a software engineer and the founder of [Serendipity Technology](https://serendipitytechnology.com). I build and run production software for small businesses and mission-driven organizations, mostly on my own, by directing a fleet of AI coding agents.

The way I work is simple to say and harder to do well. I own the architecture, the security model, and the final call. AI does the heavy lifting under that direction, and nothing reaches production without a review that's sized to what it could break. It's how one engineer keeps a multi-tenant platform with 100+ containers healthy while still shipping features every week.

Before Serendipity went full time I spent 12 years at PowerSchool in implementation and professional services leadership, supporting 150+ school districts. I've been in technology for more than 20 years.

## What I build

**SaaS products, multi-tenant from day one**

| Product | What it does | Under the hood |
|---|---|---|
| **[Upfront](https://serendipitytechnology.com/services/upfront)** | Quote, approve, and get paid on one branded page. Money lands in each business's own Stripe account. Also does recurring billing, e-signature, and a running statement of account. | Next.js, TypeScript, Drizzle, Postgres with forced row-level security, Stripe Connect + Billing, Logto |
| **[Sabal](https://getsabal.com)** | Membership and committee management for clubs, caucuses, and nonprofits. One roster per person, modules on top (Projects, Membership, dues, renewals, preferences). | Same house stack. Membership status is computed from an append-only dues ledger, not a stored flag. |
| **[PrecinctWins] (http://precinctwins.com)** | Precinct-level voter data, mapping, and GOTV tracking for campaigns. Works statewide data sets with millions of records. | TypeScript front ends over a read-only data API, geocoding, and large-batch ingest |
| **Platform Console** | My owner-only control plane across every product: tenant registry, per-product config, billing view, audit log. | MFA, a pinned owner identity on every request, M2M tokens into each product, never bypasses tenant isolation |

**Managed platforms for clients**

- **Site Manager**: managed hosting and provisioning for client websites, with per-client forms, bot protection, branded staging hosts, consent handling, and SEO/analytics reporting.
- **MyBandStuff**: a commerce and ordering platform for school band programs (Flask, Postgres, Stripe), built and operated as a fractional CTO engagement. Real money, real reconciliation.
- **Self-hosted email**: a branded fork of the open-source [Keila](https://github.com/pentacent/keila) newsletter platform on Amazon SES, with deliverability and reputation work done in house.

**Civic and public-data tools**

- **[Narcan Mapping](https://volusianarcan.vercel.app)**: a public map of free naloxone locations in Volusia County, Florida.
- County meeting and agenda tooling, property-data lookups, and voter-data APIs that several of the tools above consume.

## How I work: AI-directed engineering

- **Humans decide, agents build.** Architecture, data boundaries, and security tradeoffs get settled up front. Then the work is cut into small, self-contained briefs that an agent can actually finish.
- **Review scales with blast radius.** Routine diffs get a quick pass. Anything touching payments, auth, access control, or data deletion gets an independent deep review and a staging check before it ships, even when the change is tiny.
- **Isolation by default.** Each client's credentials, data, and brand stay in their own lane. Tenants are separated in the database itself, not just in application code.
- **Written standards, not vibes.** One engineering-standards document governs security, payments, data, and deploys, and the agents work against it. Recurring problems get a canonical pattern so every client gets the same tested solution.
- **Receipts over hype.** I don't measure success by lines of code generated. I measure it by what's running, what's backed up, and what didn't break.

## The platform I run

```text
Hosting       One VPS, Docker Compose, 100+ containers across 70+ stacks
Edge          Traefik v2, Let's Encrypt, Cloudflare DNS + Turnstile
Identity      Logto (OIDC, per-app branding, org-scoped roles)
Data          Postgres with forced RLS, SQLite where it fits, nightly backups of every database to S3
Money         Stripe Connect (clients collect directly) + Stripe Billing
Messaging     Amazon SES, Twilio, self-hosted Keila
Ops           Health canaries, drift checks, and alerting to my phone
Build         Claude Code agents, spec-first briefs, gated reviews, per-change branches
```

## Tech I reach for

<p>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Flask" src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white">
  <img alt="PHP" src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white">
  <img alt="Elixir" src="https://img.shields.io/badge/Elixir-4B275F?style=flat-square&logo=elixir&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="Traefik" src="https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white">
  <img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white">
  <img alt="Stripe" src="https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white">
  <img alt="Twilio" src="https://img.shields.io/badge/Twilio-F22F46?style=flat-square&logo=twilio&logoColor=white">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white">
</p>

## Where the code is

Most of what's described above is client and customer software, so those repositories are private. The pinned repos below are public and open to read. If you're hiring and want to see more, I'm happy to walk through the private work and the architecture on a call.

## Get in touch

The best ways to reach me are [LinkedIn](https://www.linkedin.com/in/troyshimkus) or the contact form on [troyshimkus.com](https://troyshimkus.com). I'm open to senior engineering and technical leadership roles, remote or in Central Florida.
