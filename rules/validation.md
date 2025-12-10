# Validation Checklists

> Quality checklists for each stage of the build process.

## Per-Page Checklist (All Pages)

Run before marking any page complete:

- [ ] Complete content (no placeholders, no TODOs)
- [ ] Word count within target range (±10%)
- [ ] All internal links verified against structure files
- [ ] SEO elements present (title, description, canonical)
- [ ] Proper heading hierarchy (H1 → H2 → H3)
- [ ] Schema markup valid JSON-LD
- [ ] No broken internal links
- [ ] CTA present and aligned with conversion goals

## PRD Validation

Before proceeding from PRD Agent:

- [ ] Summary is 2 sentences max
- [ ] Target user clearly defined
- [ ] Core problem articulated
- [ ] Value proposition is specific, not generic
- [ ] Core features are bulleted, actionable
- [ ] Differentiators explain what's unique
- [ ] Homepage angle provides clear hook
- [ ] Main SEO entity defined
- [ ] Positioning statement follows format: "This is X for Y that helps Z"

## Structure Validation

Before proceeding from Structure Agent:

### Topical Map
- [ ] 3-6 main topics (silos)
- [ ] 3-5 subtopics per main topic
- [ ] Hierarchy is logical and complete

### Core Pages YAML
- [ ] All universal pages present (About, Contact, FAQ, Privacy, Terms)
- [ ] Business-model specific pages included
- [ ] Each page has: url, title, h1, purpose, schema_type
- [ ] Navigation structure defined (header + footer)
- [ ] All URLs use kebab-case

### Supporting Pages YAML
- [ ] All silos from Topical Map present
- [ ] Each silo has entity relationships defined
- [ ] Cross-silo linking specified
- [ ] Main pillar defined for each silo
- [ ] At least 1 subtopic pillar per silo (initial build)
- [ ] At least 1 PAA post per subtopic (initial build)
- [ ] All PAA titles are natural questions with "?"

### Cross-Reference Check
- [ ] All silos in Topical Map appear in Supporting Pages YAML
- [ ] All navigation links point to valid pages
- [ ] Cross-silo references exist in both directions

## Builder Validation

### Step 1: Homepage + Infrastructure
- [ ] Homepage renders correctly
- [ ] Navigation works (including dropdowns)
- [ ] Footer renders with correct links
- [ ] Breadcrumbs component exists
- [ ] StructuredData component exists
- [ ] robots.txt created
- [ ] sitemap.xml initialized

### Step 2: Core Pages
- [ ] All core pages from YAML created
- [ ] Each page has SEO metadata
- [ ] Each page has breadcrumbs
- [ ] Each page has structured data
- [ ] sitemap.xml updated
- [ ] Build Progress.md updated

### Step 3a: Templates
- [ ] PillarTemplate.tsx works
- [ ] SubtopicTemplate.tsx works
- [ ] PAATemplate.tsx works
- [ ] content.ts loads markdown correctly
- [ ] Dynamic route renders templates
- [ ] Resources hub page exists

### Step 3b: Content
- [ ] All pillar content files created
- [ ] All subtopic content files created
- [ ] All PAA post content files created
- [ ] Each file has valid frontmatter
- [ ] Each file follows its template structure
- [ ] sitemap.xml updated with all pages
- [ ] Build Progress.md updated

## Navigation Component Validation

Critical for dropdown menus:

- [ ] **Hover test:** Trigger → move to submenu → menu stays open
- [ ] Single parent container wraps trigger AND dropdown
- [ ] No gap between trigger and dropdown (`top-full pt-1`, NOT `mt-2`)
- [ ] Chevron rotates when dropdown opens
- [ ] Mobile menu opens/closes correctly

## PAA Post Specific Checklist

- [ ] Title is a question ending with "?"
- [ ] ALL H2s are questions ending with "?"
- [ ] 3-6 H2 question sections
- [ ] Each H2 leads with direct answer
- [ ] Topic Foundation section present (50-80 words)
- [ ] Knowledge Synthesis section present (50-80 words)
- [ ] FAQ array in frontmatter (2-3 questions)
- [ ] Word count matches YAML target (`paa_posts.defaults.word_count` or override) ±10%
- [ ] Links to parent subtopic and grandparent pillar
- [ ] No prohibited content (unverified stats, fake case studies)

## Pillar/Subtopic Specific Checklist

- [ ] Title contains primary keyword
- [ ] Featured snippet exactly 40 words (±5)
- [ ] H2s are statement-based (NOT questions)
- [ ] Each H2 has 2-4 H3 subsections
- [ ] All paragraphs ≤ 120 words
- [ ] FAQ section with 3-5 questions
- [ ] CTA section with clear action
- [ ] All child URLs listed in frontmatter
- [ ] Internal links to children in body content
- [ ] Word count matches YAML target (`main_pillar.word_count` or `subtopic_pillars[].word_count`) ±10%

## Final Site Validation

Before declaring complete:

- [ ] All pages from structure files exist
- [ ] All navigation links work
- [ ] No 404 errors on any internal link
- [ ] sitemap.xml contains all pages
- [ ] robots.txt allows crawling
- [ ] Dev server runs without errors
- [ ] Mobile responsive on all pages

