# System Architecture

> **Version:** 7.0  
> **Purpose:** Autonomous website generation from idea to deployed site

## Overview

This system uses three specialized agents orchestrated by a central controller to transform business ideas into complete, SEO-optimized websites.

```
User Input → Orchestrator → PRD Agent → Structure Agent → Builder Agent → Complete Website
```

## Agent Pipeline

| Agent | Role | Input | Output |
|-------|------|-------|--------|
| **Orchestrator** | Workflow control, user communication | User commands | Agent invocations |
| **PRD Agent** | Idea analysis, requirements | Idea/URL | `project-document.md` |
| **Structure Agent** | Site architecture, SEO planning | PRD | Topical Map, YAML files |
| **Builder Agent** | Code generation, content creation | PRD + Structure | TSX files, Markdown content |

## Memory Model

The system uses a simple key-value memory store. Each agent reads specific keys and writes to exactly one key.

```
memory = {
  "idea": "",        // Original user input
  "prd": "",         // PRD Agent output
  "seo": "",         // Structure Agent output  
  "site_files": ""   // Builder Agent output
}
```

### Access Rules

| Agent | Reads | Writes |
|-------|-------|--------|
| PRD Agent | `idea` | `prd` |
| Structure Agent | `prd` | `seo` |
| Builder Agent | `prd`, `seo` | `site_files` |

### Behavior Rules

1. Agents only read their designated inputs
2. Agents overwrite (not append) their output key
3. No intermediate drafts or chain-of-thought stored
4. Re-running an agent replaces its previous output
5. No circular access (agents cannot read their own output key)

## Project Structure

Each project creates this folder structure:

```
{project-name}/                    # kebab-case folder name
├── Project Files/
│   └── project-document.md        # PRD output
├── SEO Strategy/
│   ├── 01. Topical Map.md         # Topic hierarchy
│   ├── 02. Core Pages.yaml        # Commercial pages + navigation
│   ├── 03. Supporting Pages.yaml  # SEO content silos
│   ├── Build Progress.md          # Build tracking
│   └── content/                   # Markdown content files
│       └── Pillar - {slug}/
│           ├── {slug}.md
│           └── Cluster - {subtopic}/
│               ├── {subtopic}.md
│               └── Blog/
│                   └── {post}.md
├── app/                           # Next.js project (root level)
│   ├── page.tsx                   # Homepage
│   ├── {core-page}/page.tsx       # Core pages
│   ├── resources/
│   │   ├── page.tsx               # Resources hub
│   │   └── [...slug]/page.tsx     # Dynamic SEO content
│   ├── components/
│   │   ├── Navigation.tsx
│   │   ├── Footer.tsx
│   │   ├── Breadcrumbs.tsx
│   │   ├── StructuredData.tsx
│   │   └── templates/             # Content templates
│   ├── lib/
│   │   ├── seo-utils.ts
│   │   ├── content.ts
│   │   └── sitemap-utils.ts
│   ├── sitemap/
│   │   └── page.tsx
│   └── sitemap.xml/
│       └── route.ts
└── public/
    └── robots.txt
```

## Content Hierarchy

The SEO content follows a 3-level hierarchy:

```
/resources (Hub)
│
├── /resources/{pillar}                    ← PILLAR (3,000+ words, broad topic)
│   └── /resources/{pillar}/{subtopic}     ← SUBTOPIC (2,000+ words, focused)
│       └── /resources/{pillar}/{subtopic}/{post}  ← PAA POST (1,200 words, question)
```

| Level | Purpose | Word Count | H2 Style |
|-------|---------|------------|----------|
| Pillar | Broad topic authority | 2,500-4,000 | Statements |
| Subtopic | Focused coverage | 1,800-2,500 | Statements |
| PAA Post | Question answering | 1,000-1,500 | Questions only |

## Page Types

### Core Pages (Full TSX)
Commercial/conversion pages built as complete TSX files:
- Homepage, About, Contact, FAQ, Privacy, Terms
- Services, Pricing, Features (business-model dependent)

### SEO Content (Template + Markdown)
Topic authority pages using reusable templates:
- Templates render markdown content files
- Dynamic routing via `/resources/[...slug]/page.tsx`
- Content stored in `SEO Strategy/content/`

## File References

| Reference | Location |
|-----------|----------|
| Agent prompts | `agents/*.md` |
| Shared rules | `rules/*.md` |
| Content templates | `templates/content/*.md` |
| Component templates | `templates/components/*.tsx` |
| Visual flowchart | `reference/flowchart.md` |

## Conventions

### Naming
- Project folders: `kebab-case`
- URLs: `kebab-case`, lowercase
- Content folders: `Pillar - {slug}`, `Cluster - {slug}`, `Blog/`
- YAML files: numbered prefix (`01.`, `02.`, `03.`)

### URLs
- Main pillars: `/resources/{topic}`
- Subtopics: `/resources/{topic}/{subtopic}`
- PAA posts: `/resources/{topic}/{subtopic}/{question-slug}`

### Build Tracking
Update `Build Progress.md` after each file is created. Use checkbox format:
```markdown
- [x] /about (completed)
- [ ] /contact (pending)
```

