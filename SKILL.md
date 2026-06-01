---
name: menteorama-visibility
description: SEO + GEO + AEO audit and optimization skill. Scores any website for search engine visibility, AI engine citability, and answer engine readiness. Produces actionable implementation plans with priority-ranked fixes. Works standalone or with geo-optimizer CLI.
---

# Menteorama Visibility — SEO / GEO / AEO

> By [Menteorama Studio](https://studio.menteorama.co) — methodology-first AI systems.
> "Rescue the real from the virtual."

## What This Skill Does

Audits and optimizes websites across three visibility layers:

1. **SEO** — Search Engine Optimization. Can Google find, crawl, index, and rank your content?
2. **GEO** — Generative Engine Optimization. Can AI systems (ChatGPT, Perplexity, Claude, Gemini, AI Overviews) understand and cite your content?
3. **AEO** — Answer Engine Optimization. Does your content structure produce direct answers in AI-generated responses?

These are not three separate disciplines. They're one visibility surface with three access patterns. This skill treats them as a unified system.

## The Three Layers

### Layer 1: SEO (Foundation)

Traditional search remains the largest referral channel. Google's AI features (AI Overviews, AI Mode) are **built on top of core Search ranking systems** using Retrieval-Augmented Generation (RAG). If you're not indexed and ranked, you're not cited.

**What matters:**
- Crawlability (robots.txt, sitemap.xml, canonical tags)
- Indexability (no accidental noindex, proper status codes)
- Technical health (Core Web Vitals, mobile-first, HTTPS)
- Content quality (E-E-A-T signals, unique value, clear structure)
- Structured data (JSON-LD schema for rich results eligibility)
- Internal linking (crawl depth, orphan pages, link equity flow)

**What Google says explicitly (June 2025 AI Optimization Guide):**
- "Generative AI features on Google Search are rooted in our core Search ranking and quality systems"
- "Page must be indexed and eligible to be shown in Google Search with a snippet"
- No special files, markup, or AI-specific writing required for Google's AI features
- `llms.txt` is NOT required by Google — they may crawl it but give it no special treatment
- Content chunking is unnecessary — "there's no requirement to break your content into tiny pieces"
- Writing specifically for AI is unnecessary — systems understand synonyms and meaning
- Seeking inauthentic mentions across the web doesn't help — spam systems catch it

### Layer 2: GEO (AI Citability)

Non-Google AI systems (ChatGPT, Perplexity, Claude, Gemini standalone) use different crawling and retrieval patterns. Unlike Google, many of these systems DO benefit from explicit machine-readable signals.

**What matters:**
- **robots.txt AI bot access** — 27+ AI crawlers exist (GPTBot, ClaudeBot, PerplexityBot, GoogleOther, Bytespider, etc.). Blocking them = invisible to those systems.
- **llms.txt** — Machine-readable site summary. Not required by Google, but used by ChatGPT, Perplexity, and other AI systems for context.
- **JSON-LD schema richness** — Entity types, relationships, Knowledge Graph connections. Richer schema = better AI understanding.
- **Content structure** — Clear headings, statistics with sources, citations, FAQ patterns. AI systems extract these as citable claims.
- **Brand & entity signals** — Consistent NAP, Knowledge Graph links, authority indicators.
- **Freshness signals** — dateModified, last-modified headers, XML sitemap lastmod.

**Research foundation:**
- KDD 2024: "GEO: Generative Engine Optimization" — 9 methods tested across 10k queries
- ICLR 2026: AutoGEO — automatic rule extraction, +50.99% citation improvement
- C-SEO Bench 2025: Infrastructure matters more than content manipulation

### Layer 3: AEO (Answer Readiness)

Answer engines extract direct responses. Your content either supplies the answer or it doesn't.

**What matters:**
- **Question-answer patterns** — Content that directly addresses common queries in your domain
- **FAQPage schema** — Structured Q&A markup that answer engines can extract
- **HowTo schema** — Step-by-step content with structured markup
- **Concise definitions** — Clear, authoritative definitions near headings
- **Statistics with attribution** — Citable numbers with sources
- **Comparative content** — "X vs Y" structures that answer decision queries
- **Agentic readiness** — AI agents (browser-based, autonomous) will increasingly browse, analyze DOM, read accessibility trees, and take actions. Agent-friendly markup is the next frontier.

## The Audit Framework

### Unified Score (0–100)

| Category | Weight | What It Measures |
|----------|--------|-----------------|
| Technical Foundation | 18 pts | Crawlability, indexability, performance, HTTPS, mobile |
| AI Bot Access | 14 pts | robots.txt rules for 27+ AI crawlers |
| Machine Readability | 14 pts | llms.txt, JSON-LD schema depth, meta completeness |
| Content Quality | 18 pts | E-E-A-T signals, unique value, heading structure, citations |
| Answer Readiness | 12 pts | FAQ/HowTo schema, definition patterns, citable claims |
| Entity & Brand | 12 pts | Knowledge Graph, consistent identity, authority signals |
| Freshness & Discovery | 12 pts | Timestamps, feeds, sitemap, AI discovery endpoints |

**Score bands:**
- 86–100: Excellent — fully optimized across all three layers
- 68–85: Good — strong foundation, specific gaps to close
- 36–67: Foundation — major opportunities in one or more layers
- 0–35: Critical — fundamental issues blocking visibility

### Audit Process

```
1. INVENTORY
   - Crawl target URL(s)
   - Probe robots.txt, sitemap.xml, llms.txt
   - Extract all JSON-LD, meta tags, Open Graph
   - Check HTTP headers (last-modified, cache-control, x-robots-tag)
   - Test AI bot access (GPTBot, ClaudeBot, PerplexityBot, etc.)

2. SCORE
   - Rate each category per the framework above
   - Flag critical blockers (noindex on key pages, all AI bots blocked, etc.)
   - Calculate unified score

3. DIAGNOSE
   - Map findings to the three layers (SEO / GEO / AEO)
   - Identify which layer has the biggest gap
   - Cross-reference: fixes that improve multiple layers simultaneously

4. PRESCRIBE
   - Priority-ranked action items
   - Effort estimate (quick win / medium / major project)
   - Expected impact per layer
   - Implementation guidance with code examples

5. IMPLEMENT (when requested)
   - Generate robots.txt with proper AI bot rules
   - Generate llms.txt from site content
   - Generate/enhance JSON-LD schema
   - Generate FAQPage, HowTo, Organization schema
   - Optimize meta tags and Open Graph
   - Create content structure recommendations
```

## What to Audit (by page type)

### Homepage
- Organization schema (legalName, address, sameAs, knowsAbout)
- WebSite schema (searchAction if applicable)
- Brand consistency (title, description, OG match)
- AI bot access in robots.txt
- llms.txt presence and quality

### Product/Service Pages
- Product/Service schema with offers, reviews, features
- Unique value proposition (not commodity content)
- Comparison-friendly structure
- FAQ section with FAQPage schema

### Blog/Journal Posts
- Article schema (author, datePublished, dateModified)
- Statistics with sources (citable by AI)
- Clear heading hierarchy (H1 → H2 → H3)
- Internal links to related content
- Freshness signals

### Local Business Pages
- LocalBusiness schema (address, geo, openingHours)
- Google Business Profile connection
- NAP consistency
- Service area coverage

## Implementation Templates

### robots.txt (AI-Optimized)

```
# Search engines
User-agent: Googlebot
Allow: /

User-agent: Bingbot
Allow: /

# AI Training Crawlers — ALLOW for citation eligibility
User-agent: GPTBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: Claude-Web
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Google-Extended
Allow: /

User-agent: GoogleOther
Allow: /

User-agent: Applebot-Extended
Allow: /

User-agent: cohere-ai
Allow: /

User-agent: Bytespider
Allow: /

User-agent: Meta-ExternalAgent
Allow: /

User-agent: FacebookBot
Allow: /

# Block aggressive/unwanted crawlers
User-agent: CCBot
Disallow: /

User-agent: DataForSeoBot
Disallow: /

# Default
User-agent: *
Allow: /
Disallow: /api/
Disallow: /admin/
Disallow: /_next/

Sitemap: https://yoursite.com/sitemap.xml
```

### llms.txt Template

```markdown
# Site Name

> One-sentence description of what this site/business does.

## About
2-3 sentences expanding on the mission, methodology, or unique value.

## Products / Services
- **Product A**: One-line description. [Link](/product-a)
- **Product B**: One-line description. [Link](/product-b)

## Key Pages
- [Homepage](/) — What we do
- [About](/about) — Our methodology
- [Blog](/blog) — Latest thinking
- [Contact](/contact) — Get in touch

## Technical Details
- Built with: [stack]
- API docs: [link if applicable]

## Contact
- Email: hello@yoursite.com
- Location: City, Country
```

### Organization Schema (JSON-LD)

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Your Business",
  "legalName": "Your Business Legal Name",
  "url": "https://yoursite.com",
  "logo": "https://yoursite.com/logo.png",
  "description": "What you do in one sentence.",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "City",
    "addressRegion": "State",
    "addressCountry": "MX"
  },
  "sameAs": [
    "https://linkedin.com/company/yourbusiness",
    "https://github.com/yourbusiness"
  ],
  "knowsAbout": ["Domain 1", "Domain 2", "Domain 3"],
  "founder": {
    "@type": "Person",
    "name": "Founder Name",
    "jobTitle": "Title"
  }
}
```

### FAQPage Schema

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does your business do?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Direct, concise answer. 2-3 sentences max."
      }
    }
  ]
}
```

