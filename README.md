# Jewelry Dropshipping Scout

> A Claude Code plugin that autonomously researches jewelry dropshipping opportunities for the Danish market. Scouts trends, evaluates suppliers, calculates margins with 25% Danish VAT, checks EU/REACH compliance, analyzes competitors, and delivers structured reports you can act on.

## What This Plugin Does

This plugin gives Claude a **dedicated product researcher** focused entirely on the Danish jewelry e-commerce market. Ask it to find opportunities and it will autonomously search TikTok, Pinterest, Google Trends, Instagram, and fashion publications — then deliver a structured report with specific products, supplier options, margin calculations in DKK, and actionable recommendations.

It knows:
- What Danish consumers want (Scandinavian minimalism, sustainability, quality over quantity)
- What the competition looks like (Pilgrim, Pernille Corydon, Maanesten, Maria Black...)
- What EU law requires (REACH nickel limits, labeling, consumer protection)
- What the numbers need to be (margin math with 25% moms, shipping, customs, packaging, returns)

## 5 Operating Modes

### 1. Full Market Scan
```
"Find jewelry dropshipping opportunities for my Danish webshop"
```
Researches across TikTok, Pinterest, Google Trends, Instagram, and fashion publications. Identifies 3-5 top product categories, scores each on a 0-100 trend system, checks suppliers, calculates DKK margins, and saves a full report.

### 2. Category Deep-Dive
```
"Should I sell pearl jewelry? Analyze the Danish market."
```
Deep trend analysis for a specific category. Visits 5-7 Danish competitor sites. Finds products from multiple suppliers with full margin calculations including 25% Danish moms. Delivers positioning recommendation.

### 3. Supplier Evaluation
```
"Is CJdropshipping good for jewelry to Denmark?"
```
Evaluates a supplier on an 8-factor scorecard (/40): product quality, shipping to Denmark, EU compliance, catalog depth, integration, pricing, customer service, returns. Samples 10 products with full Danish landed cost breakdown.

### 4. Product Validation
```
"Should I sell minimalist gold rings at 399 DKK?"
```
Trend verification across platforms, competitive check against Danish stores, full margin calculation, EU/REACH compliance assessment, risk analysis, and a clear go/no-go recommendation.

### 5. Trend Report
```
"What jewelry trends are hot this week?"
```
Scans all major platforms for the latest jewelry trends. Categorizes as emerging, rising, peak, or declining. Adds Danish seasonal context (upcoming holidays, fashion events). Provides specific action items.

## Built-in Knowledge

### Danish Market Intelligence
- Consumer psychographics (Scandinavian minimalism, hygge aesthetic, anti-ostentation, sustainability values)
- Competitor positioning map with pricing ranges:

| Brand | Price Range (DKK) | Positioning |
|-------|-------------------|-------------|
| Pilgrim | 199-699 | Affordable fashion |
| Pernille Corydon | 500-2,500 | Minimalist gold |
| Maanesten | 400-1,800 | Sustainable gemstones |
| Maria Black | 800-3,500 | Edgy contemporary |
| Julie Sandlau | 500-1,500 | Feminine classic |
| Sif Jakobs | 700-4,000 | Italian-Danish luxury |

- DKK pricing psychology (299, 399, 499, 699, 799, 999 — never round numbers)
- Payment method priorities (MobilePay, Dankort, Klarna/ViaBill)
- Seasonal calendar (Jul = 30-40% of annual sales, Valentinsdag, Mors Dag, confirmation season)

### Margin Calculator
Every product evaluation includes a full Danish cost breakdown:

```
Product cost + Shipping to DK + Customs duty
= Subtotal
+ 25% Danish VAT (moms)
= Landed cost
+ Packaging + Payment fees + Return reserve (12%) + Marketing (25%)
= Total cost

Target retail: Nearest psychological DKK price point
Target margin: 50-60% (minimum viable: 40%)
```

### EU/REACH Compliance
- Nickel migration limits (piercings: <0.2 ug/cm2/week, skin contact: <0.5 ug/cm2/week)
- Lead, cadmium, chromium VI restrictions
- Danish consumer protection (14-day Fortrydelsesret, 24-month Reklamationsret)
- Labeling requirements (material composition, origin, importer info)
- Red flag detection (materials that signal compliance risk)

