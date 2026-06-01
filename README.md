# menteorama-visibility

A Claude Code skill for unified SEO + GEO + AEO website auditing and optimization.

**SEO** — Can search engines find and rank you?
**GEO** — Can AI systems understand and cite you?
**AEO** — Does your content produce direct answers?

These aren't three separate disciplines. They're one visibility surface with three access patterns. This skill treats them as a unified system.

## Install

### As a Claude Code skill

```bash
git clone https://github.com/menteorama/menteorama-visibility.git ~/.claude/skills/menteorama-visibility
```

### With geo-optimizer CLI (optional, adds automated scoring)

```bash
pip install geo-optimizer-skill
# or
uv tool install geo-optimizer-skill
```

## Usage

Open Claude Code and ask:

```
Audit menteorama.co for SEO, GEO, and AEO readiness
```

```
Generate an llms.txt file for my site
```

```
Check which AI bots my robots.txt is blocking
```

```
Score my site's visibility and give me a priority fix list
```

The skill activates automatically when the task involves search visibility, AI citability, or answer engine optimization.

## What It Audits

| Category | Weight | What It Measures |
|----------|--------|-----------------|
| Technical Foundation | 18 pts | Crawlability, indexability, performance |
| AI Bot Access | 14 pts | robots.txt rules for 27+ AI crawlers |
| Machine Readability | 14 pts | llms.txt, JSON-LD, meta completeness |
| Content Quality | 18 pts | E-E-A-T, unique value, heading structure |
| Answer Readiness | 12 pts | FAQ/HowTo schema, citable claims |
| Entity & Brand | 12 pts | Knowledge Graph, identity consistency |
| Freshness & Discovery | 12 pts | Timestamps, feeds, sitemap quality |

## Score Bands

- **86-100** Excellent — fully optimized across all three layers
- **68-85** Good — strong foundation, specific gaps to close
- **36-67** Foundation — major opportunities in one or more layers
- **0-35** Critical — fundamental issues blocking visibility

## Research Foundation

- [Google AI Optimization Guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) (2025)
- KDD 2024: "GEO: Generative Engine Optimization" (9 methods, 10k queries)
- ICLR 2026: AutoGEO (+50.99% citation improvement)
- C-SEO Bench 2025: Infrastructure > content manipulation

## Includes

- Unified audit framework (0-100 scoring)
- robots.txt template with 27+ AI bot rules
- llms.txt generation template
- JSON-LD schema templates (Organization, FAQPage, HowTo)
- Google myth-busting reference (what you DON'T need)
- Agentic web preparation checklist
- geo-optimizer CLI integration

## By

[Menteorama Studio](https://studio.menteorama.co) — methodology-first AI systems.

## License

MIT
