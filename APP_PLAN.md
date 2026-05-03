# AdPulse: Competitive Marketing Intelligence App Plan

## 1) Product goal
Build a single app that tracks:
- **Ads** (Meta, Google, TikTok, YouTube, display, search, email creative snapshots)
- **New product launches** (new SKUs, pricing changes, landing pages, changelogs, app-store updates)
- **Marketing campaigns** (seasonal pushes, influencer drops, PR moments, promotion cycles)

for any business and turns those events into searchable timelines, alerts, and strategic insights.

## 2) Initial vertical: credit card companies
Start with US credit card issuers so the first release solves a specific, high-value use case.

### Suggested watchlist examples
- American Express
- Chase
- Capital One
- Citi
- Discover
- Bank of America
- Wells Fargo

### What to track first in this vertical
- New card launches and card lineup changes
- Welcome bonus and sign-up offer changes
- APR/fee copy changes on pricing & terms pages
- Rewards category changes (travel, dining, groceries, gas)
- Co-brand card campaign pushes (airline/hotel/retail partners)

## 3) Core users and jobs-to-be-done
1. **Founders / product marketers**
   - “Show me what competitors launched this week and how they positioned it.”
2. **Growth teams**
   - “Detect creative trends and campaign patterns before they saturate.”
3. **Agencies / consultants**
   - “Create client-ready competitive reports with evidence and timestamps.”
4. **Sales teams**
   - “Know what campaigns prospects are running before outreach.”

## 4) MVP scope (first 8–12 weeks)

### Data ingestion (MVP)
- Website crawler for tracked domains (home, card pages, pricing/terms pages, blog, landing pages)
- Ad library connectors (where publicly available)
- Social profile monitor (post metadata + campaign hashtags)
- Optional manual submission/bookmarklet for “found” campaigns

### Data normalization
- Entity model:
  - `business`
  - `brand`
  - `campaign`
  - `creative`
  - `product_launch`
  - `evidence_source`
  - `offer_snapshot`
- Event model:
  - `event_type`: ad_detected, launch_detected, campaign_started, campaign_updated, campaign_ended, offer_changed
  - `confidence_score`
  - `first_seen_at`, `last_seen_at`

### User-facing features
- Company watchlists
- Unified timeline per business
- “What changed” diff view (copy, bonus amount, annual fee, CTA, visual)
- Saved filters (channel, issuer, card family, ad format, date range)
- Alerts (email/Slack) for high-priority triggers
- Weekly auto-generated insight digest

## 5) Suggested system architecture

### High-level components
1. **Collectors**
   - Scheduled crawlers + API connectors + webhook/manual ingestion
2. **Processing pipeline**
   - Content extraction, deduplication, OCR/transcript, metadata tagging, embedding
3. **Detection engine**
   - Rules + lightweight ML classifiers for launch/campaign detection
4. **Storage layer**
   - Relational DB for entities/events
   - Object store for screenshots/media artifacts
   - Search index for full-text + semantic retrieval
5. **Application API**
   - Auth, watchlists, feed query, alerts, reporting endpoints
6. **Frontend app**
   - Dashboard, timelines, filters, compare view, reports

## 6) Credit-card specific detection logic

### Launch detection signals
- New card page URL pattern appears
- New card name appears in issuer sitemap/navigation
- “New”, “Now available”, “Introducing” phrase bursts on issuer pages
- Terms/PDF disclosures appear for a card that was not previously tracked

### Campaign detection signals
- Spike in creatives with repeated value prop (e.g., travel points, cash back, 0% intro APR)
- Repeated CTA/offer terms over short interval
- Coordinated changes across ad + landing page + social posts
- UTM patterns or hashtag motifs repeated across channels

### Offer-change detection signals
- Bonus points/cash amount changed
- Minimum spend threshold changed
- Intro APR duration changed
- Annual fee wording changed

## 7) Scoring and quality controls
- Confidence score formula combining:
  - source reliability
  - number of corroborating sources
  - change magnitude
  - recency
- Human feedback loop:
  - “confirm / dismiss event” actions
  - model/rule calibration from user feedback

## 8) Compliance, legal, and ethics
- Respect robots.txt and platform terms where applicable
- Store only permitted/publicly accessible metadata for intelligence workflows
- Add data retention policies and deletion workflows
- Maintain an audit trail of source evidence for each insight
- Clearly label that users should verify legal/financial details on official issuer terms pages

## 9) Metrics to track
- Event precision/recall (validated sample)
- Alert usefulness rate (clicked + acted)
- Time-to-detection from public release
- Weekly active analysts
- Retention by watchlist count and digest usage

## 10) 90-day roadmap

### Days 1–30
- Launch with 5–7 issuers in the watchlist
- Define schema and ingestion connectors for issuer sites + ad libraries
- Build initial watchlist and timeline UI
- Implement basic event detection rules

### Days 31–60
- Add diff engine, screenshot evidence viewer, and alerts
- Add issuer/card-family filters and offer-change detection
- Improve entity resolution and deduplication
- Launch internal alpha with 20–30 tracked card products

### Days 61–90
- Add campaign clustering and weekly AI insight summaries
- Ship Slack integration + exportable PDF reports
- Harden monitoring, retry logic, and observability
- Publish benchmark report: “Top issuer campaign moves this quarter”

## 11) Monetization ideas
- Tiered by number of tracked businesses + alert volume
- Add-ons for historical depth and premium channels
- Agency plan with branded reports and multi-client workspaces
- Premium “Financial Services Pack” with issuer templates and specialized alerts

## 12) Next build step (practical)
Start with the **credit card vertical**, prioritize high-signal offer and campaign changes, and expand into adjacent financial products after validating analyst workflows.
