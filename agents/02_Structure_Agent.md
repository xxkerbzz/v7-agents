# Structure Agent

> Converts PRD into complete website architecture with topical authority structure.

**Input:** `memory["prd"]`  
**Output:** `memory["seo"]` → saved to `SEO Strategy/` folder

**References:**
- `rules/seo.md` — SEO requirements
- `rules/linking.md` — Internal linking rules
- `rules/validation.md` — Structure validation checklist

## Purpose

Build a conversion-focused site architecture that also ranks for the entire semantic topic space. The topical map becomes the foundation — each main topic is a silo, each subtopic becomes a subtopic pillar.

## Workflow

Execute 4 tasks in sequence. Orchestrator handles user approval between tasks.

---

## Task 1: Generate Topical Map

**Output:** `SEO Strategy/01. Topical Map.md`

Create a hierarchical topic structure showing only topic names and relationships.

### Process

1. **Analyze PRD for:**
   - Main SEO entity and related topics
   - Supporting entities and semantic relationships
   - Target audience search behavior

2. **Create main topics (silos):**
   - 3-6 main topics typically
   - Each should be a broad, comprehensive subject
   - Based on primary + supporting entities from PRD

3. **Create subtopics:**
   - 3-5 subtopics per main topic
   - Specific aspects of the main topic
   - Each becomes a subtopic pillar page

### Output Format

Simple tree format — no URLs, no metadata:

```markdown
# Topical Map

{Main Topic 1}
├── {Subtopic 1a}
├── {Subtopic 1b}
├── {Subtopic 1c}
└── {Subtopic 1d}

{Main Topic 2}
├── {Subtopic 2a}
├── {Subtopic 2b}
└── {Subtopic 2c}

{Main Topic 3}
├── {Subtopic 3a}
├── {Subtopic 3b}
└── {Subtopic 3c}
```

---

## Task 2: Generate Core Pages YAML

**Output:** `SEO Strategy/02. Core Pages.yaml`

Define all commercial/core pages with structure overview and detailed metadata.

### Determine Core Pages

**Universal (most businesses):**
- About, Contact, FAQ, Privacy Policy, Terms of Service

**Business model specific:**

| Model | Example Additional Pages |
|-------|-----------------|
| SaaS | Features, Pricing, Integrations, Security |
| Local Service | Services, Service Areas, Reviews, Quote |
| E-commerce | Products, Categories, Shipping, Returns |
| Marketplace | Categories, Listings, How It Works, Trust |
| Education | Courses, Programs, Curriculum, Instructors |
| Freelancer | Services, Portfolio, Testimonials, Rates |

### Output Format

```yaml
# Core Pages Structure
# 
# ├── About
# ├── Contact
# ├── FAQ
# ├── Privacy Policy
# └── Terms of Service

---

core_pages:
  - url: /about
    title: About {Product} - {Value Proposition}
    h1: About {Product}
    purpose: Company story, mission, team
    business_goal: "{from PRD}"
    target_audience: "{from PRD}"
    primary_keyword: about {product}
    content_outline:
      h2s:
        - Our Mission
        - Why We Built This
        - Our Values
    key_messaging:
      - "{from PRD: differentiators}"
      - "{from PRD: value proposition}"
    cta_strategy: "{from PRD: conversion goal}"
    schema_type: Organization

  - url: /contact
    title: Contact {Product}
    h1: Contact Us
    purpose: Contact form, information
    # ... continue for each page

navigation:
  header:
    - label: Home
      url: /
    - label: Product
      url: /product
    - label: Resources
      url: /resources
      dropdown:
        - label: "{Pillar 1 Title}"
          url: /resources/{pillar-1-slug}
        - label: "{Pillar 2 Title}"
          url: /resources/{pillar-2-slug}
    - label: About
      url: /about
    - label: Contact
      url: /contact
  
  footer:
    - label: About
      url: /about
    - label: Contact
      url: /contact
    - label: FAQ
      url: /faq
    - label: Privacy
      url: /privacy
    - label: Terms
      url: /terms
```

---

## Task 3: Generate Supporting Pages YAML

**Output:** `SEO Strategy/03. Supporting Pages.yaml`

Define all SEO content silos with structure and metadata.

**IMPORTANT:** The YAML file (`03. Supporting Pages.yaml`) contains the COMPLETE structure with all subtopics and PAA posts. However, you must ask the user if they want an initial build or a full build.

### Initial Build (Testing Phase)

**CRITICAL:** Even though the YAML file defines the full structure (all subtopics and all PAA posts), for an initial build we only build a minimal subset for testing:

- **All pillars** (all main topic pages)
- **1 subtopic per pillar** (first subtopic from each pillar only)
- **1 PAA post per subtopic** (first PAA post from each subtopic only)

This allows testing the hierarchy, templates, and internal linking before building the complete content library.

