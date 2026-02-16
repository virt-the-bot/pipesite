# TASK.md — Pipesite

## Phase 1: Foundation & MVP Pipeline

### 1.1 Project Setup
- [ ] Initialize TypeScript monorepo with workspaces (packages/*)
- [ ] Set up shared config: tsconfig, eslint, prettier
- [ ] Set up testing framework (Vitest)
- [ ] Create shared types package (`packages/core`) — business model, pipeline states, DB schema
- [ ] Set up PostgreSQL schema + migrations (Drizzle ORM)
- [ ] Create `.env.example` with all required API keys documented

### 1.2 Scraper (`packages/scraper`)
- [ ] Integrate Outscraper API for Google Business Profile data
- [ ] Build scraper module: search by location + category, extract business data (name, address, phone, hours, photos, website, reviews, category)
- [ ] Implement qualification logic: filter businesses without websites (or with clearly outdated/broken ones)
- [ ] Store scraped businesses in DB with `SCRAPED` → `QUALIFIED` state transitions
- [ ] Rate limiting and error handling for API calls
- [ ] Unit tests for qualification logic

### 1.3 Basic Site Generator (`packages/generator`)
- [ ] Create 3 initial HTML/CSS templates (restaurant, service business, retail)
- [ ] Build template engine that populates templates with business data
- [ ] AI prompt system to customize content (taglines, descriptions, CTAs) based on business type
- [ ] Generate static HTML/CSS/JS output for each business
- [ ] Unit tests for template generation

### 1.4 Deployer (`packages/deployer`)
- [ ] Integrate Cloudflare Pages API (Wrangler CLI or direct API)
- [ ] Deploy generated sites as preview URLs
- [ ] Track deployment state in DB (`GENERATED` → `DEPLOYING` → `DEPLOYED`)
- [ ] Handle deployment failures and retries
- [ ] Unit tests for deployment logic

### 1.5 Pipeline Orchestrator
- [ ] Build main pipeline runner that processes businesses through each stage
- [ ] Implement job queue (BullMQ or simple DB-based queue)
- [ ] Configurable concurrency and rate limits
- [ ] Pipeline status logging
- [ ] End-to-end test: scrape → generate → deploy for one business

## Phase 2: AI Planning & Quality

### 2.1 Site Planner (`packages/planner`)
- [ ] AI-driven business analysis: what does this type of business need on their website?
- [ ] Web search integration: research best-converting features for the business category
- [ ] Generate a site plan: pages, sections, features, content strategy, color scheme
- [ ] Category-specific feature mapping (e.g., restaurants → menu + reservations, salons → booking + gallery)
- [ ] Store plans in DB linked to business

### 2.2 Advanced Templates
- [ ] Expand template library: 10+ category-specific designs
- [ ] Dynamic section system: AI picks which sections to include based on plan
- [ ] Color scheme and typography customization per business
- [ ] Responsive design for all templates
- [ ] Photo gallery integration

### 2.3 Image Enhancement
- [ ] Integrate image AI (Bananana or similar) for photo enhancement
- [ ] Auto-crop, color-correct, and upscale scraped business photos
- [ ] Generate placeholder images when no photos available
- [ ] Before/after comparison for admin review

## Phase 3: Outreach & Payments

### 3.1 Email System (`packages/outreach`)
- [ ] Integrate email provider (Resend or SendGrid)
- [ ] Design email template: preview screenshot + "See your new website" CTA + pricing
- [ ] Find business owner email from scraped data (or secondary lookup)
- [ ] Email sending with rate limits (100/day target)
- [ ] Track email state: SENT, OPENED, CLICKED, BOUNCED
- [ ] Unsubscribe/opt-out handling

### 3.2 Payment Flow
- [ ] Stripe integration: generate payment links per business ($499)
- [ ] Webhook handler for successful payments
- [ ] On payment: trigger site activation (custom domain setup)
- [ ] Payment tracking in DB

### 3.3 Site Activation
- [ ] Custom domain connection flow via Cloudflare
- [ ] DNS setup instructions for business owner
- [ ] SSL auto-provisioning (Cloudflare handles this)
- [ ] Final site deployment with custom domain

## Phase 4: Admin Dashboard

### 4.1 Dashboard Setup (`packages/dashboard`)
- [ ] React + Vite setup
- [ ] API layer (Express or tRPC) for dashboard backend
- [ ] Authentication (simple password-based for single admin)

### 4.2 Dashboard Features
- [ ] Business list view with search, filters (state, category, location)
- [ ] Pipeline overview: counts per stage, visual funnel
- [ ] Individual business detail view: all data + site preview iframe
- [ ] Site preview approval/rejection workflow
- [ ] Outreach tracking: email stats, response rates
- [ ] Revenue dashboard: payments, conversion rates, projections
- [ ] Manual trigger controls: re-scrape, regenerate, re-send email

## Phase 5: Optimization

- [ ] A/B test different email subject lines and templates
- [ ] Track which business categories convert best
- [ ] Template performance analytics (which designs get more payments)
- [ ] Automated follow-up emails for non-responders
- [ ] Batch processing improvements for scale

---

## 🔍 Needs Human Review

*(Tasks that need João's input before proceeding)*

- [ ] **API Key Selection** — Which scraping API to use? Outscraper ($3/1000 records) vs SerpAPI ($50/mo for 5000 searches) vs Bright Data. [NEEDS_INPUT] (flagged 2026-06-17)
- [ ] **Hosting Confirmation** — Cloudflare Pages free tier allows 500 deploys/month and 1 build at a time. Sufficient for MVP but may need paid plan at scale. Confirm this is acceptable. [NEEDS_INPUT] (flagged 2026-06-17)
- [ ] **Database Hosting** — Where to host PostgreSQL? Options: Neon (free tier), Supabase (free tier), Railway, or local. [NEEDS_INPUT] (flagged 2026-06-17)
- [ ] **Email Provider** — Resend ($0 for 100 emails/day on free tier, perfect for MVP) vs SendGrid. [NEEDS_INPUT] (flagged 2026-06-17)
- [ ] **Image Enhancement API** — "Bananana" mentioned — need to confirm exact service/API. [NEEDS_INPUT] (flagged 2026-06-17)
