# tightpac.eu — Weekly SEO Audit

**Run date:** 2026-07-21
**Data window:** GSC last 28 days (2026-06-22 → 2026-07-19); Site Audit crawl 2026-07-16
**Source:** Google Search Console (via Ahrefs), Ahrefs Keywords Explorer & SERP overview
**Ahrefs project_id:** 8243004

---

## 1. Executive summary

- Traffic is **stable, not growing** — ~150 clicks/week for two months, no real trend.
- Technical health is good: **97/100**.
- Biggest untapped lever: **non-branded "airtight container" demand**. tightpac ranks page 1
  for generic category terms but earns almost no clicks from them (snippet/relevance gap).
- The market is **low-difficulty (KD 0–7)** and current page-1 competitors include weak
  domains (DR 24–25) — **winnable with on-page work alone, no link-building needed.**

## 2. Performance snapshot (last complete week vs prior)

| Metric | Value | WoW |
|---|---|---|
| Clicks | 158 | +7.5% |
| Impressions | 5,985 | −4.3% |
| Avg. CTR | 2.64% | +12.3% |
| Avg. position | 8.74 | +0.8 (slightly worse) |

> Note: the current in-progress week looks low in GSC due to the standard 2–3 day
> reporting lag — ignore until it finishes reporting.

## 3. The non-branded opportunity

Branded terms (tightvac, coffeevac, minivac, etc.) dominate current traffic. Non-branded
category searches where we already appear but leak clicks:

| Query | Impr. (28d) | Position | CTR |
|---|---|---|---|
| airtight container | 844 | 7.0 | 0.47% |
| air tight container | 164 | 5.4 | 0.61% |
| airtight | 146 | 8.4 | 0% |
| airtight containers | 126 | 9.0 | 0% |
| cereal container | 92 | 11.2 | 0% |
| sealed container | 90 | 8.0 | 0% |
| food storage container | 86 | 13.3 | 0% |
| bulk storage | 84 | 12.4 | 0% |
| airtight storage containers | 77 | 7.0 | 0% |
| flour storage container | 55 | 7.6 | 0% |
| airtight dog food container | 47 | 9.4 | 2.13% |

**Root cause:** the store is built around product names (TightVac, CoffeeVac…), but
customers search by use case (airtight container, cereal container). Google shows our
pages, but the titles/snippets say "TightVac" — which means nothing to a non-brand
searcher, so they scroll past.

## 4. Market sizing (Ahrefs)

UK volume as the concrete anchor; global = English searches across all countries.

| Keyword | UK vol/mo | Global vol/mo | Difficulty /100 | Our status |
|---|---|---|---|---|
| spice jars | 6,100 | 22,000 | 0 | have SpiceVac |
| food storage containers | 5,800 | 39,000 | 7 | pos ~13 |
| cereal container | 2,600 | 9,700 | 0 | pos ~11, page exists |
| airtight container | 1,500 | 19,000 | 0 | pos ~7 |
| dog food storage container | 1,100 | 13,000 | 0 | pos ~9, page exists |
| airtight storage containers | 800 | 4,300 | 2 | pos ~7 |
| flour storage container | 800 | 3,400 | 0 | pos ~8, page exists |
| airtight containers | 700 | 8,400 | 2 | pos ~9 |
| coffee storage container | 600 | 2,800 | 4 | have CoffeeVac |
| food storage container | 250 | 102,000 | 4 | pos ~13 |
| bulk storage containers | 150 | 1,100 | 0 | pos ~12, page exists |
| vacuum container | 100 | 1,900 | 0 | pos ~10 |
| sealed container | 100 | 1,300 | 0 | pos ~8 |

Cluster ≈ **20,000 UK searches/mo** (~230,000 global). All share the parent topic
**"food storage containers"** → winning structure is one strong hub linking to the
use-case collections.

## 5. Competitors for "airtight container" (UK)

| Pos | Site | Domain Rating | Page type | Read |
|---|---|---|---|---|
| 2 | ikea.com | 91 | Category | Hard to displace |
| 3 | solentplastics.co.uk | **25** | Single product | **Beatable** |
| 4 | amazon.co.uk | 93 | Search results | Marketplace |
| 7 | bbcgoodfood.com | 87 | Review article | Editorial |
| 8 | plastic-storage-boxes.co.uk | **24** | Single product | **Beatable** |
| 10 | argos.co.uk | 79 | Category | Retail giant |

Two page-1 competitors sit at DR 24–25 — weaker than tightpac. On-page optimization
should be enough to overtake them.

## 6. Technical health (Site Audit, health 97/100)

Errors worth actioning:
- Redirect loops — 39 URLs (can block indexing)
- Canonical URL has no incoming internal links — 113 (+73 this crawl)
- 404 / 4XX pages — 32 total
- 3XX redirect in sitemap — 2
- 8 pages exceed Googlebot's 2 MB crawl limit

Systemic content gap tied to the CTR problem:
- **376 pages with missing/empty meta descriptions** → Google writes poor snippets
- Meta description too long — 372; Title too long — 306; H1 missing — 146

## 7. Recommended actions (priority order)

1. Ship the on-page SEO changes in `2026-07-21-proposed-onpage-changes.md`
   (titles + meta for the airtight hub + use-case collections).
2. Fill the 376 missing meta descriptions (start with collection pages).
3. Fix the 39 redirect loops + remove 2 sitemap redirects.
4. Investigate the 113 canonical-no-internal-links regression (+73).
5. Add internal links from the homepage/hub → use-case collections.

## 8. Branding rule (applies to all copy)

- **TightVac** (one word) = the brand / product line. Use it on-site.
- **"tight vac"** (spaced) = a search variant — we rank for it, but **never write it
  on the site.** Google collapses the two, so on-page targeting of "TightVac" captures
  the spaced variant automatically.
