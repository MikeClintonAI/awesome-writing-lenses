<!-- zeroshot-brand-header:start -->
<div align="center">
  <a href="https://zeroshot.now">
    <img src="https://zeroshot.now/logo-512.png" alt="Zero Shot" width="88" height="88" />
  </a>
  <h1>Awesome Writing Lenses (996 Lenses · 61 Categories)</h1>
  <p>
    <a href="https://zeroshot.now"><img src="https://api.zeroshot.now/badge/lenses.svg" alt="Zero Shot 996 Lenses" /></a>
    <a href="https://zeroshot.now/demo"><img src="https://img.shields.io/badge/Try_Live_Demo-zeroshot.now-00e5ff?style=flat&labelColor=0b0f17" alt="Try Live Demo" /></a>
    <a href="https://api.zeroshot.now/mcp"><img src="https://img.shields.io/badge/MCP-Streamable_HTTP-ff2bd6?style=flat&labelColor=0b0f17" alt="Zero Shot MCP" /></a>
  </p>
  <p>
    <a href="https://zeroshot.now"><strong>zeroshot.now</strong></a> ·
    <a href="https://zeroshot.now/demo">Live Demo</a> ·
    <a href="https://zeroshot.now/lenses">996 Lenses</a> ·
    <a href="https://zeroshot.now/setup">Setup</a> ·
    <a href="https://zeroshot.now/agents">MCP &amp; Agents</a>
  </p>
  <p>
    <a href="https://zeroshot.now">
      <img src="https://zeroshot.now/og-zeroshot.png" alt="Zero Shot — Transform text anywhere with one hotkey (Alt+Shift+Z)" width="760" />
    </a>
  </p>
