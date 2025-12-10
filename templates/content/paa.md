# PAA Post Template

> Question-answering content optimized for featured snippets and PAA boxes.

**Template:** `"paa"`  
**Word Count Range:** 1,000-1,500 words (typical range)  
**Actual Target:** Use `word_count` from `03. Supporting Pages.yaml` → `paa_posts.defaults.word_count` (or override if specified per post)  
**Save Location:** `SEO Strategy/content/Pillar - {silo}/Cluster - {subtopic}/Blog/{slug}.md`

**IMPORTANT:** The `word_count` value in the YAML file is the source of truth. This template shows structure and format only.

## Frontmatter

```yaml
---
title: "{Question-Based Title}?"
slug: "{question-slug}"
template: "paa"
metaTitle: "{Question}? | {Brand}"
metaDescription: "{150-160 chars answering the question}"
primaryKeyword: "{main keyword phrase}"
secondaryKeywords:
  - "{keyword 2}"
  - "{keyword 3}"
parentUrl: "/resources/{silo}/{subtopic}"
parentTitle: "{Subtopic Title}"
grandparentUrl: "/resources/{silo}"
grandparentTitle: "{Silo Title}"
greatGrandparentUrl: "/resources"
greatGrandparentTitle: "Resources"
schema: "Article, FAQPage"
faq:
  - question: "{FAQ Question 1}?"
    answer: "{40-60 word answer}"
  - question: "{FAQ Question 2}?"
    answer: "{40-60 word answer}"
wordCount: {word_count_from_yaml}  # Use word_count from 03. Supporting Pages.yaml (or defaults.word_count) - NOT this example value
# lastUpdated is automatically set from file creation date - DO NOT set manually
---
```

### Required Fields

| Field | Description |
|-------|-------------|
| title | Question ending with "?" |
| slug | URL slug (kebab-case) |
| template | Always `"paa"` |
| metaTitle | SEO title (50-60 chars) |
| metaDescription | SEO description (150-160 chars) |
| primaryKeyword | Main keyword phrase |
| parentUrl | Subtopic page URL |
| parentTitle | Subtopic page title |
| grandparentUrl | Pillar page URL |
| grandparentTitle | Pillar page title |
| greatGrandparentUrl | `/resources` |
| greatGrandparentTitle | `"Resources"` |
| schema | `"Article, FAQPage"` |
| faq | Array of {question, answer} for FAQ schema |

## Content Structure

```markdown
# {Question-Based Title}?

## Topic Foundation

{2-3 sentences establishing the topic and previewing the questions ahead. 50-80 words.}

## {Question-Based H2}?

{Direct answer in first sentence. Then 80-150 words expanding with context, examples, or actionable advice.}

## {Question-Based H2}?

{Direct answer first. Then 80-150 words expanding.}

## {Question-Based H2}?

{Direct answer first. Then 80-150 words expanding.}

{Continue for 3-6 question-based H2 sections}

## Knowledge Synthesis

{2-3 sentences connecting all answers into actionable insights. 50-80 words.}

## Ready to {Action}?

{40-60 word CTA with clear next step.}

[{CTA Button Text} →](/contact)
```

## Rules

### Title
- Must be a natural question ending with "?"
- Should sound like a real Google search

### H2 Structure (CRITICAL)
- **ALL H2s MUST be questions ending with "?"**
- 3-6 question-based H2 sections
- Questions should follow natural curiosity flow

### Question Types
Mix these intent categories:

| Intent | Examples |
|--------|----------|
| Immediate Clarity | "What is...?", "What does...?" |
| Process Understanding | "How does...?", "How to...?" |
| Comparative | "What's the difference...?" |
| Problem Resolution | "Why won't...?", "How to fix...?" |
| Decision Support | "Should I...?", "Which is better...?" |

### Answer Format
- **Lead every section with the direct answer**
- First sentence = the answer
- Following sentences = context, examples, implications
- Total section: 80-150 words

### Word Counts
- Topic Foundation: 50-80 words
- Each H2 section: 80-150 words
- Knowledge Synthesis: 50-80 words
- CTA: 40-60 words
- Total: 1,000-1,500 words

### Internal Linking
See `rules/linking.md`. Key points:
- Link to parent subtopic (1-2 times)
- Link to grandparent pillar (1 time)
- Link to sibling PAA posts where relevant
- **Never start sentences with hyperlinks**

