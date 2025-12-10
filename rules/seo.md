# SEO Rules

> All SEO requirements consolidated in one place.

## Meta Tags (Required on All Pages)

| Tag | Requirement |
|-----|-------------|
| `<title>` | 50-60 characters, primary keyword near start |
| `meta description` | 150-160 characters, includes primary keyword |
| `canonical` | Absolute URL to the page |
| `viewport` | `width=device-width, initial-scale=1` |
| `robots` | `index, follow` (or appropriate directive) |

## Open Graph Tags

```html
<meta property="og:title" content="Page Title" />
<meta property="og:description" content="Description" />
<meta property="og:image" content="https://example.com/image.jpg" />
<meta property="og:url" content="https://example.com/page" />
<meta property="og:type" content="website" />
<meta property="og:site_name" content="Brand Name" />
```

## Twitter Cards

```html
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="Page Title" />
<meta name="twitter:description" content="Description" />
<meta name="twitter:image" content="https://example.com/image.jpg" />
```

## Structured Data (JSON-LD)

| Page Type | Required Schema |
|-----------|----------------|
| Homepage | `Organization`, `WebSite` |
| All pages | `BreadcrumbList` |
| Blog/Articles | `Article` |
| FAQ pages | `FAQPage` |
| Product pages | `Product` |
| Service pages | `Service` |
| Local business | `LocalBusiness` |

### Example: Article Schema
```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Article Title",
  "description": "Article description",
  "author": {
    "@type": "Organization",
    "name": "Brand Name"
  },
  "datePublished": "2024-01-15",
  "dateModified": "2024-01-15"
}
```

## Heading Hierarchy

1. **One H1 per page** — matches the page title
2. **H2s for main sections** — 5-8 per page typically
3. **H3s for subsections** — nested under H2s
4. **Never skip levels** — don't go H1 → H3

### H2 Style by Page Type

| Page Type | H2 Style | Example |
|-----------|----------|---------|
| Pillar | Statements | "AI-Powered SEO Transforms Manual Processes" |
| Subtopic | Statements | "WordPress SEO Requires Technical Configuration" |
| PAA Post | **Questions only** | "How Does AI-Powered SEO Work?" |

## Technical Requirements

1. **Semantic HTML5** — use `<article>`, `<section>`, `<nav>`, `<header>`, `<footer>`
2. **Alt text on images** — descriptive, includes keyword where natural
3. **Mobile-responsive** — all pages must work on mobile
4. **Clean URLs** — no query parameters, no trailing slashes
5. **Fast loading** — optimize images, minimize JS

## Sitemap Requirements

Update `sitemap.xml` after each batch of pages:

```xml
<url>
  <loc>https://example.com/page</loc>
  <lastmod>2024-01-15</lastmod>
  <changefreq>monthly</changefreq>
  <priority>0.8</priority>
</url>
```

### Priority Guidelines
| Page Type | Priority |
|-----------|----------|
| Homepage | 1.0 |
| Core pages | 0.8 |
| Pillar pages | 0.8 |
| Subtopic pages | 0.6 |
| PAA posts | 0.5 |

## robots.txt

```
User-agent: *
Allow: /

Sitemap: https://example.com/sitemap.xml
```

## URL Format

- All lowercase
- Hyphens between words (kebab-case)
- No special characters
- No file extensions
- Descriptive, keyword-rich

### URL Patterns
```
/                                    # Homepage
/about                               # Core page
/resources                           # Resources hub
/resources/{pillar}                  # Pillar page
/resources/{pillar}/{subtopic}       # Subtopic page
/resources/{pillar}/{subtopic}/{post} # PAA post
```

## Content Length Guidelines

| Page Type | Word Count | Notes |
|-----------|------------|-------|
| Homepage | 500-1,000 | Focused, conversion-oriented |
| Core pages | 500-1,500 | Varies by purpose |
| Pillar pages | 2,500-4,000 | Comprehensive coverage |
| Subtopic pages | 1,800-2,500 | Focused depth |
| PAA posts | 1,000-1,500 | Question-focused |

## Featured Snippets

For pillar and subtopic pages, include a 40-word featured snippet immediately after H1:

```markdown
# AI-Powered SEO: Complete Guide

AI-powered SEO uses machine learning and automation to optimize websites 
for search engines at scale, replacing manual keyword research, content 
creation, and technical optimization with intelligent systems that work 
continuously.
```

Format: "[Topic] is/uses/involves..." — complete, standalone definition.

