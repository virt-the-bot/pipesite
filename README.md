# Pipesite

**Automated pipeline to generate websites for local businesses and sell them.**

70% of local businesses still don't have proper websites. Pipesite automates the entire process: scrape business data → generate a tailored website → email the owner with a preview + payment link.

## The Business Model

- Scrape local businesses from Google Business Profile
- Auto-generate a clean, customized website for each business
- Email the owner with a site preview + payment link ($499)
- Target: 100 emails/day × 2% conversion × $499 = **~$30k/month**

## How It Works

### Pipeline Stages

1. **Scrape** — Pull business data from Google Business Profile (name, category, hours, photos, reviews, contact info)
2. **Qualify** — Filter businesses without websites (or with terrible ones), prioritize by category/location
3. **Plan** — AI analyzes the business type and researches what makes effective websites for that category (e.g., restaurants need menus + reservations, cafés need ambiance photos + location)
4. **Generate** — Create a tailored static website using AI-driven templates with business-specific content, layout, and features
5. **Enhance** — Use image AI (Bananana/similar) to improve scraped photos for the site
6. **Deploy** — Push to hosting as a preview site
7. **Outreach** — Email the business owner with the preview link + Stripe payment link
8. **Activate** — On payment, connect custom domain and finalize the site

### Key Principles

- **No two sites look the same** — Different business categories get different designs, layouts, and features. A restaurant site ≠ a plumber's site.
- **AI-driven planning** — Before generating, the system researches what converts for that business type (web search for best practices, competitor analysis)
- **Quality over quantity** — Each generated site should look like a $2k custom job, not a template

## Tech Stack

- **Runtime:** Node.js + TypeScript
- **Database:** PostgreSQL (business tracking, pipeline state, outreach status)
- **Scraping:** Outscraper API (Google Business Profile data)
- **Site Generation:** AI (Claude/GPT) + HTML/CSS/JS templates
- **Image Enhancement:** Bananana API (or similar)
- **Hosting:** Cloudflare Pages (free tier, CLI deploy via Wrangler, CDN, custom domains)
- **Payments:** Stripe (payment links)
- **Email:** Resend or SendGrid (transactional emails)
- **Admin Dashboard:** React + Vite (lightweight admin panel)

## Project Structure

```
pipesite/
├── packages/
│   ├── core/           # Shared types, DB models, utilities
│   ├── scraper/        # Google Business Profile scraping
│   ├── planner/        # AI-driven site planning
│   ├── generator/      # Static site generation
│   ├── deployer/       # Cloudflare Pages deployment
│   ├── outreach/       # Email system
│   └── dashboard/      # Admin panel (React)
├── templates/          # Base site templates by category
├── TASK.md             # Current tasks and backlog
└── README.md
```

## Pipeline States (per business)

```
SCRAPED → QUALIFIED → PLANNING → PLANNED → GENERATING → GENERATED →
ENHANCING → ENHANCED → DEPLOYING → DEPLOYED → EMAIL_SENT →
RESPONDED → PAID → ACTIVATED → REJECTED
```

## Admin Dashboard

The dashboard provides visibility into the entire pipeline:

- **Business list** with filters by state, category, location
- **Pipeline overview** — how many businesses at each stage
- **Site previews** — view generated sites before/after enhancement
- **Outreach tracking** — email open rates, responses, conversions
- **Revenue tracking** — payments received, conversion rates

## Development Phases

See `TASK.md` for detailed tasks. High-level phases:

1. **Phase 1 (MVP):** Core pipeline — scrape → qualify → generate basic site → deploy preview
2. **Phase 2:** AI planning + category-specific templates + image enhancement
3. **Phase 3:** Email outreach + Stripe payments + activation flow
4. **Phase 4:** Admin dashboard
5. **Phase 5:** Optimization — A/B testing templates, improving conversion rates

## Setup

```bash
# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Fill in API keys: Outscraper, Cloudflare, Stripe, email provider

# Initialize database
npm run db:migrate

# Run the pipeline
npm run pipeline

# Start the dashboard
npm run dashboard
```

## License

Private — All rights reserved.