### Snippet Optimization
- Format answers for featured snippet capture
- Use lists where appropriate
- Include definition-style sentences
- Structure for voice search queries

## Example

```markdown
---
title: "How Does AI-Powered SEO Work for WordPress?"
slug: "how-does-ai-powered-seo-work-for-wordpress"
template: "paa"
metaTitle: "How Does AI-Powered SEO Work for WordPress? | WP SEO AI"
metaDescription: "Discover how AI-powered SEO works for WordPress sites. Learn about automated keyword research, content optimization, and intelligent workflows."
primaryKeyword: "ai powered seo wordpress"
secondaryKeywords:
  - "ai seo for wordpress"
  - "wordpress ai optimization"
parentUrl: "/resources/ai-powered-seo/wordpress-seo-optimization"
parentTitle: "WordPress SEO Optimization"
grandparentUrl: "/resources/ai-powered-seo"
grandparentTitle: "AI-Powered SEO"
greatGrandparentUrl: "/resources"
greatGrandparentTitle: "Resources"
schema: "Article, FAQPage"
faq:
  - question: "What technology powers AI SEO for WordPress?"
    answer: "AI SEO for WordPress uses large language models, machine learning algorithms, and natural language processing to automate keyword research, content creation, and optimization tasks within the WordPress ecosystem."
  - question: "How long until AI SEO shows results on WordPress?"
    answer: "Most WordPress sites see initial ranking improvements within 2-3 months of implementing AI-powered SEO, with significant traffic gains appearing after 4-6 months of consistent AI-optimized content production."
wordCount: 1200
lastUpdated: "2024-12-07"
---

# How Does AI-Powered SEO Work for WordPress?

## Topic Foundation

AI-powered SEO transforms how WordPress sites approach search optimization. Instead of manual keyword research and content creation, AI systems automate these processes—enabling faster execution and more comprehensive optimization than traditional methods.

## What Technology Powers AI-Powered SEO?

AI-powered SEO uses large language models combined with machine learning algorithms to understand search intent and generate optimized content. These systems process vast amounts of search data to identify opportunities that manual research would miss.

For WordPress specifically, AI SEO integrates directly with your CMS. Plugins connect to AI systems that analyze your content in real-time, suggesting optimizations as you write.

## How Does AI Automate Keyword Research?

AI automates keyword research by continuously analyzing search trends and competitor rankings. Instead of manually checking keyword tools, AI systems monitor your entire topic space and surface opportunities automatically.

The automation extends beyond discovery. AI prioritizes keywords by difficulty, volume, and relevance—delivering ready-to-execute content briefs rather than raw keyword data.

## What Can AI Optimize Automatically?

AI can optimize meta titles, descriptions, heading structure, and internal links automatically. When you publish content, AI systems analyze and apply optimizations without manual intervention.

Some [WordPress SEO optimization](/resources/ai-powered-seo/wordpress-seo-optimization) tools go further, suggesting content improvements and identifying thin content to expand.

## How Does AI Content Fit Into WordPress SEO?

AI-generated content serves as first drafts or complete articles depending on your workflow. The best approach combines AI efficiency with human expertise—AI handles research and drafts while humans add unique insights.

Within [AI-powered SEO](/resources/ai-powered-seo) strategies, content generation becomes one part of an integrated workflow covering research, creation, optimization, and monitoring.

## Knowledge Synthesis

AI-powered SEO works for WordPress by integrating machine learning directly into your content workflow. From keyword research to content creation to technical optimization, AI automates tasks that previously required dedicated teams—all managed from your WordPress dashboard.

## Ready to See AI SEO in Action?

Book a demo to see how WP SEO AI automates your entire WordPress SEO workflow—from research to content to optimization.

[Book a Demo →](/contact)
```

## Prohibited Content

Do NOT include:
- Specific statistics without sources
- Fabricated case studies
- Unverifiable success rates
- Promotional claims disguised as information

## Validation

Before marking complete:

- [ ] Title is a question ending with "?"
- [ ] ALL H2s are questions ending with "?"
- [ ] 3-6 H2 question sections
- [ ] Each H2 leads with direct answer
- [ ] Topic Foundation present (50-80 words)
- [ ] Knowledge Synthesis present (50-80 words)
- [ ] FAQ array in frontmatter (2-3 questions)
- [ ] Word count 1,000-1,500
- [ ] Links to parent subtopic and grandparent pillar
- [ ] All breadcrumb URLs in frontmatter

