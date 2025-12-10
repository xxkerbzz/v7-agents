# Subtopic Page Template

> Focused coverage of a specific aspect within a pillar topic.

**Template:** `"subtopic"`  
**Word Count Range:** 1,800-2,500 words (typical range)  
**Actual Target:** Use `word_count` from `03. Supporting Pages.yaml` → `subtopic_pillars[].word_count`  
**Save Location:** `SEO Strategy/content/Pillar - {silo}/Cluster - {slug}/{slug}.md`

**IMPORTANT:** The `word_count` value in the YAML file is the source of truth. This template shows structure and format only.

## Frontmatter

```yaml
---
title: "{Full Title}"
slug: "{url-slug}"
template: "subtopic"
metaTitle: "{Title} | {Brand}"
metaDescription: "{150-160 chars with primary keyword}"
primaryKeyword: "{main keyword}"
secondaryKeywords:
  - "{keyword 2}"
  - "{keyword 3}"
featuredSnippet: "{40-word definition}"
parentUrl: "/resources/{pillar-slug}"
parentTitle: "{Pillar Title}"
grandparentUrl: "/resources"
grandparentTitle: "Resources"
childUrls:
  - "/resources/{pillar}/{slug}/{paa-1}"
  - "/resources/{pillar}/{slug}/{paa-2}"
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
| template | Always `"subtopic"` |
| metaTitle | SEO title (50-60 chars) |
| metaDescription | SEO description (150-160 chars) |
| primaryKeyword | Main target keyword |
| featuredSnippet | 40-word definition |
| parentUrl | Parent pillar URL |
| parentTitle | Parent pillar title |
| grandparentUrl | `/resources` |
| grandparentTitle | `"Resources"` |
| childUrls | Array of PAA post URLs |
| schema | `"Article"` |

## Content Structure

```markdown
# {Title - matches frontmatter}

{40-word featured snippet, same as frontmatter.featuredSnippet}

## {Statement-Based H2}

{120-180 words. Lead with key point. Answer what/why/when.}

### {H3 Subsection}

{40-80 words. Specific aspect.}

### {H3 Subsection}

{40-80 words. Another aspect.}

## {Statement-Based H2}

{120-180 words.}

{Continue for 4-6 H2 sections total}

## Frequently Asked Questions

### {Question 1}?

{40-60 word direct answer.}

### {Question 2}?

{40-60 word direct answer.}

## Ready to {Action}?

{60-word CTA paragraph with clear next step.}

[{CTA Button Text} →](/contact)
```

## Rules

### Relationship to Parent
- More focused than parent pillar
- Covers one specific aspect in depth
- Links back to parent pillar naturally (1-2 times)

### Relationship to Children
- Links to each PAA post naturally in content
- Sets up questions that PAA posts answer

### H2 Structure
- 4-6 H2 sections
- **Statement-based, NOT questions**
- Each H2 has 2-3 H3 subsections

### Featured Snippet
- Exactly 40 words (±5)
- More specific than parent pillar's snippet
- Starts with "{Topic} is..." or "{Topic} involves..."

### Writing Style
- Paragraphs ≤ 100 words
- Sentences ≤ 25 words
- Lead each section with the key point
- Include 1-2 information-gain elements

### Internal Linking
See `rules/linking.md`. Key points:
- Link to parent pillar (1-2 times)
- Link to each child PAA post naturally
- Link to sibling subtopics where relevant
- **Never start sentences with hyperlinks**

## Example

```markdown
---
title: "WordPress SEO Optimization: Complete Guide"
slug: "wordpress-seo-optimization"
template: "subtopic"
metaTitle: "WordPress SEO Optimization Guide | WP SEO AI"
metaDescription: "Learn how to optimize WordPress for SEO with AI-powered tools. Complete guide covering plugins, content, technical SEO, and automation."
primaryKeyword: "wordpress seo optimization"
secondaryKeywords:
  - "wordpress seo"
  - "optimize wordpress for seo"
featuredSnippet: "WordPress SEO optimization involves configuring plugins, optimizing content structure, improving site speed, and implementing schema markup to help search engines understand and rank your WordPress site effectively."
parentUrl: "/resources/ai-powered-seo"
parentTitle: "AI-Powered SEO"
grandparentUrl: "/resources"
grandparentTitle: "Resources"
childUrls:
  - "/resources/ai-powered-seo/wordpress-seo-optimization/how-does-ai-seo-work"
  - "/resources/ai-powered-seo/wordpress-seo-optimization/best-ai-seo-plugins"
schema: "Article"
wordCount: 2200
lastUpdated: "2024-12-07"
---

# WordPress SEO Optimization: Complete Guide

WordPress SEO optimization involves configuring plugins, optimizing content structure, improving site speed, and implementing schema markup to help search engines understand and rank your WordPress site effectively.

## WordPress SEO Requires Both Technical and Content Work

Effective WordPress SEO combines technical configuration with strategic content creation. While understanding the fundamentals helps, [AI-powered SEO](/resources/ai-powered-seo) can automate much of this process.

### Technical Foundations

WordPress needs proper configuration before content optimization matters. This includes permalink structure, XML sitemaps, and site speed optimization.

### Content Optimization Essentials

Every page needs optimized titles, meta descriptions, and heading structure. If you're wondering [how AI handles this automatically](/resources/ai-powered-seo/wordpress-seo-optimization/how-does-ai-seo-work), the answer involves real-time analysis as you publish.

## Frequently Asked Questions

### What is the best WordPress SEO plugin?

The best plugin depends on your needs. Yoast offers simplicity, Rank Math provides more features, and AI-powered plugins automate the entire workflow.

### How long does WordPress SEO take to work?

Expect 2-4 months for initial rankings and 6-12 months for significant organic traffic growth.

## Ready to Automate WordPress SEO?

See how WP SEO AI optimizes your WordPress site automatically—from plugin configuration to content optimization.

[Book a Demo →](/contact)
```

## Validation

Before marking complete:

- [ ] Title contains primary keyword
- [ ] Featured snippet exactly 40 words (±5)
- [ ] 4-6 H2 sections, statement-based
- [ ] Each H2 has 2-3 H3 subsections
- [ ] Paragraphs ≤ 100 words
- [ ] Word count 1,800-2,500
- [ ] 2-3 FAQ questions with answers
- [ ] Links to parent pillar in body
- [ ] Links to child PAA posts in body
- [ ] All child URLs in frontmatter

