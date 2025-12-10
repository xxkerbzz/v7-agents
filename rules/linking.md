# Internal Linking Rules

> How to create and validate internal links across all content.

## Core Principle

**All links must point to pages that exist in structure files.** Never create links to pages that aren't defined.

## Link Validation (Before Creating Any Link)

1. Check `02. Core Pages.yaml` for core page links
2. Check `03. Supporting Pages.yaml` for SEO content links
3. Check `01. Topical Map.md` for topic validation
4. If page doesn't exist in structure files → **do not link to it**

## Link Types

### Vertical Links (Hierarchy)
Links between parent and child pages:
- PAA Post → Subtopic Pillar → Main Pillar
- Minimum 2-3 vertical links per page

### Horizontal Links (Siblings)
Links between pages at the same level:
- Sibling PAA posts within same subtopic
- Sibling subtopics within same pillar
- 2-4 horizontal links per page

### Cross-Silo Links
Links to related content in other silos:
- As defined in `cross_silo_linking` section of YAML
- Use sparingly, only when genuinely relevant

## Anchor Text Guidelines

### DO:
- Use semantic anchor text related to the destination
- Weave links naturally into sentences
- Vary anchor text across links to the same page
- Place links in the middle or end of sentences

### DON'T:
- Start sentences with hyperlinks (feels robotic)
- Use "click here" or "learn more"
- Force exact-match keywords as anchor text
- Over-link (max 1 link per 200-300 words)

## Natural Link Placement

### BAD — Starting with the link:
```markdown
[AI-powered SEO](/resources/ai-powered-seo) transforms how businesses approach optimization.
```

### GOOD — Woven into sentence:
```markdown
Modern businesses are discovering how [AI-powered SEO](/resources/ai-powered-seo) transforms their approach to optimization.
```

### GOOD — Link in middle:
```markdown
The shift toward [automated SEO workflows](/resources/ai-powered-seo/automated-workflows) enables teams to focus on strategy.
```

### GOOD — Semantic anchor (not exact match):
```markdown
For WordPress sites, [optimizing for search engines](/resources/ai-powered-seo/wordpress-seo) involves both technical and content work.
```

## Link Placement Strategy

1. **First mention:** Link on first natural occurrence (not forced)
2. **Contextual:** Place where links add reader value
3. **Balanced:** ~1 link per 200-300 words
4. **Varied:** Mix mid-sentence, end-of-sentence positions

## Anchor Text Patterns by Destination

| Destination | Good Patterns |
|-------------|---------------|
| Parent Pillar | "the broader topic of [X]", "within [X] strategies" |
| Child Subtopic | "specifically for [X]", "[X] techniques" |
| Sibling Page | "related approaches like [X]", "similar to [X]" |
| Cross-Silo | "in combination with [X]", "integrating [X]" |

## Page-Specific Requirements

### Pillar Pages
- Link to each child subtopic naturally in body
- Link to related pillars in other silos (1-2)

### Subtopic Pages
- Link to parent pillar (1-2 times)
- Link to each child PAA post naturally
- Link to sibling subtopics where relevant

### PAA Posts
- Link to parent subtopic (1-2 times)
- Link to grandparent pillar (1 time)
- Link to sibling PAA posts where relevant

## Visual Rendering

All hyperlinks render as:
- **Blue text** (`text-blue-600`)
- **Hover effect:** darker blue + underline

This styling is automatic — just use standard markdown link syntax:
```markdown
[anchor text](/path/to/page)
```

## Common Mistakes

1. ❌ Linking to pages not in structure files
2. ❌ Starting every sentence with a link
3. ❌ Using exact-match keywords as anchor text
4. ❌ Linking the same page 5+ times on one page
5. ❌ Orphaning pages (no links pointing to them)