</div>
<!-- zeroshot-brand-header:end -->

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Lenses](https://img.shields.io/badge/Catalog-996%20Lenses%20%C2%B7%2061%20Categories-00d4aa)](https://zeroshot.now/lenses)
[![MCP](https://img.shields.io/badge/MCP-api.zeroshot.now%2Fmcp-6366f1)](https://api.zeroshot.now/mcp)

A curated, searchable, MIT-licensed public directory of **all 996 ZeroShot AI writing lenses across 61 domains**—with copy-paste `zs -l <id>` terminal commands, remote MCP usage, and deep links to [zeroshot.now/lenses](https://zeroshot.now/lenses).

> **Zero-prompt-leakage policy:** This repository indexes public catalog metadata (`id`, `label`, `description`, `category`) and invocation snippets only.

## Quickstart

### 1. Terminal CLI (`zs`, zero npm required)
```bash
curl -fsSL https://zeroshot.now/install.sh | ZEROSHOT_CLI_ONLY=1 sh

# Pipe any draft through a lens
echo "idk tell bob we cant do friday" | zs -l diplomat
git diff --staged | zs -l pr-description
pbpaste | zs -l polish | pbcopy

# Free semantic search across all 996 lenses
zs search "cold email to a busy founder"
zs suggest "hey can u send the deck by fri"
```

### 2. Remote MCP Server (Claude Code, Cursor, Goose, OpenClaw, Codex)
```json
{
  "mcpServers": {
    "zeroshot": {
      "type": "http",
      "url": "https://api.zeroshot.now/mcp"
    }
  }
}
```

### 3. Popular Everyday Lenses

| Lens ID | Best For | Command |
| --- | --- | --- |
| `polish` | Natural human clarity, removes AI slop | `pbpaste \| zs -l polish` |
| `diplomat` | Softens blunt feedback without losing the point | `echo "this wont work" \| zs -l diplomat` |
| `concise` | Cuts 40–60% bloat for busy readers | `pbpaste \| zs -l concise` |
| `pr-description` | Turns `git diff` into a crisp pull request summary | `git diff --staged \| zs -l pr-description` |
| `code-reviewer` | Constructive, blame-free PR review feedback | `echo "why did u write this" \| zs -l code-reviewer` |
| `promptcraft` | Upgrades rough LLM prompts with crisp constraints | `echo "make a dashboard" \| zs -l promptcraft` |
| `plainenglish` | Translates dense jargon into plain English | `pbpaste \| zs -l plainenglish` |
| `support-reply` | Calm, empathetic customer support responses | `pbpaste \| zs -l support-reply` |

## All 61 Categories (996 Lenses)

| Category | Lenses | Example CLI | Web Hub |
| --- | ---: | --- | --- |
| [Academia & Research](categories/academia-and-research.md) | 25 | `zs -l book-review-academic` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/academia-and-research) |
| [Agriculture & Farming](categories/agriculture-and-farming.md) | 15 | `zs -l agricultural-grant` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/agriculture-and-farming) |
| [Architecture & Design](categories/architecture-and-design.md) | 15 | `zs -l accessibility-audit` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/architecture-and-design) |
| [Audio & Podcast Production](categories/audio-and-podcast-production.md) | 20 | `zs -l ad-insertion-script` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/audio-and-podcast-production) |
| [Automotive & Mechanics](categories/automotive-and-mechanics.md) | 15 | `zs -l accident-report-auto` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/automotive-and-mechanics) |
| [Aviation & Aerospace](categories/aviation-and-aerospace.md) | 15 | `zs -l aircraft-discrepancy` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/aviation-and-aerospace) |
| [Communication](categories/communication.md) | 5 | `zs -l apologizer` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/communication) |
| [Consulting & Strategy](categories/consulting-and-strategy.md) | 20 | `zs -l benchmarking-report` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/consulting-and-strategy) |
| [Creative & Fun](categories/creative-and-fun.md) | 9 | `zs -l boomer` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/creative-and-fun) |
| [Creative Writing](categories/creative-writing.md) | 20 | `zs -l character-sketch` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/creative-writing) |
| [Crisis Management & PR](categories/crisis-management-and-pr.md) | 15 | `zs -l community-reassurance` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/crisis-management-and-pr) |
| [Culinary & Food Service](categories/culinary-and-food-service.md) | 20 | `zs -l allergen-notice` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/culinary-and-food-service) |
| [Customer Service](categories/customer-service.md) | 10 | `zs -l complaint-resolution` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/customer-service) |
| [Customer Success](categories/customer-success.md) | 20 | `zs -l adoption-report` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/customer-success) |
| [Data Science & Analytics](categories/data-science-and-analytics.md) | 20 | `zs -l ab-test-hypothesis` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/data-science-and-analytics) |
| [Dating & Social](categories/dating-and-social.md) | 7 | `zs -l afterdark` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/dating-and-social) |
| [DIY & Construction](categories/diy-and-construction.md) | 25 | `zs -l building-code-summary` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/diy-and-construction) |
| [E-commerce & Retail](categories/e-commerce-and-retail.md) | 25 | `zs -l abandoned-cart-email` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/e-commerce-and-retail) |
| [Editing](categories/editing.md) | 8 | `zs -l actionitems` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/editing) |
| [Education](categories/education.md) | 15 | `zs -l academic-summary` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/education) |
| [Email & Outreach](categories/email-and-outreach.md) | 5 | `zs -l coldemail` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/email-and-outreach) |
| [Event Planning](categories/event-planning.md) | 20 | `zs -l accessibility-plan` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/event-planning) |
| [Fashion & Apparel](categories/fashion-and-apparel.md) | 15 | `zs -l brand-collaboration` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/fashion-and-apparel) |
| [Finance](categories/finance.md) | 15 | `zs -l audit-finding` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/finance) |
| [Fitness & Coaching](categories/fitness-and-coaching.md) | 20 | `zs -l athlete-evaluation` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/fitness-and-coaching) |
| [Freelance & Solopreneur](categories/freelance-and-solopreneur.md) | 25 | `zs -l availability-update` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/freelance-and-solopreneur) |
| [Gaming & Tabletop](categories/gaming-and-tabletop.md) | 25 | `zs -l achievement-description` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/gaming-and-tabletop) |
| [Geopolitics & Policy](categories/geopolitics-and-policy.md) | 20 | `zs -l alliance-assessment` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/geopolitics-and-policy) |
| [Health & Wellness](categories/health-and-wellness.md) | 10 | `zs -l doctor-prep` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/health-and-wellness) |
| [Healthcare](categories/healthcare.md) | 15 | `zs -l clinical-trial-summary` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/healthcare) |
| [Hobbies](categories/hobbies.md) | 20 | `zs -l amateur-astronomer` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/hobbies) |
| [HR](categories/hr.md) | 15 | `zs -l benefits-summary` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/hr) |
| [IT & Network Admin](categories/it-and-network-admin.md) | 25 | `zs -l capacity-plan` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/it-and-network-admin) |
| [Language & Localization](categories/language-and-localization.md) | 15 | `zs -l cultural-adaptation` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/language-and-localization) |
| [Legal](categories/legal.md) | 15 | `zs -l arbitration-clause` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/legal) |
| [Local Government & Civic](categories/local-government-and-civic.md) | 15 | `zs -l budget-hearing` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/local-government-and-civic) |
| [Logistics & Supply Chain](categories/logistics-and-supply-chain.md) | 20 | `zs -l bill-of-lading` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/logistics-and-supply-chain) |
| [Marketing](categories/marketing.md) | 25 | `zs -l ab-test-copy` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/marketing) |
| [Meta](categories/meta.md) | 1 | `zs -l promptcraft` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/meta) |
| [Military](categories/military.md) | 20 | `zs -l after-action-report` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/military) |
| [Music Production](categories/music-production.md) | 15 | `zs -l album-review` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/music-production) |
| [Niche Tones](categories/niche-tones.md) | 20 | `zs -l anime-narrator` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/niche-tones) |
| [Non-Profit & NGO](categories/non-profit-and-ngo.md) | 20 | `zs -l advocacy-letter` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/non-profit-and-ngo) |
| [Outdoors & Recreation](categories/outdoors-and-recreation.md) | 25 | `zs -l backcountry-permit` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/outdoors-and-recreation) |
| [Parenting & Family](categories/parenting-and-family.md) | 15 | `zs -l babysitter-note` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/parenting-and-family) |
| [Personal Finance & Tax](categories/personal-finance-and-tax.md) | 15 | `zs -l budget-justification` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/personal-finance-and-tax) |
| [Personality](categories/personality.md) | 6 | `zs -l eli5` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/personality) |
| [Product Management](categories/product-management.md) | 25 | `zs -l acceptance-criteria` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/product-management) |
| [Professional](categories/professional.md) | 7 | `zs -l hr` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/professional) |
| [Property Management & Hospitality](categories/property-management-and-hospitality.md) | 25 | `zs -l airbnb-dispute` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/property-management-and-hospitality) |
| [Real Estate](categories/real-estate.md) | 10 | `zs -l buyer-letter` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/real-estate) |
| [Sales](categories/sales.md) | 15 | `zs -l cold-outreach` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/sales) |
| [Social & Community](categories/social-and-community.md) | 15 | `zs -l alumni-update` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/social-and-community) |
| [Social & Viral](categories/social-and-viral.md) | 4 | `zs -l linkedinbro` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/social-and-viral) |
| [Social Media](categories/social-media.md) | 20 | `zs -l app-store-desc` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/social-media) |
| [Software Engineering](categories/software-engineering.md) | 25 | `zs -l api-docs` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/software-engineering) |
| [Sports](categories/sports.md) | 20 | `zs -l athlete-interview` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/sports) |
| [Summaries](categories/summaries.md) | 4 | `zs -l analyst` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/summaries) |
| [Travel](categories/travel.md) | 10 | `zs -l airline-complaint` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/travel) |
| [Veterinary & Pet Care](categories/veterinary-and-pet-care.md) | 15 | `zs -l behavioral-assessment` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/veterinary-and-pet-care) |
| [Video & Streaming](categories/video-and-streaming.md) | 20 | `zs -l b-roll-shot-list` | [Browse on zeroshot.now](https://zeroshot.now/lenses/category/video-and-streaming) |

## Machine-Readable Index

- Full public JSON catalog: [`catalog.json`](catalog.json) (996 lenses)
- Live free API: `GET https://api.zeroshot.now/lenses`, `POST https://api.zeroshot.now/search-lenses`, `POST https://api.zeroshot.now/suggest-lenses`
- Interactive web explorer: [https://zeroshot.now/lenses](https://zeroshot.now/lenses)

## License

MIT
