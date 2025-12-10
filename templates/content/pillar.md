# Pillar Page Template

> Main topic page providing comprehensive coverage of a broad subject.

**Template:** `"pillar"`  
**Word Count Range:** 2,500-4,000 words (typical range)  
**Actual Target:** Use `word_count` from `03. Supporting Pages.yaml` → `main_pillar.word_count`  
**Save Location:** `SEO Strategy/content/Pillar - {slug}/{slug}.md`

**IMPORTANT:** The `word_count` value in the YAML file is the source of truth. This template shows structure and format only.

## Frontmatter

```yaml
---
title: "{Full Title}"
slug: "{url-slug}"
template: "pillar"
metaTitle: "{Title} | {Brand}"
metaDescription: "{150-160 chars with primary keyword}"
primaryKeyword: "{main keyword}"
secondaryKeywords:
  - "{keyword 2}"
  - "{keyword 3}"
featuredSnippet: "{40-word definition for position zero}"
parentUrl: "/resources"
parentTitle: "Resources"
childUrls:
  - "/resources/{slug}/{subtopic-1}"
  - "/resources/{slug}/{subtopic-2}"
schema: "Article"
wordCount: {word_count_from_yaml}  # Use word_count from 03. Supporting Pages.yaml - NOT this example value
# lastUpdated is automatically set from file creation date - DO NOT set manually
---
```

### Required Fields

| Field | Description |
|-------|-------------|
| title | Full page title, contains primary keyword |
| slug | URL slug (kebab-case) |
| template | Always `"pillar"` |
| metaTitle | SEO title (50-60 chars) |
| metaDescription | SEO description (150-160 chars) |
| primaryKeyword | Main target keyword |
| featuredSnippet | 40-word definition |
| parentUrl | `/resources` |
| parentTitle | `"Resources"` |
| childUrls | Array of subtopic page URLs |
| schema | `"Article"` |

## Content Structure

```markdown
# {Title - matches frontmatter}

{40-word featured snippet, same as frontmatter.featuredSnippet}

## {Statement-Based H2}

{150-200 words. Lead with the key point. Cover what/why/when.}

### {H3 Subsection}

{40-80 words. Specific aspect.}

### {H3 Subsection}

{40-80 words. Another aspect.}

## {Statement-Based H2}

{150-200 words.}

### {H3}

{40-80 words.}

{Continue for 5-8 H2 sections total}

## Frequently Asked Questions

### {Question 1}?

{40-60 word direct answer.}

### {Question 2}?

{40-60 word direct answer.}

### {Question 3}?

{40-60 word direct answer.}

## Ready to {Action}?

{80-word CTA paragraph with clear next step.}

[{CTA Button Text} →](/contact)
```

## Rules

### H2 Structure
- 5-8 H2 sections
- **Statement-based, NOT questions**
- Each H2 has 2-4 H3 subsections

### Featured Snippet
- Exactly 40 words (±5)
- Starts with "{Topic} is..." or "{Topic} uses..."
- Complete, standalone definition

### Writing Style
- Paragraphs ≤ 120 words
- Sentences ≤ 25 words
- Lead each section with the key point
- Include 2+ information-gain elements (stats, examples, unique insights)

### Internal Linking
See `rules/linking.md`. Key points:
- Link to each child subtopic naturally in body
- Link to related pillars in other silos (1-2)
- **Never start sentences with hyperlinks**
- Use semantic anchor text

### FAQ Section
- 3-5 genuine questions users ask
- Direct answers (40-60 words each)
- Optimized for FAQ schema

## Example

```markdown
---
title: "AI-Powered SEO: The Complete Guide"
slug: "ai-powered-seo"
template: "pillar"
metaTitle: "AI-Powered SEO: Complete Guide | WP SEO AI"
metaDescription: "Learn how AI-powered SEO transforms search optimization with automation, content generation, and intelligent workflows for WordPress sites."
primaryKeyword: "ai-powered seo"
secondaryKeywords:
  - "ai seo tools"
  - "automated seo"
featuredSnippet: "AI-powered SEO uses machine learning and automation to optimize websites for search engines at scale, replacing manual keyword research, content creation, and technical optimization with intelligent systems that work continuously."
parentUrl: "/resources"
parentTitle: "Resources"
childUrls:
  - "/resources/ai-powered-seo/wordpress-seo-optimization"
  - "/resources/ai-powered-seo/automated-seo-workflows"
schema: "Article"
wordCount: 3500
lastUpdated: "2024-12-07"
---

# AI-Powered SEO: The Complete Guide

AI-powered SEO uses machine learning and automation to optimize websites for search engines at scale, replacing manual keyword research, content creation, and technical optimization with intelligent systems that work continuously.

## AI-Powered SEO Transforms Manual Processes

Traditional SEO requires countless hours of manual work. Modern businesses are discovering how [AI-powered automation](/resources/ai-powered-seo/automated-seo-workflows) changes this by handling research, content creation, and optimization tasks at scale.

### The Shift from Manual to Automated

Manual SEO involves researching keywords one by one and writing content piece by piece. AI systems handle these tasks continuously, identifying opportunities that manual research would miss.

### Why Businesses Are Adopting AI SEO

The economics are compelling. AI SEO tools produce more optimized content in a week than traditional methods produce in months, at a fraction of the cost.

## Frequently Asked Questions

### What is AI-powered SEO?

AI-powered SEO uses artificial intelligence and machine learning to automate search engine optimization tasks including keyword research, content creation, and technical audits.

### How long until AI SEO shows results?

Most businesses see initial ranking improvements within 2-3 months, with significant traffic gains after 4-6 months of consistent AI-powered optimization.

## Ready to Transform Your SEO?

See how WP SEO AI automates your entire workflow—from keyword research to content production. Book a demo to see the platform in action.

[Book a Demo →](/contact)
```

## Validation

Before marking complete:

- [ ] Title contains primary keyword
- [ ] Featured snippet exactly 40 words (±5)
- [ ] 5-8 H2 sections, statement-based
- [ ] Each H2 has 2-4 H3 subsections
- [ ] Paragraphs ≤ 120 words
- [ ] Word count 2,500-4,000
- [ ] 3-5 FAQ questions with answers
- [ ] CTA section with clear action
- [ ] All child URLs in frontmatter
- [ ] Internal links to subtopics in body

