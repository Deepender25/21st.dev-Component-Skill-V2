# 21st.dev Component Catalog — LLM Knowledge Base (v2)

A code-grounded, **deduplicated**, **choice-oriented** reference for **4,368 unique React/TypeScript UI components** from [21st.dev](https://21st.dev), with 7,559 source `.tsx` files included.

## What's new in v2

- **42% smaller** — collapsed 3,190 byte-identical "variant" entries into slim stubs (7,559 → 4,368 unique canonical)
- **Use-case navigation** — 20 use cases with 480 ranked recommendations (no more tag-grepping)
- **Decision tree** — step-by-step "I need X" flowchart at `indexes/decision_tree.md`
- **Alternatives graph** — every component has 3–10 similar alternatives listed in `indexes/alternatives.json`
- **Quick picks** — curated "top 5 per use case" tables at `indexes/quick_picks.md`
- **Name disambiguation** — 315 shared names (e.g. "button" has 23 distinct variants) with distinguishing info
- **Source code included** — every `.tsx` file at `components/{author}/{slug}.tsx`, paths match the `source_path` field

## Quick start

### For LLMs

Read `SKILL.md` first. It explains the choice-oriented philosophy and the 5 navigation patterns (use case, design language, complexity, tech stack, name disambiguation).

**Core principle**: Always offer 3–5 candidates with tradeoffs. Never just one canonical answer.

### For humans

- Browse `indexes/quick_picks.md` for curated top-5 lists per use case
- Browse `indexes/decision_tree.md` for the step-by-step flowchart
- Use `indexes/use_cases.json` for the full ranked recommendations

## File layout

| Path | Purpose |
|------|---------|
| `SKILL.md` | LLM entry point — choice-oriented philosophy + 5 navigation patterns |
| `README.md` | This file |
| `DESCRIPTION_SPEC.md` | Schema spec for every component JSON |
| `descriptions/{author}/*.json` | 4,368 canonical descriptions (full) |
| `descriptions/_variants/*.json` | 3,190 slim variant stubs (point to canonical) |
| `components/{author}/*.tsx` | 7,559 actual source files (paths match `source_path` field) |
| `indexes/decision_tree.md` | Step-by-step "I need X" flowchart |
| `indexes/quick_picks.md` | Curated top-5 tables for 10 common use cases |
| `indexes/use_cases.json` | 20 use cases × ranked recommendations (480 total) |
| `indexes/alternatives.json` | Component → 3-10 similar alternatives |
| `indexes/by_design_language.json` | 28 visual styles with top components |
| `indexes/by_complexity_tier.json` | Components grouped by complexity |
| `indexes/by_tech_stack.json` | 23 stack combinations |
| `indexes/name_disambiguation.json` | 315 shared names with distinguishing info |
| `indexes/author_index.json` | Per-author component lists |
| `indexes/tag_taxonomy.json` | All tags with component lists |
| `indexes/dedup_report.json` | Deduplication statistics |
| `indexes/catalog_stats.json` | Overall stats |
| `source/21st-dev-components.{json,md}` | Original scraped metadata |
| `worklog.md` | Full agent work log |

## Stats

- **7,559** total entries (4,368 canonical + 3,190 variant stubs)
- **7,559** source `.tsx` files included
- **373** unique authors
- **20** use cases indexed
- **28** design styles indexed
- **23** tech stacks indexed
- **315** shared names disambiguated
- **4,367** components with alternatives listed

## How it was built

1. **v1**: 7,559 descriptions written by GLM-5.2 sub-agents that read each `.tsx` source
2. **Deduplication**: MD5 hashing → 4,368 unique canonical entries
3. **Navigation layer**: Built use cases, alternatives graph, design-language map, decision tree, quick picks

No rule-based scripts generated any description text — scripts handled only batching, MD5 dedup, and index aggregation.