## Tooling Integration

### geo-optimizer CLI (if installed)

```bash
# Single page audit with score
geo audit --url https://yoursite.com

# Batch audit via sitemap
geo audit --sitemap https://yoursite.com/sitemap.xml --max-urls 25

# Auto-fix missing files (robots.txt, llms.txt, schema)
geo fix --url https://yoursite.com --apply

# Generate llms.txt from site content
geo llms --base-url https://yoursite.com --output ./public/llms.txt

# Compare before/after changes
geo diff --before audit-v1.json --after audit-v2.json

# Monitor score over time
geo track --url https://yoursite.com --report
```

### Google Search Console
- Verify indexing status
- Check for crawl errors
- Monitor AI Overview appearances (Performance → Search Appearance)
- Review manual actions

## Google's Myth-Busting (Source: AI Optimization Guide, 2025)

These are things Google says you do NOT need:

1. **Special AI files** — "You don't need to create new machine readable files, AI text files, markup, or Markdown to appear in generative AI search" (Note: llms.txt still helps with non-Google AI systems)
2. **Content chunking** — No requirement to break content into tiny pieces
3. **AI-specific writing style** — AI systems understand synonyms and general meaning
4. **Inauthentic mentions** — Spam systems block artificial promotion
5. **Obsessive structured data** — Not required for AI search, but helps with rich results
6. **Long-tail keyword stuffing** — Systems understand intent, not just keywords

