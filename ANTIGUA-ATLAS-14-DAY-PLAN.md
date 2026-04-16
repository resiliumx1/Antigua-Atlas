# Antigua Atlas — 14-Day Launch Plan

**Brand:** Antigua Atlas
**Positioning:** Premium editorial travel directory for Antigua & Barbuda (Condé Nast Traveler feel)
**Stack:** Next.js 15 App Router + Supabase + Vercel + Mapbox/MapLibre + Lovable (admin only)
**IDE:** Claude Code primary, Lovable for admin panel
**Target:** Full MVP live at day 14 with 30+ listings, 5 paying operators, Stripe Connect tested, AI concierge, 3D map hero
**Commitment:** 10+ hrs/day, solo founder
**Start date:** Day 1 — today
**Launch date:** Day 14

---

## Pre-Flight Checklist (do BEFORE Day 1 starts)

- [ ] Buy `antiguaatlas.com` — Namecheap, Porkbun, or Cloudflare Registrar. Also grab `.co` defensively.
- [ ] Buy `antiguaatlas.travel` if available — the `.travel` TLD requires industry verification but signals legitimacy and is a premium asset. If too complex/slow, skip — `.com` is enough.
- [ ] Grab social handles immediately: `@antiguaatlas` on Instagram, TikTok, Pinterest, X/Twitter, Threads, YouTube. Even placeholder accounts — squat the name now.
- [ ] Register Google Workspace or Cloudflare Email Routing → `hello@antiguaatlas.com`, `yannick@antiguaatlas.com`
- [ ] Create a new GitHub repo: `antigua-atlas` (private initially)
- [ ] Install Claude Code locally if not already: `npm install -g @anthropic-ai/claude-code`

---

## The Phase Structure

The 14 days break into 4 phases:

| Phase | Days | Goal |
|---|---|---|
| **Phase 1: Foundation** | Days 1–3 | Stack scaffolded, DB schema, design system, first pages live |
| **Phase 2: Content & Listings** | Days 4–7 | 50+ indexable pages, listing detail, map, search, reviews |
| **Phase 3: Monetization** | Days 8–11 | Stripe Connect, booking flow, AI concierge, admin panel, operator onboarding |
| **Phase 4: Polish & Launch** | Days 12–14 | 3D map hero, SEO audit, cold pitches, launch |

---

# PHASE 1: FOUNDATION (Days 1–3)

## Day 1 — Kickoff, Accounts, Scaffolding

**Goal:** End the day with a Next.js 15 project deployed to Vercel, connected to Supabase, with schema live, design tokens defined, and accounts open. Nothing visible to users yet — foundation only.

### Hour 1–2: Accounts & Procurement (parallel tabs)

Open these simultaneously and knock them out:

