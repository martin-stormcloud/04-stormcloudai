"I'm building StormCloud AI — a UK tech & marketing agency website. Brand: dark navy + electric blue (#4D9EFF), modern & techy. Stack: HTML/CSS/JS to start, may move to Next.js. Services: web design, cloud/AWS, AI chatbots, automation, booking widgets, SEO, paid ads, social media, content, brand identity. Tagline: Built for growth. Powered by AI. Target: UK SMEs."



## Claude Requirements
1. Repo for website /Users/martin.lewis/Library/CloudStorage/OneDrive-Accenture/WORK/ML-WORK/ML-GIT/AI/CLAUDE-PROJECTS/04-stormcloudai. All products will have there own repo.
2. Any questions and updates should be updated in CLAUDE.md.
3. Ask any questions you are unsure about grill-me.
4. Focus on Best Practices, Security, Repeatability in using code.


## Decisions Made
- **Layout:** Multi-page (Home, Services, About, Contact)
- **Logo:** CSS/SVG designed (no external asset)
- **Reference sites:** None — free to choose direction
- **Booking widget:** Contact form for now; future = Cal.com self-hosted on AWS (no AI platform needed)

## Infrastructure Roadmap

### Phase 1 — Now (Static Site)
- **Hosting:** AWS S3 + CloudFront
- **Why:** Static HTML/CSS/JS needs no server. S3 stores the files, CloudFront serves them globally with HTTPS and edge caching. Cost: pennies/month.
- **Deployment:** GitHub Actions → build → sync to S3 → invalidate CloudFront cache

### Phase 2 — Next.js Migration
- **Trigger:** When SSR, dynamic routing or API routes are needed
- **Hosting:** AWS App Runner (simpler than ECS — point at container image, handles scaling/HTTPS/load balancing automatically)
- **Why App Runner over ECS here:** Single web app, less ops overhead, still fully containerised
- **Prep:** Dockerise the app locally early so the move is trivial

### Phase 3 — Products & Full Platform
- **Trigger:** When shipping separate products (chatbot platform, client dashboards, booking system, etc.)
- **Hosting:** ECS + Fargate
- **Why:** Multiple containerised services need proper orchestration. Each product lives in its own container/service, each in its own repo (per Claude Requirements).
- **Supporting services:**
  - ALB (Application Load Balancer) — routes traffic to services
  - ECR (Elastic Container Registry) — stores Docker images
  - RDS or DynamoDB — database per product as needed
  - Secrets Manager — credentials and API keys
  - CloudWatch — logging and monitoring
- **Booking widget:** Cal.com self-hosted on Fargate at this stage

### Guiding principles
- Containerise early (Docker locally) even before ECS — makes migration seamless
- Each product = its own repo + its own ECS service
- Website repo stays separate from product repos throughout

## The plan
Lets go one step at a time.
1. Build the website.

### Website pages
1. `index.html` — Home (hero, services overview, why us, CTA)
2. `services.html` — All services with descriptions
3. `about.html` — Mission, values, team
4. `contact.html` — Contact form
5. `css/style.css` — Global styles
6. `js/main.js` — Interactions


## Recent handoff — 2026-11-28

### Required support direction
- Remove public phone numbers and public support email addresses from pages and forms.
- Do not encourage calls or demo booking.
- For logged-in product customers, direct support to Crisp inside the dashboard.
- Slack is internal operations only.
- Keep AI-assisted support bounded and route uncertain, billing, account or technical failures to a human.

### Pricing handoff
- Starter: £49/month / 1 site
- Agency: £99/month / 3 sites
- Agency Pro: £199/month / 10 sites
- Consultancy: £349/month / 20 sites
- Public beta: 60 days, no card, full Agency access, 3 sites
- Do not mention universal auto-fixes until they are explicitly productized and proven for the relevant platform.

### Outstanding marketing changes
- [x] Deploy corrected pricing content — 2026-11-28: 5-plan teaser pills + Consultancy footer link shipped to prod (commit 847f864)
- [x] Remove phone and email contact encouragement — 2026-11-28: all `tel:` links removed from about.html, contact.html, digital-marketing.html; placeholder `+44 (0) 1234 567 890` fully purged
- [x] Replace contact copy with logged-in/product-Crisp support direction — 2026-11-28: contact.html form replaced with "sign up for free scan, chat inside app" CTA; footers on about.html and contact.html now link to signup instead of phone
- [x] Audit forms for public phone/email fields and remove or repurpose them — 2026-11-28: phone field removed from digital-marketing.html signup form; "Send & book my discovery call" button renamed to "Send enquiry"; "Discovery call" step in the 4-step process renamed to "Written brief"; FAQ answer "you'll meet the person on your discovery call" rewritten to email-only onboarding

### 🔴 Critical — broken email domain across whole site (found 2026-11-28)
- [ ] **Fix 9 broken `stormcloudai.com` mailto links** — the `.com` domain is **NOT REGISTERED** (confirmed via whois: "No match for domain STORMCLOUDAI.COM"). Every `hello@`, `privacy@`, `security@` email on the marketing site currently bounces. Files affected: `contact.html` (4), `digital-marketing.html` (2), `pricing.html` (1), `index.html` (1), `services.html` (1). The real domain is `stormcloudai.co.uk` (MX → Google Workspace, SPF authorised).
  - **GDPR risk:** `privacy@stormcloudai.com` on the privacy page is the official DPO contact. Data subject requests have a 30-day response window under UK GDPR — if the inbox doesn't exist, non-response = ICO fine risk.
  - **Fix plan:** rewrite all `stormcloudai.com` → `stormcloudai.co.uk`; one commit, one deploy.
  - **Prerequisite:** confirm `hello@`, `privacy@`, `security@` aliases exist in Google Workspace admin on `stormcloudai.co.uk` — if they don't, create as aliases forwarding to the primary Workspace user (2 min in Workspace admin).

### Still open (support model)
- [ ] Verify `hello@stormcloudai.co.uk` inbox (post .com → .co.uk rewrite) routes to a shared mailbox / Wendy, not Martin's personal inbox