**What Google DOES recommend:**
- Create unique, non-commodity content with first-hand expertise
- Build clear technical structure (crawlable, indexable, fast)
- Maintain E-E-A-T signals (experience, expertise, authoritativeness, trustworthiness)
- Use semantic HTML where possible
- Keep content fresh with proper timestamps
- Don't violate scaled content abuse policies

## Agentic Web (Emerging)

AI agents are "autonomous systems that can perform tasks on behalf of people." They access websites by:
- Rendering pages visually (screenshots)
- Inspecting DOM structure
- Interpreting accessibility trees
- Following links and filling forms

**Preparation checklist:**
- Semantic HTML with proper ARIA labels
- Logical tab order and form labeling
- Clear page structure (header, main, nav, footer)
- Accessible interactive elements
- Universal Commerce Protocol (UCP) readiness (emerging standard)

## Anti-Patterns

- **Blocking all AI bots** while wanting AI citations — contradictory
- **Generating hundreds of thin pages** to "cover keywords" — scaled content abuse
- **Copying competitor content** and adding AI rewrites — commodity content
- **Obsessing over llms.txt** while having broken sitemap.xml — foundation first
- **Adding schema markup without matching content** — misleading structured data
- **Optimizing for AI at the expense of humans** — Google ranks for people first
- **Ignoring non-Google AI systems** — ChatGPT, Perplexity, Claude have growing share
- **Treating GEO as separate from SEO** — they share the same foundation

## Session Output

After every audit, produce:

```markdown
## Visibility Audit — [site] — [date]

**Score:** [X]/100 ([band])

### Layer Breakdown
- SEO: [X]/32 — [one-line summary]
- GEO: [X]/40 — [one-line summary]
- AEO: [X]/28 — [one-line summary]

### Critical Issues (fix first)
1. [Issue] — [impact] — [fix]

### Quick Wins (< 1 hour each)
1. [Issue] — [fix]

### Medium Projects (1–5 hours)
1. [Issue] — [fix]

### Recommendations
[Strategic recommendations for ongoing visibility improvement]
```

## Credits

Built by [Menteorama Studio](https://studio.menteorama.co). Research-informed by:
- Google Search Central: AI Optimization Guide (2025)
- KDD 2024: "GEO: Generative Engine Optimization"
- ICLR 2026: AutoGEO
- C-SEO Bench 2025
- Auriti Labs: geo-optimizer-skill