1. **Domain** — buy `antiguaatlas.com` on Namecheap (~$10-13/yr). Skip WhoisGuard upsell (it's free now). Set nameservers to Cloudflare later.
2. **Cloudflare** — create account, add `antiguaatlas.com` domain. Set DNS, enable proxy on root.
3. **Vercel** — sign up with GitHub. Free Hobby tier for now.
4. **Supabase** — create new project `antigua-atlas-prod` in region `us-east-1` (closest to Caribbean for latency). Save project URL, anon key, service role key to password manager.
5. **Viator Affiliate** — apply at https://www.viator.com/affiliate. 10-min application, usually approved instantly. Save your Affiliate API key.
6. **SafetyWing Affiliate** — apply at https://safetywing.com/affiliates. Insurance for nomads. 10% recurring — plug this into every "travel tips" page.
7. **Discover Cars Affiliate** — apply at https://www.discovercars.com/affiliate-program. 70% profit share + 365-day cookie. Organic traffic only.
8. **Mapbox** — sign up, get access token. Free tier = 50k map loads/month (plenty for launch).
9. **Cloudflare R2** — create bucket `antigua-atlas-media` for image hosting (zero egress).
10. **Resend** — sign up at resend.com, verify domain. Free tier: 3k emails/month.
11. **Plausible Analytics** — sign up, add site `antiguaatlas.com`. $9/mo.
12. **PostHog** — sign up, create project. Free tier is 1M events/mo.

**Check off each one as you complete it.** Do not move to Hour 3 until these are done. This front-loads the boring admin so the rest of the week is pure build.

### Hour 3–4: Project Scaffolding (Claude Code)

Open Claude Code in your terminal inside an empty directory. Feed it this exact prompt:

```
Create a new Next.js 15 App Router project called "antigua-atlas" with:
- TypeScript strict mode
- Tailwind CSS v4
- shadcn/ui components (run init with default settings, New York style, Neutral base color)
- @supabase/ssr for server-side Supabase auth
- @supabase/supabase-js client
- Framer Motion for animations
- Lucide React for icons
- next-themes for dark mode support
- Zod for schema validation
- react-hook-form for forms
- @tanstack/react-query for client state
- Environment variable setup for NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY, NEXT_PUBLIC_MAPBOX_TOKEN, VIATOR_AFFILIATE_ID, RESEND_API_KEY
- A lib/ directory with supabase/server.ts, supabase/client.ts, and utils.ts
- Proper .gitignore including .env.local
- App Router file structure with (public) and (admin) route groups
- A basic layout.tsx with font: Fraunces (display) + Inter (body) from next/font/google
- Initialize git, make first commit
- Deploy to Vercel with: vercel --prod

After scaffolding, verify the dev server runs with: npm run dev

Add a package.json script "db:types" that generates Supabase types: npx supabase gen types typescript --project-id <PROJECT_ID> > lib/supabase/database.types.ts
```

Claude Code will execute this. Expect 15–20 minutes. When done, `localhost:3000` should show a blank Next.js page in your brand fonts.

### Hour 5–6: Database Schema

This is the most important 2 hours of the entire project. The schema determines everything downstream. Paste this prompt into Claude Code:

```
Create a Supabase migration file at supabase/migrations/20260417000000_initial_schema.sql with the following schema. Use PostGIS for geo columns, pgvector for embeddings, and Row-Level Security on all user-facing tables.

Core tables:

1. profiles (extends auth.users)
   - id uuid PK (references auth.users)
   - role enum: 'admin', 'operator', 'traveler'
   - display_name text
   - avatar_url text
   - created_at timestamptz

2. locations
   - id uuid PK
   - slug text unique
   - name text
   - parent_id uuid references locations
   - type enum: 'island', 'parish', 'town', 'neighborhood', 'bay', 'beach'
   - geo geography(Point, 4326)
   - description text
   - hero_image_url text
   - seo_title text
   - seo_description text
   - created_at, updated_at

3. categories
   - id uuid PK
   - slug text unique
   - name text
   - parent_id uuid references categories
   - icon_name text (Lucide icon reference)
   - description text
   - created_at

4. operators
   - id uuid PK
   - user_id uuid references profiles (nullable until claimed)
   - business_name text
   - slug text unique
   - verified boolean default false
   - claimed boolean default false (is the operator an active user?)
   - stripe_connect_id text nullable
   - subscription_tier enum: 'basic', 'featured', 'premium', 'platinum'
   - subscription_status enum: 'active', 'trialing', 'canceled', 'none'
   - contact_email text
   - contact_phone text
   - whatsapp_number text
   - created_at, updated_at

5. listings
   - id uuid PK
   - slug text unique
   - operator_id uuid references operators
   - title text
   - summary text (max 200 chars, for cards)
   - description_md text (markdown, for detail page)
   - status enum: 'draft', 'pending_review', 'published', 'archived'
   - price_from_cents integer nullable
   - price_currency enum: 'XCD', 'USD'
   - booking_mode enum: 'direct', 'viator', 'getyourguide', 'lead', 'external'
   - viator_product_code text nullable
   - external_booking_url text nullable
   - lead_form_id uuid nullable (for lead-gen mode)
   - geo geography(Point, 4326)
   - address text
   - opening_hours jsonb (structured by day)
   - amenities text[] (array of amenity slugs)
   - tags text[]
   - search_vector tsvector
   - embedding vector(1536) (for pgvector semantic search)
   - sort_score float default 0 (computed ranking)
   - featured boolean default false
   - featured_until timestamptz nullable
   - created_at, updated_at

6. listing_categories (M:N join)
   - listing_id uuid references listings
   - category_id uuid references categories
   - primary boolean default false (only one primary per listing)
   - PK (listing_id, category_id)

7. listing_locations (M:N join)
   - listing_id uuid references listings
   - location_id uuid references locations
   - primary boolean default false
   - PK (listing_id, location_id)

8. media
   - id uuid PK
   - listing_id uuid references listings nullable
   - location_id uuid references locations nullable
   - provider enum: 'r2', 'cloudflare_images', 'unsplash', 'external'
   - url text
   - blurhash text (for skeleton loading)
   - alt_text text
   - width integer
   - height integer
   - display_order integer default 0
   - created_at

9. reviews
   - id uuid PK
   - listing_id uuid references listings
   - reviewer_id uuid references profiles
   - rating smallint (1-5 check constraint)
   - title text
   - body text
   - visit_month date
   - reviewer_type enum: 'local', 'diaspora', 'repeat_visitor', 'first_time'
   - verified_booking boolean default false
   - status enum: 'pending', 'published', 'hidden'
   - created_at, updated_at

10. bookings
    - id uuid PK
    - listing_id uuid references listings
    - traveler_id uuid references profiles nullable (nullable for guest)
    - operator_id uuid references operators
    - status enum: 'pending', 'confirmed', 'cancelled', 'refunded'
    - stripe_payment_intent_id text
    - amount_cents integer
    - commission_cents integer
    - currency text
    - booking_date date
    - guest_count smallint
    - guest_email text
    - guest_name text
    - guest_phone text
    - notes text
    - created_at, updated_at

11. leads
    - id uuid PK
    - listing_id uuid references listings nullable
    - operator_id uuid references operators
    - source enum: 'listing_form', 'concierge', 'whatsapp', 'external'
    - contact_info jsonb
    - message text
    - status enum: 'new', 'contacted', 'converted', 'lost'
    - created_at, updated_at

12. events
    - id uuid PK
    - slug text unique
    - title text
    - description_md text
    - starts_at timestamptz
    - ends_at timestamptz
    - recurring_rule text nullable (RRULE string)
    - location_id uuid references locations
    - hero_image_url text
    - created_at, updated_at

13. content_pages (for guides, stories, pillars)
    - id uuid PK
    - slug text unique
    - type enum: 'pillar', 'guide', 'story', 'faq', 'month_guide', 'itinerary'
    - title text
    - subtitle text
    - body_md text
    - hero_image_url text
    - author_id uuid references profiles
    - related_location_ids uuid[]
    - related_listing_ids uuid[]
    - embedding vector(1536)
    - status enum: 'draft', 'published', 'archived'
    - published_at timestamptz
    - updated_at timestamptz
    - seo_title text
    - seo_description text

14. newsletter_subscribers
    - id uuid PK
    - email text unique
    - source text (where they signed up)
    - confirmed boolean default false
    - created_at

Add indexes on all slug columns (unique), all foreign keys, search_vector (GIN), geo columns (GIST), embedding columns (HNSW via pgvector).

Add RLS policies:
- public read on locations, categories, published listings, published reviews, published events, published content_pages
- operators can CRUD their own operators/listings
- travelers can CRUD their own reviews, bookings, leads (their own)
- admins can do anything

Add Postgres functions:
- update_search_vector() trigger on listings/content_pages INSERT/UPDATE
- auto-generate slug from title if null

Seed data: insert initial locations (Antigua, Barbuda, St John's, English Harbour, Jolly Harbour, Falmouth, Dickenson Bay, Codrington, Five Islands, Willikies, Freetown, Liberta, Parham, Seatons), initial categories (Tours & Activities, Stay, Eat & Drink, Beaches, Events, Transport, Culture & History, Shopping, Services, Nightlife), and ~20 major beaches.

After writing the migration, apply it with: npx supabase db push (or via the Supabase dashboard SQL editor if CLI not set up).
```

When this finishes, verify in the Supabase dashboard → Table Editor that all tables exist.

### Hour 7–8: Design System & Typography

Paste this prompt into Claude Code:

```
Read /mnt/skills/public/frontend-design/SKILL.md first.

Then create a comprehensive design system for "Antigua Atlas" — a premium editorial travel directory. Positioning: Condé Nast Traveler meets boutique Caribbean guide.

Color system (Palette A — "Frigate Bay at Dusk"):
- Ink #0E1B2C (primary text, dark backgrounds)
- Bone #F4EEDE (primary canvas)
- Coral #D94F2E (accents, CTAs — muted from the flag's red)
- Salt #9CA9A4 (secondary, borders)
- Gilt #C9A24B (hover, premium accents)
- Deep Sea #1A3A4D (secondary dark)
- Sand #E8DBC4 (warm neutral)

Semantic tokens:
- --background, --foreground, --card, --primary, --secondary, --accent, --muted, --border, --destructive
- Dark mode variants of all above (invert Ink/Bone, adjust Coral/Gilt for AA contrast)

Typography:
- Display: Fraunces (optical size 144, soft italic for pull-quotes)
- Body: Inter Tight (with -0.01em tracking on headlines)
- Monospace: JetBrains Mono (for metadata, addresses, coordinates)
- Type scale: 72/56/42/32/24/20/18/16/14/12

Spacing system: 4px base — 4/8/12/16/24/32/48/64/96/128
Border radius: sm=6, md=10, lg=14, xl=20, full=9999
Shadows: subtle (premium feel) — sm, md, lg using ink-tinted RGBA

Update tailwind.config.ts with the full token system.
Update app/globals.css with all CSS variables (light + dark mode).
Add font loading in app/layout.tsx via next/font/google.

Create a components/ui/ folder with shadcn/ui components installed: button, card, badge, input, textarea, select, dialog, sheet, dropdown-menu, toast, avatar, skeleton, tabs, accordion, carousel (embla).

Create a design tokens doc at docs/design-system.md showing:
- Color palette with hex + semantic use
- Type scale with examples
- Spacing scale
- Component examples

Also create:
- components/shared/Logo.tsx — wordmark "Antigua Atlas" in Fraunces display, weight 450, with a subtle "·" separator between words
- components/shared/Header.tsx — translucent on hero, solid on scroll, with nav: Things to Do | Stay | Eat & Drink | Beaches | Events | Barbuda
- components/shared/Footer.tsx — multi-column, newsletter signup, social, disclaimers
- components/shared/Container.tsx — max-w-7xl centered with consistent padding
```

By end of Hour 8, you should have:
- A working header/footer in brand fonts
- Design tokens defined in Tailwind
- shadcn components ready to use

### Hour 9–10: Homepage v0.1 (just shell)

```
Build app/page.tsx — the Antigua Atlas homepage v0.1. Use App Router Server Components except where interactivity requires client.

Sections (in order):
1. Hero — full viewport height, large Fraunces headline "Antigua & Barbuda, curated", subline "The insider's guide to 365 beaches, UNESCO heritage, and the islands' best-kept secrets.", Primary CTA "Explore the Atlas", Secondary CTA "Plan Your Trip". Background: dark gradient placeholder (will become video on Day 12). Small scroll indicator.
2. "Featured in Atlas" — horizontal scroll of 6 featured listing cards (use placeholder data from Supabase seed). Title: "Places to start".
3. "The Islands" — two large cards, Antigua and Barbuda, each clicking through to the island page. Use Framer Motion for subtle reveal.
4. "This Month in Antigua" — 3 upcoming events from Supabase `events` table.
5. "Stories from the Atlas" — 3 content_pages of type 'story'.
6. Newsletter CTA — inline, Fraunces headline "Receive our monthly dispatch", single-field email form posting to /api/newsletter.
7. Footer.

Server-fetch data from Supabase. Add proper metadata: title "Antigua Atlas — The Insider's Guide to Antigua & Barbuda", description, og:image placeholder.

Framer Motion: fade-up on scroll reveal for each section, 400ms ease-out, stagger 80ms for card grids.

Use Lenis smooth scroll (lerp 0.09, duration 1.2), gated behind prefers-reduced-motion.
```

### Hour 10+: Verify, Commit, Deploy

```bash
cd antigua-atlas
npm run build   # catch any type errors
git add .
git commit -m "day 1: foundation, schema, design system, homepage v0.1"
vercel --prod
```

Point `antiguaatlas.com` DNS → Vercel via Cloudflare. Verify live site shows homepage v0.1.

**Day 1 Success Criteria:**
- [ ] All accounts opened and keys saved
- [ ] Next.js 15 project on GitHub
- [ ] Supabase schema migrated with seed data
- [ ] Design system tokens live
- [ ] Homepage v0.1 deployed to `antiguaatlas.com`
- [ ] Mobile responsive check passes
- [ ] Lighthouse mobile score ≥ 85

---

## Day 2 — Location Hubs, Categories, Navigation

**Goal:** Every core location and category page live as a real URL. This is where SEO indexing begins.

### Hour 1–2: Location Landing Template

Build `/locations/[slug]/page.tsx` as a generic template that renders any location from Supabase:

- Hero with location name in Fraunces 72pt
- One-paragraph editorial intro
- Embedded map showing location center
- Three tabbed rails: Things to Do, Stay, Eat & Drink — each pulling listings filtered by this location
- "Nearby Locations" — pull siblings via parent_id
- Related guides from content_pages
- Schema.org markup: Place + TouristDestination

`generateStaticParams` from Supabase locations table. `generateMetadata` per location.

### Hour 3–4: Category Landing Template

Build `/category/[slug]/page.tsx`:

- Hero with category name, icon, intro paragraph
- Filter sidebar: location, price range, amenities
- Grid of listings (12 per page, "Load More" button — not infinite scroll, hurts SEO)
- "Popular Locations for [Category]" — pull top locations by listing count

### Hour 5–6: Core Content Pages (First 10 of 60)

Hand-author these 10 pillar pages in Claude Code, each 1200–1800 words:

1. `/things-to-do/` (pillar for activities)
2. `/stay/` (pillar for accommodations)
3. `/eat-drink/` (pillar for dining)
4. `/beaches/` (pillar for beaches)
5. `/barbuda/` (full Barbuda pillar — this is your SEO goldmine)
6. `/events/` (events pillar)
7. `/english-harbour/` (UNESCO hook, location pillar)
8. `/st-johns/` (capital pillar)
9. `/guides/antigua-7-day-itinerary/`
10. `/guides/best-time-to-visit-antigua/`

Each page uses:
- `content_pages` row in Supabase
- Renders markdown via `react-markdown` with Tailwind Typography
- Schema.org `Article` with author, datePublished
- Inline CTA blocks to relevant listings

Prompt for Claude Code on each page:

```
Write an 1500-word article for /guides/antigua-7-day-itinerary. Tone: first-person editorial, Condé Nast Traveler voice, local knowledge. No generic phrases like "hidden gem" or "nestled in". Include specific restaurants, beaches, tour operators by name (real ones I'll verify). Structure: intro → day-by-day → practical tips → costs → "Book via Antigua Atlas" CTAs to internal category pages. Use markdown. Include frontmatter with SEO title, description, and related_location_slugs.
```

### Hour 7–8: Navigation & Search Shell

- Sticky header with mega-menu on hover (desktop) / slide-in (mobile)
- `/search` page with URL param-driven filters (`?q=snorkel&category=tours&location=english-harbour`)
- Global command palette `⌘K` — searches listings + locations + content pages using Supabase FTS

### Hour 9–10: Viator Integration Layer

Build a Viator API wrapper at `lib/viator/client.ts`:
- `searchProducts({ destinationId: 'antigua', limit: 50 })`
- `getProduct({ productCode })`
- `trackingLink(productCode)` — generates your affiliate URL with campaign tag

Create a sync script at `scripts/sync-viator.ts`:
- Fetches all Antigua products from Viator API
- Upserts into `listings` table with `booking_mode: 'viator'`
- Sets `operator_id = null` (Viator placeholder operator)
- Saves product code, price from, hero image

Run it: `npx tsx scripts/sync-viator.ts`. This seeds 50–100 listings overnight with Viator affiliate links built in. Every click earns you 8% commission on a 30-day cookie.

**Day 2 Success Criteria:**
- [ ] 10 pillar content pages live and indexed
- [ ] Location and category templates generate pages dynamically
- [ ] Viator sync runs and seeds ~50 listings
- [ ] Search and filter functional
- [ ] Submit sitemap.xml to Google Search Console

---

## Day 3 — Listing Detail, Reviews, Maps

**Goal:** The listing detail page — your most important SEO unit. Plus the 2D Mapbox implementation.

### Hour 1–3: Listing Detail Template

`/listing/[slug]/page.tsx`:

- Breadcrumb: Home › Category › Location › Listing
- Hero gallery (Embla carousel, 3:2 ratio, keyboard arrows)
- Name, category badges, from-price, review summary
- Tab: Overview (description), Details (amenities, hours), Reviews, Location (map)
- Sticky booking sidebar (desktop) / bottom sheet (mobile):
  - If `booking_mode: 'direct'` → Stripe checkout CTA
  - If `booking_mode: 'viator'` → "Book on Viator" affiliate button
  - If `booking_mode: 'lead'` → inline lead form
- "You might also like" — 4 similar listings (pgvector similarity on embedding column)
- Schema.org `LocalBusiness` / `TouristAttraction` with `geo`, `openingHoursSpecification`, `aggregateRating`

### Hour 4–5: Mapbox Integration (2D primary map)

Install `mapbox-gl` and `react-map-gl`. Build `components/map/ListingMap.tsx`:

- Custom dark map style (create in Mapbox Studio, brand it ink/bone/coral)
- Clustered markers for listings
- Category-colored pins
- Hover popup with mini listing card
- Click → fly to listing detail
- Filter bar above map (category, location, price)
- Mobile: bottom sheet with results list + map toggle

Build `/map/page.tsx` as a full-page map view. Indexable, SEO-titled "Interactive Map of Antigua & Barbuda".

### Hour 6–7: Review System

- Review submission form on listing detail (requires auth)
- Reviewer type auto-detection: `local` if IP geolocation = AG, `diaspora` if user profile flagged, else `first_time`
- Photo upload (max 5, resized client-side, uploaded to R2 via Cloudflare Workers)
- Moderation queue in admin
- Display: grid of review cards, filter by reviewer type, sort by recency/rating
- AI summary: when listing has 20+ reviews, daily cron calls Claude Haiku to generate 2-sentence summary

### Hour 8–9: Lead Capture & WhatsApp

- Build `/api/leads` endpoint — accepts form submission, writes to `leads` table, emails operator via Resend, optionally opens WhatsApp chat
- Every listing detail has WhatsApp click-to-chat: `wa.me/1268XXXXXXX?text=Hi%20I'm%20interested%20in%20[LISTING]`
- Concierge WhatsApp number (a fresh WhatsApp Business number, manual for now) — CTA at footer and in AI concierge modal

### Hour 10: Deploy, Submit Sitemap

```bash
npm run build && git push && vercel --prod
```

Submit `sitemap.xml` to:
- Google Search Console (https://search.google.com/search-console)
- Bing Webmaster Tools
- IndexNow (`curl POST` with every new URL — automate this)

**Day 3 Success Criteria:**
- [ ] Listing detail page live for all seeded listings
- [ ] Map with clustered markers
- [ ] Review submission works end-to-end
- [ ] Lead form + WhatsApp click-to-chat
- [ ] Sitemap submitted to GSC
- [ ] ~80 indexable URLs live

---

# PHASE 2: CONTENT & LISTINGS (Days 4–7)

## Day 4 — Mass Content Generation (Programmatic SEO)

**Goal:** Go from 80 pages to 200+ pages. This is where we run the pSEO templates.

### Template 1: Month Guides (12 pages)

`/guides/antigua-in-[month]/` for all 12 months. Each page:
- Weather norms
- Hurricane risk (Jun–Nov)
- Events that month (dynamic from events table)
- What to pack
- Pros/cons of visiting
- Price trends
- 1,200–1,500 words

Prompt Claude Code:
```
Generate 12 "Antigua in [Month]" content pages. Each in first-person editorial voice, 1200-1500 words, with specific details (not generic). Use real historical weather data (look up averages). For Jun-Nov, acknowledge hurricane risk with specifics. Include events happening that month from my events table. End each with a CTA to the homepage or category pages. Write to /content/month-guides/[month].md then ingest into content_pages table.
```

### Template 2: "Best X in [Location]" (40 pages)

Generate 40 listicle pages:
- Best Beaches in Antigua (10)
- Best Restaurants in St John's
- Best Snorkeling Spots
- Best Hotels in English Harbour
- Best Things to Do with Kids
- Best Honeymoon Resorts in Antigua
- etc.

Each page pulls actual listings from Supabase filtered by the criteria, PLUS 800 words of editorial intro from Claude. Schema.org `ItemList`.

### Template 3: Beach Pages (20-30 pages)

Every named beach on Antigua gets a dedicated page at `/beaches/[slug]/`:
- GPS coords
- Access (parking, walk-in, boat-only)
- Amenities (shade, bathrooms, restaurant, chairs rental)
- Best for (families / snorkel / kite / sunset)
- Sargassum risk (for Atlantic-facing beaches)
- 300–500 words of editorial description
- 3–5 photos
- Schema.org `Beach` or `TouristAttraction`

This is your unique asset — no competitor has this structured. Commit to 20 at launch, 80 by month 2.

### Template 4: Comparison Pages (8 pages)

- Antigua vs Barbados
- Antigua vs St Lucia
- Antigua vs Jamaica
- Dickenson Bay vs Jolly Beach
- Sandals vs Curtain Bluff
- etc.

These rank for high-intent "compare" queries. 1500 words each, data-driven.

**End of Day 4: ~200 indexable pages.**

---

## Day 5 — AI Concierge & Trip Planner

### Hour 1–4: RAG Setup

- Embed all content_pages and listings into pgvector via OpenAI `text-embedding-3-small`
- Build `/api/concierge/chat` endpoint:
  - Accepts user message + conversation_id
  - Retrieves top 10 relevant docs via vector similarity
  - Calls Claude Sonnet 4.5 with system prompt + retrieved context
  - Streams response via Vercel AI SDK
- Build `components/concierge/Concierge.tsx`:
  - Floating chat bubble bottom-right
  - Expands to full modal on click
  - Streams responses with typewriter effect
  - Cites sources (links to pages)

### Hour 5–8: Trip Planner

- `/plan/` page with multi-step form:
  - When are you coming? (month)
  - How many days?
  - Who's coming? (couple / family / solo / friends)
  - What do you love? (multi-select: beach, food, history, adventure, nightlife)
  - Budget? (slider)
- Submit → Claude generates day-by-day itinerary with specific listing references
- Output page is shareable via short URL, saveable to user account

### Hour 9–10: WhatsApp Concierge

- Register WhatsApp Business number via 360dialog (€49/mo)
- Build `/api/whatsapp/webhook` — receives messages, passes to same RAG pipeline
- Conversational flow identical to web concierge
- Single canonical brain across channels

**Day 5 Success Criteria:**
- [ ] AI concierge live on web
- [ ] Trip planner generates shareable itineraries
- [ ] WhatsApp number responding (optional, nice-to-have)

---

## Day 6 — Events, Culture, Barbuda Depth

### Hour 1–3: Events Hub

- `/events/` page with calendar view + list view
- Individual event pages with Schema.org `Event`
- Major events seeded: Carnival 2026, Sailing Week 2026, Classic Yacht Regatta, Mango Festival, Independence Nov 1, Wadadli Day, Moods of Pan
- Auto-generated from `events` table with recurring rules

### Hour 4–6: Cultural Pillar

Build `/culture/` with sub-pages:
- Food (pepperpot, fungi, ducana, black pineapple, goat water, Wadadli beer)
- Music (soca, benna, steel pan panyards)
- History (Nelson's Dockyard, Betty's Hope, Codrington)
- Cricket (Viv Richards, Curtly Ambrose heritage)
- Carnival deep-dive (8 sub-pages: j'ouvert, soca monarch, panorama, bands)

### Hour 7–10: Barbuda Depth (20+ pages)

This is the SEO goldmine. Ship:
- `/barbuda/` pillar
- `/barbuda/pink-sand-beach/`
- `/barbuda/frigate-bird-sanctuary/`
- `/barbuda/princess-diana-beach/`
- `/barbuda/ferry-from-antigua/`
- `/barbuda/day-trip-guide/`
- `/barbuda/two-foot-bay/`
- `/barbuda/martello-tower/`
- `/barbuda/codrington/`
- `/barbuda/where-to-stay/`
- `/barbuda/hurricane-irma-recovery/`
- `/barbuda/plh-controversy/`
- ...plus 10+ more

Each page 800–1500 words, uses stock Barbuda photos until your own shoot. Schema.org markup. Internal link network tightly cross-referencing.

**Day 6 Success Criteria:**
- [ ] Events hub live
- [ ] Culture pillar with 12+ sub-pages
- [ ] Barbuda section has 20+ pages — **you now own Barbuda in Google's index**

---

## Day 7 — Search, Filters, Itinerary Builder

### Hour 1–4: Advanced Search

Upgrade `/search` to:
- Faceted filters (multi-select categories, price range, amenities, reviewer type)
- Map + list split view
- "Save this search" (for logged-in users)
- URL persistence for shareable search states
- Natural language search via GPT-4o-mini function calling

### Hour 5–8: Itinerary Builder (Airbnb Wishlists style)

- User can heart any listing → adds to "My Itinerary"
- `/my-itinerary/` shows drag-to-reorder day structure
- Auto-calculated drive times between stops (OSRM free API or Mapbox Directions)
- Export to PDF, share via public URL, send to WhatsApp

### Hour 9–10: Performance Pass

Lighthouse audit on 5 page types:
- Homepage
- Category landing
- Listing detail
- Map page
- Content article

Fix anything scoring < 90 on mobile. Common fixes:
- Defer Mapbox JS until interaction
- Lazy-load below-fold images
- Preload LCP image with `fetchpriority="high"`
- Trim third-party scripts

Target: LCP < 2.0s, INP < 150ms, CLS < 0.05.

**Day 7 Midpoint Review:**
- [ ] 250+ indexable pages
- [ ] All core functionality works
- [ ] CWV passes on mobile
- [ ] Concierge working
- [ ] 50+ listings seeded (Viator + manual + unclaimed)

---

# PHASE 3: MONETIZATION (Days 8–11)

## Day 8 — Stripe Connect & Booking

### Hour 1–4: Stripe Connect Express Setup

- Enable Stripe Connect in Stripe dashboard
- Build operator onboarding flow at `/operator/onboard`:
  - Email verification
  - Stripe Connect Express account creation
  - KYC via Stripe hosted form
  - Webhook handler at `/api/stripe/webhook` for account updates
- Save `stripe_connect_id` to operators table

### Hour 5–8: Booking Flow

- On listing detail, "Book Now" for `booking_mode: 'direct'`:
  - Date picker, guest count, contact info
  - Stripe Checkout Session created server-side with:
    - `application_fee_amount`: 10-12% commission
    - `transfer_data.destination`: operator's Connect account
  - Redirect to Stripe Checkout
  - On success, webhook updates `bookings` table, sends confirmation email via Resend

### Hour 9–10: Confirmation & Receipts

- Build `/booking/confirmed/[id]` page
- Email templates via React Email: booking confirmation to traveler, booking notification to operator, commission receipt to you
- Calendar .ics generation for traveler

**Day 8 Success Criteria:**
- [ ] Stripe Connect working end-to-end with test operator + test payment
- [ ] Commission split visible in Stripe dashboard
- [ ] Email confirmations firing

---

## Day 9 — Operator Admin Panel (Lovable)

**Switch IDEs for today: build this in Lovable** (you already have Pro). Admin doesn't need SEO, Lovable ships it 5x faster.

Prompt in Lovable:
```
Build an operator admin dashboard for "Antigua Atlas". Connect to my existing Supabase project (URL and key: [paste]).

Pages:
1. /admin/login — Supabase Auth email+password, redirects to dashboard
2. /admin/dashboard — overview cards: bookings this month, revenue, listing views, pending reviews
3. /admin/listings — table of operator's listings, edit inline, upload photos
4. /admin/listings/[id]/edit — full edit form with all listing fields
5. /admin/bookings — list with status filter, mark as confirmed/cancelled
6. /admin/leads — inbox of leads, mark as contacted/converted
7. /admin/reviews — moderation queue, approve/reject
8. /admin/subscription — view current tier, upgrade/downgrade via Stripe Customer Portal

Only show rows belonging to the logged-in operator (user_id = auth.uid(), via RLS).

Design: clean, minimal, function-first. Reference Linear's dashboard aesthetic. Dark sidebar, light content area.

Deploy to admin.antiguaatlas.com via Lovable, set up subdomain in Cloudflare.
```

Expect 4-6 hours to ship a working admin. Test with a seed operator account.

**Day 9 Success Criteria:**
- [ ] Admin panel live at admin.antiguaatlas.com
- [ ] Operator can log in, view/edit their listing, see bookings

---

## Day 10 — Subscription Billing, Pricing Page

### Hour 1–4: Stripe Billing for Featured Tiers

- Create products/prices in Stripe:
  - Basic: $0 (free)
  - Featured: $49/mo (or $470/yr with 20% off)
  - Premium: $149/mo
  - Platinum: $399/mo
- Build `/operator/upgrade` page with plan cards
- Stripe Checkout Session for subscription
- Webhook on `customer.subscription.updated` → updates `subscription_tier` on operator
- Customer Portal link for operator to manage billing

### Hour 5–7: Pricing Page

`/pricing/` public page explaining tiers to potential operators. Hero: "Reach travelers who actually book". Comparison table. Social proof placeholder (will fill with first operators). FAQ.

### Hour 8–10: Operator Acquisition Materials

Prepare cold outreach assets (you'll use these Days 12–13):
- Email template (3 versions: restaurants, tours, stays)
- WhatsApp message template (shorter, punchier)
- 2-page PDF pitch deck (via Canva) showing:
  - What Antigua Atlas is
  - Traffic projections
  - Tier comparison
  - 30-day free Featured trial
- One-pager for in-person visits (printed)
- Tracking spreadsheet for outreach (Airtable or Google Sheets)

**Day 10 Success Criteria:**
- [ ] Subscription billing live and tested
- [ ] Pricing page published
- [ ] Cold outreach assets ready

---

## Day 11 — 3D Map Hero, Polish

### Hour 1–6: Cesium 3D Hero

Install Cesium. Build `components/map/CesiumHero.tsx` (client component, lazy-loaded):
- Google Photorealistic 3D Tiles
- Cinematic 6-second intro flyover: Caribbean wide-shot → zoom to Antigua → tilt into English Harbour with Shirley Heights visible → settle at static view
- On-screen label: "Antigua & Barbuda"
- Overlay CTAs: "Explore the Atlas" + "Plan Your Trip"
- Falls back to video loop if WebGL unsupported
- Mobile: skip 3D, show static hero photo

Place on homepage as hero section, above the fold. This is your one wow-moment on entry.

### Hour 7–10: Polish Pass

- Page transitions via View Transitions API (shared element: listing cards → detail hero)
- Micro-interactions: save-heart spring, button hover states, loading skeletons
- 404 and 500 pages (editorial, on-brand)
- Empty states (no reviews yet, no listings match filter, etc.)
- Newsletter welcome email template
- Favicon, apple-touch-icon, OG images (generate per-page with `@vercel/og`)
- Meta tags audit: every page has unique title, description, og:image
- Schema.org audit: every listing/location/event/article has structured data, validated via Google Rich Results Test

**Day 11 Success Criteria:**
- [ ] 3D Cesium hero live on homepage
- [ ] View transitions working
- [ ] All meta tags and schema validated
- [ ] No Lighthouse SEO score below 95

---

# PHASE 4: LAUNCH (Days 12–14)

## Day 12 — Cold Pitch Blitz, Part 1

**Today the build slows and the sales starts.** Site is feature-complete enough to pitch operators.

### Hour 1–2: Seed 15 Unclaimed Flagship Listings

Manually create listings for 15 Antigua landmark businesses (all public info from their websites):
- Tours: Adventure Antigua, Wadadli Cats, Stingray City, Tropical Adventures, Barbuda Express (5)
- Restaurants: Sheer Rocks, Papa Zouk, Hemingway's, Catherine's Café, Boom Barbados (5)
- Stays: Curtain Bluff, Jumby Bay, Hermitage Bay, Carlisle Bay, Admiral's Inn (5)

Each gets a full listing with: real info, 3-5 stock photos (Unsplash/Pexels with filters), GPS pin, summary, description pulling from their public website. Set `booking_mode: 'lead'` with a lead form that emails them.

Label these clearly "Unclaimed — Claim This Listing" with a banner. This is the Yelp model. Fully ethical, public info, they can claim or request removal anytime.

### Hour 3–6: Pitch Blitz Round 1 (60 Operators)

**Target list:** 20 tours, 20 restaurants, 20 stays. Get contact info from their websites, Instagram DMs, or in-person if in St John's.

Pitch template (WhatsApp, shorter):
> Hey [Name], Yannick here — I'm the founder of Antigua Atlas (antiguaatlas.com), a new curated travel guide for Antigua & Barbuda. I've featured [Business] on the site already — you can see your listing here: [URL].
>
> We're offering the first 20 businesses a **free 3-month Featured listing** (normally $49/mo). You get your booking widget, WhatsApp click-to-chat, photo gallery, and priority placement.
>
> Interested? I can have you fully set up in 10 minutes. — Y

Send 60 messages today. Track in spreadsheet: Sent | Replied | Interested | Signed | Revenue.

### Hour 7–10: Shoot Antigua Footage (Sunday planned)

Per your note: this is Sunday. Shoot:
- Shirley Heights at sunset (iconic, every visitor's bucket-list)
- Nelson's Dockyard (UNESCO, for culture pages)
- Dickenson Bay or Jolly Beach (beach b-roll)
- St John's waterfront
- Any cruise ships in port
- Aerial drone shots if you have access

4K footage, 6–12 second clips, silent. Drop into `/public/videos/` after compression (AV1 + H.264 fallback, 1.5 Mbps).

**Day 12 Success Criteria:**
- [ ] 15 flagship listings seeded
- [ ] 60 cold pitches sent
- [ ] Antigua video b-roll captured

---

## Day 13 — Pitch Blitz Part 2, Content Final Push

### Hour 1–4: Follow-up Pitches + Close First 5 Operators

- Reply to every interested response within 15 min
- Offer free 30-min Zoom call for anyone on the fence
- Get 5 operators signed into paid Featured tier (or free 3-month trial that auto-converts)
- Onboard them end-to-end: create their account, they set password, they upload their real photos, verify Stripe Connect

### Hour 5–7: Seed Authentic Reviews

- Post in local Facebook groups: "Antigua Atlas is live! Tell us your favorite spot (review goes up with your name + month visited)"
- DM 20 diaspora contacts on IG, ask for reviews of places they love
- Aim for 30-40 real reviews across listings by end of day

### Hour 8–10: SEO Final Audit

- Screaming Frog crawl: fix any broken links, missing alt text, duplicate meta
- Submit updated sitemap to GSC
- Ping Google Indexing API for top 30 pages
- Verify all schema via Rich Results Test
- Double-check every page has:
  - Unique H1
  - Meta title < 60 chars
  - Meta description 140–160 chars
  - OG image
  - Canonical URL
  - Schema markup

### Hour 10: PR Release Drafts

Prepare launch announcements to send Day 14:
- Antigua Observer / Daily Observer
- Loop Caribbean
- Caribbean Journal
- Antigua Breaking News
- Tourism Ministry press office

Angle: "Antigua's first AI-powered travel directory launches; keeps booking commissions in the local economy"

---

## Day 14 — LAUNCH DAY

### Hour 1–3: Final QA Pass

- Test every critical flow on mobile + desktop:
  - Homepage → category → listing → book
  - Search → filter → listing
  - Map → marker → listing
  - Concierge chat end-to-end
  - Review submission
  - Newsletter signup
  - Operator admin login + edit
- Fix any bugs
- Final Lighthouse audit — all green

### Hour 4–6: Launch Announcements

**Simultaneously publish:**
- Product Hunt (schedule for Tuesday if Day 14 isn't Tuesday)
- Indie Hackers: "I built Antigua's travel guide in 14 days"
- Hacker News: "Show HN: Antigua Atlas — travel directory with 3D map and AI concierge"
- Reddit r/Caribbean (value-first post, NOT link dump): "Made a curated guide to Antigua & Barbuda — AMA"
- LinkedIn post on your profile
- Instagram launch reel (use b-roll from Sunday)
- TikTok launch video (hook: "I spent 2 weeks building what TripAdvisor should've built for my country")
- Email 200+ local/regional contacts

### Hour 7–9: Community Moment

- Shirley Heights Sunday or similar high-foot-traffic moment
- Hand out 100 QR-code postcards linking to antiguaatlas.com
- Take photos/video of people scanning
- Post in real-time to social

### Hour 10: Celebrate, Monitor, Plan Week 3

- Open a bottle of something Caribbean
- Set up alerts: PostHog for traffic spikes, Resend for email bounces, Supabase for errors
- Write Day 15–30 plan (post-launch):
  - Daily: 2 new content pages, 5 cold pitches, 1 review request
  - Weekly: SEO performance review, GSC check, operator check-ins
  - Month 1 target: 500 monthly visitors, 10 paying operators, $500 MRR

---

## Success Metrics at Day 14

- [ ] 250+ indexable pages
- [ ] 80+ listings (50 Viator + 15 flagship + 15 real operators)
- [ ] 5+ paying operators on Featured tier
- [ ] 30+ authentic reviews
- [ ] Stripe Connect live with real revenue flowing
- [ ] AI concierge responding
- [ ] 3D Cesium hero on homepage
- [ ] Lighthouse scores: Performance 90+, SEO 100, Accessibility 95+
- [ ] Sitemap submitted to Google
- [ ] Launch day traffic: 500-2000 visitors via social push
- [ ] Press pickup from at least 1 outlet

---

## What Gets Deferred to Week 3-4

Realistic cuts from the original "full MVP" list:
- Custom illustrated icon set (launch with Lucide, commission week 3)
- Barbuda original photography (launch with stock, shoot week 3-4)
- Multi-language (FR/ES/DE/IT) — enable language scaffolding, translate week 4
- Image-based CLIP search
- Voice search via Whisper
- PWA offline mode
- Native mobile apps
- Operator self-service signup wizard (you manually onboard first 10-20)

---

## Daily Rhythm

**Every day:**
- 07:00 — coffee, review yesterday, check PostHog traffic
- 07:30-12:00 — deep build work (no meetings, no socials)
- 12:00-13:00 — lunch, walk, no screens
- 13:00-17:00 — deep build work
- 17:00-18:00 — sales/outreach/content/social
- 18:00-19:00 — dinner, family, reset
- 19:00-22:00 — polish, QA, plan tomorrow

**Non-negotiables:**
- Ship to prod every day (even 1 commit to `main`)
- 1 social post per day (Instagram story minimum)
- 5 cold pitches per day from Day 8 onward
- Write 1 content page minimum per day from Day 4

---

## Risk Mitigation

**Top 5 things that can derail this plan:**

1. **Next.js learning curve** — buffer is Claude Code. If stuck >30 min on a single bug, paste full error into Claude Code with context, ask for diagnosis. Don't Stack Overflow for hours.

2. **Supabase RLS policies broken** — everything public-read must have policies explicit. Test with anon key in a separate browser tab.

3. **Stripe Connect KYC delays** — US businesses approve instantly, Caribbean businesses may take 1-3 days. Start the test account Day 1, not Day 8.

4. **3D Cesium complexity** — if Day 11 Hour 3 and Cesium still broken, ship with 2D Mapbox hero + video loop instead. Don't sacrifice launch day.

5. **Operator cold pitches landing flat** — if Day 13 closes zero operators, pivot to "free 6-month trial with testimonial" and keep building in public. First paying operator matters less than first 100 listings.

---

## Support Arsenal

**When stuck, use these in this order:**
1. Claude Code with full error context
2. Supabase Discord (fast answers on DB issues)
3. Vercel support (fast on deploy issues)
4. Next.js docs (not blog posts — official docs only)
5. Me (this Claude) for strategy/decisions

---

**This plan is aggressive but executable. Day 14 = live, indexable, revenue-generating MVP. Everything else is iteration.**

Ship.