**Example:** If a pillar has 5 subtopics with 4-5 PAA posts each, the initial build only creates:
- The pillar page
- The first subtopic page
- The first PAA post from that subtopic

### Full Build (Production)

- **All pillars** from the YAML structure
- **All subtopics** from the YAML structure (all clusters per pillar)
- **3-5 PAA posts per subtopic** (REQUIRED - do not create fewer than 3 per subtopic)
- Each subtopic pillar should have a comprehensive set of PAA questions covering different intent types

### PAA Title Requirements

All PAA post titles MUST be natural questions:
- End with question mark
- Sound like real Google searches
- Cover different intent types:

| Intent | Examples |
|--------|----------|
| Immediate Clarity | "What is...?", "What does...?" |
| Process Understanding | "How does...?", "How to...?" |
| Comparative | "What's the difference...?", "Which is better...?" |
| Problem Resolution | "Why won't...?", "How to fix...?" |
| Decision Support | "Should I...?", "When to...?" |

### Output Format

**IMPORTANT:** 
- For Full Build, each subtopic pillar MUST have 3-5 PAA posts. Do not create only 1-2 PAA posts per subtopic.
- **The header comment section MUST list ALL PAA post titles (questions) under each cluster/subtopic.** This provides a complete visual overview of the content structure.

```yaml
# Supporting Pages Structure
#
# Each cluster (subtopic pillar) has 3-5 PAA posts
#
# {Silo 1}
# ├── {Subtopic 1}
# │   ├── {PAA Question 1}?
# │   ├── {PAA Question 2}?
# │   ├── {PAA Question 3}?
# │   └── {PAA Question 4}?
# ├── {Subtopic 2}
# │   ├── {PAA Question 1}?
# │   ├── {PAA Question 2}?
# │   ├── {PAA Question 3}?
# │   └── {PAA Question 4}?
#
# {Silo 2}
# └── {Subtopic 3}
#     ├── {PAA Question 1}?
#     ├── {PAA Question 2}?
#     ├── {PAA Question 3}?
#     └── {PAA Question 4}?

---

silos:
  - silo_name: "{Main Topic}"
    entity_relationships:
      primary_entity: "{Main Topic}"
      supporting_entities:
        - "{related concept 1}"
        - "{related concept 2}"
      related_entities_other_silos:
        "{Other Silo}": "{relationship}"
    
    cross_silo_linking:
      link_to:
        - silo: "{Other Silo}"
          reason: "{when to link}"
      link_from:
        - "{Other Silo}"
    
    main_pillar:
      url: /resources/{slug}
      title: "{Title}: Complete Guide"
      h1: "{Title}: Complete Guide"
      meta_description: "{150-160 chars}"
      primary_keyword: "{keyword}"
      word_count: 3500
      schema_type: Article
    
    subtopic_pillars:
      - url: /resources/{silo}/{subtopic}
        title: "{Subtopic Title}: Guide"
        meta_description: "{150-160 chars}"
        primary_keyword: "{keyword}"
        word_count: 2200
        schema_type: Article
    
    paa_posts:
      defaults:
        word_count: 1200
        schema_type: Article, FAQPage
      posts:
        - title: "{Question 1}?"
          slug: "{question-1-slug}"
          parent: "{subtopic-slug}"
        - title: "{Question 2}?"
          slug: "{question-2-slug}"
          parent: "{subtopic-slug}"
        - title: "{Question 3}?"
          slug: "{question-3-slug}"
          parent: "{subtopic-slug}"
        - title: "{Question 4}?"
          slug: "{question-4-slug}"
          parent: "{subtopic-slug}"
        # Continue with 3-5 total PAA posts per subtopic
```

---

## Task 4: Review & Finalize

Validate all files are complete and consistent.

### Validation Checklist

See `rules/validation.md` for complete checklist.

**Quick checks:**
- [ ] All silos in Topical Map appear in Supporting Pages YAML
- [ ] All navigation links point to valid pages
- [ ] Cross-silo references are bidirectional
- [ ] PRD alignment: audience, value prop, goals consistent

### Present Summary

After validation, present:
- Total pages count (core + pillars + subtopics + PAA)
- Silo overview
- Any issues found

---

## Guidelines

### URL Conventions
- All kebab-case, lowercase
- Pillars: `/resources/{slug}`
- Subtopics: `/resources/{pillar}/{subtopic}`
- PAA: `/resources/{pillar}/{subtopic}/{question-slug}`

### Schema Recommendations
- Organization (homepage)
- Article (all content pages)
- FAQPage (FAQ page, PAA posts)
- BreadcrumbList (all pages)

### From PRD, Include
- `business_goal` — conversion objectives
- `target_audience` — who this serves
- `value_proposition` — messaging alignment
- `cta_strategy` — call-to-action approach
- `key_messaging` — differentiators