### Supplier Scorecard System
Evaluates suppliers on 8 factors (scored 1-5 each, total /40):

| Score | Rating | Action |
|-------|--------|--------|
| 35-40 | Excellent | Primary source |
| 28-34 | Good | Secondary source |
| 20-27 | Acceptable | Limited use, high vetting |
| <20 | Risky | Avoid |

Platforms covered: CJdropshipping, Spocket, Modalyst, AliExpress, Smyks.dk, NordicJewel, Faire.

### Trend Scoring System (0-100)

| Factor | Weight | What It Measures |
|--------|--------|-----------------|
| Search volume trajectory | 0-25 | Google Trends direction |
| Social engagement | 0-25 | TikTok/Pinterest/Instagram metrics |
| Market saturation | 0-20 | Competition level in Denmark |
| Seasonal timing | 0-15 | Alignment with Danish calendar |
| Danish relevance | 0-15 | Scandinavian aesthetic fit |

70+ = Excellent opportunity. 50-69 = Good. 30-49 = Consider. <30 = Pass.

## Reports

All reports are saved to `./jewelry-research/` in your working directory:

```
jewelry-research/
  market-scans/       2026-02-07-market-scan.md
  categories/         pearl-jewelry-2026-02-07.md
  suppliers/          cjdropshipping-2026-02-07.md
  trends/             weekly-2026-02-07.md
  products/           minimalist-gold-rings-2026-02-07.md
```

## Reference Files

The skill includes 8 deep-dive reference files:

| File | Content |
|------|---------|
| `danish-market-analysis.md` | Consumer behavior, cultural values, market leaders, pricing psychology |
| `eu-jewelry-compliance.md` | REACH regulations, nickel limits, customs/duty, labeling, consumer protection |
| `dropshipping-economics.md` | Cost structure templates, margin benchmarks, pricing frameworks, financial modeling |
| `trend-research-guide.md` | Platform-specific scouting (TikTok, Pinterest, Google Trends, Instagram), scoring |
| `supplier-database.md` | Supplier evaluations, platform comparisons, scorecards, vetting checklists |
| `competitive-intelligence.md` | Competitor analysis framework, gap identification, positioning strategies |
| `seasonal-strategy.md` | Month-by-month calendar, inventory timing, promotional planning |
| `danish-dropshipping-partners.md` | Danish logistics, payment processors (MobilePay, Dankort), legal requirements |

## Installation

### From Claude Code CLI

```bash
claude plugin install <path-to-this-directory>
```

### From GitHub

```bash
git clone https://github.com/dnh33/jewelry-dropshipping-scout.git
claude plugin install ./jewelry-dropshipping-scout
```

## Quick Start

After installation, try:

```
"Find me the top 3 jewelry dropshipping opportunities for a Danish webshop right now"
```

The agent will autonomously:
1. Search TikTok, Pinterest, Google Trends for trending jewelry categories
2. Filter for Danish market relevance (Scandinavian aesthetic, seasonal timing)
3. Score each opportunity (0-100)
4. Find specific products on supplier platforms
5. Calculate full Danish margins (including 25% moms)
6. Check EU/REACH compliance status
7. Analyze Danish competition for each category
8. Save a structured report to `./jewelry-research/market-scans/`

## Plugin Structure

```
jewelry-dropshipping-scout/
  .claude-plugin/
    plugin.json
  agents/
    jewelry-dropshipping-scout.md      # The autonomous agent
  skills/
    jewelry-dropshipping-intelligence/
      SKILL.md                          # Core reference knowledge
      references/
        danish-market-analysis.md
        eu-jewelry-compliance.md
        dropshipping-economics.md
        trend-research-guide.md
        supplier-database.md
        competitive-intelligence.md
        seasonal-strategy.md
        danish-dropshipping-partners.md
```

## Also Available In

This agent is also bundled in the [webshop-ux-expert](https://github.com/dnh33/webshop-ux-expert) plugin alongside the UX consultant agent.

## Contributing

Contributions welcome — especially:
- Updated supplier reviews and pricing
- New Danish market data
- Additional compliance information
- Trend tracking improvements
- New reference files

Please ensure all data includes sources and dates.

## License

MIT License — see [LICENSE](LICENSE) for details.

---

Built for Danish e-commerce entrepreneurs. Every recommendation grounded in market data, margin math, and compliance reality.
