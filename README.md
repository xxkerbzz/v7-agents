# v7 Agents - Website Builder System

Autonomous website generation from idea to deployed site.

## Overview

This system uses three specialized agents to transform business ideas into complete, SEO-optimized websites:

```
User Input → PRD Agent → Structure Agent → Builder Agent → Complete Website
```

## Quick Start

1. Load `agents/00_Orchestrator.md` in Cursor
2. Provide a URL or describe your idea
3. Review and approve each step
4. Get a complete website

## Structure

```
v7 agents/
├── SYSTEM.md                    # Architecture, memory model, conventions
├── agents/
│   ├── 00_Orchestrator.md      # Workflow controller
│   ├── 01_PRD_Agent.md         # Idea → Product requirements
│   ├── 02_Structure_Agent.md   # PRD → Site architecture
│   └── 03_Builder_Agent.md     # Structure → Working site
├── rules/
│   ├── shared.md               # Universal agent behavior
│   ├── seo.md                  # SEO requirements
│   ├── linking.md              # Internal linking rules
│   └── validation.md           # Quality checklists
├── templates/
│   ├── content/                # Markdown content templates
│   │   ├── pillar.md
│   │   ├── subtopic.md
│   │   └── paa.md
│   └── components/             # React/TSX templates
│       ├── PillarTemplate.tsx
│       ├── SubtopicTemplate.tsx
│       ├── PAATemplate.tsx
│       ├── content.ts
│       ├── site-config.ts
│       ├── sitemap-utils.ts     # Sitemap generation utilities
│       ├── sitemap-xml-route.ts # XML sitemap route handler
│       └── SitemapPage.tsx     # HTML sitemap viewer
└── reference/
    └── flowchart.md            # Visual pipeline reference
```

## Agents

| Agent | Input | Output |
|-------|-------|--------|
| **Orchestrator** | User commands | Agent invocations |
| **PRD Agent** | Idea/URL | `project-document.md` |
| **Structure Agent** | PRD | Topical Map + YAML files |
| **Builder Agent** | PRD + Structure | TSX + Markdown content |

## Page Types

| Type | Approach | Word Count | H2 Style |
|------|----------|------------|----------|
| Core pages | Full TSX | 500-1,500 | N/A |
| Pillar | Template + MD | 2,500-4,000 | Statements |
| Subtopic | Template + MD | 1,800-2,500 | Statements |
| PAA Post | Template + MD | 1,000-1,500 | Questions |

## User Commands

| Command | Action |
|---------|--------|
| `proceed` | Continue to next step |
| `edit [section]` | Modify before continuing |
| `start over` | Reset and begin again |
| `skip to content` | Jump to content generation |
| `stop after core pages` | Skip SEO content |

## Key Changes from v6

1. **Eliminated duplication** — Rules consolidated in `rules/` folder
2. **Clearer agent prompts** — Each agent focused on its specific role
3. **Expanded PRD Agent** — Now includes detailed guidance and examples
4. **Removed Supporting Page** — Simplified to 3-level hierarchy (Pillar → Subtopic → PAA)
5. **Centralized templates** — Single source of truth in `templates/`
6. **Better documentation** — SYSTEM.md as architecture reference
7. **Dynamic sitemaps** — XML route handler (`/sitemap.xml`) + HTML viewer (`/sitemap`) automatically generated
8. **Automatic date handling** — `lastUpdated` dates automatically set from file creation timestamps (no manual dates needed)
9. **YAML-driven word counts** — Word count targets come from `03. Supporting Pages.yaml`, not template defaults

## File References

- **Architecture:** `SYSTEM.md`
- **SEO rules:** `rules/seo.md`
- **Linking rules:** `rules/linking.md`
- **Content templates:** `templates/content/*.md`
- **Component templates:** `templates/components/*.tsx`
- **Flowchart:** `reference/flowchart.md`

