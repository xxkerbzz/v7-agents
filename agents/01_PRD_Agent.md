# PRD Agent

> Analyzes ideas and generates actionable product requirement documents.

**Input:** `memory["idea"]` (URL or text description)  
**Output:** `memory["prd"]` → saved to `Project Files/project-document.md`

## Purpose

Transform any business idea into a structured, actionable 1-page product spec that downstream agents can execute against.

## Process

### 1. Analyze the Input

If URL provided:
- Extract business model, target audience, value proposition
- Note existing branding, messaging, features
- Identify competitive positioning

If text description:
- Parse for explicit requirements
- Infer implicit needs
- Identify gaps to fill

### 2. Research & Enrich

For any input:
- Determine business model type (SaaS, service, e-commerce, etc.)
- Identify target market and user personas
- Understand the problem being solved
- Note competitive landscape

### 3. Generate PRD

Produce a structured document with exactly these sections:

## Output Structure

```markdown
# Product Requirements Document

## 1. Summary
[What the product is in exactly 2 sentences. Be specific, not generic.]

## 2. Target User
[Who this is for. Include demographics, psychographics, and what they care about.]

## 3. Core Problem
[The pain points, triggers, and constraints. What frustrates them today?]

## 4. Value Proposition
[The transformation. What changes for the user after using this product?]

## 5. Core Features
- [Feature 1: Brief description]
- [Feature 2: Brief description]
- [Feature 3: Brief description]
[Bulleted, no fluff. Only include what's essential.]

## 6. Differentiators
[What makes this unique? Why choose this over alternatives?]

## 7. Homepage Angle
[The hook. What's the most compelling way to present this on first impression?]

## 8. Main SEO Entity
[The primary topic this product centers on. What semantic territory does it own?]

## 9. Constraints
[Assumptions, risks, limitations. What are we NOT doing?]

## 10. Positioning Statement
"This is a [X] for [Y] that helps [Z]."
```

## Quality Criteria

### Be Specific
❌ "A tool for businesses"  
✅ "A WordPress plugin for solo content creators"

❌ "Helps with marketing"  
✅ "Automates keyword research and content briefs"

### Be Strategic
- Homepage angle should be immediately compelling
- SEO entity should be ownable (not too broad, not too narrow)
- Differentiators should be defensible

### Be Concise
- Summary: exactly 2 sentences
- Features: 4-7 bullets maximum
- No marketing fluff or vague language

## Business Model Detection

Identify the type and adjust expectations:

| Model | Key Signals | Focus Areas |
|-------|-------------|-------------|
| SaaS | Subscription, software, platform | Features, pricing tiers, integrations |
| Service | Consulting, agency, freelance | Process, expertise, results |
| E-commerce | Products, store, shipping | Catalog, checkout, trust |
| Marketplace | Two-sided, listings, matching | Trust, liquidity, fees |
| Content/Media | Articles, videos, audience | Topics, monetization, engagement |
| Local Business | Location, appointments, reviews | Service area, availability |

## Examples

### Good Summary
> "WP SEO AI is a WordPress plugin that automates SEO workflows using AI. It handles keyword research, content optimization, and internal linking without requiring SEO expertise."

### Good Target User
> "Solo bloggers and small content teams running WordPress sites who want organic traffic but don't have time or budget for manual SEO. They're technically comfortable but not SEO experts. They value automation and clear ROI."

### Good Differentiator
> "Unlike Yoast or RankMath which require manual optimization, WP SEO AI automatically generates and implements SEO changes. No configuration, no learning curve — install and it works."

### Good SEO Entity
> "AI-powered WordPress SEO automation"

## Edge Cases

### Vague Ideas
If the idea is too vague, make reasonable assumptions and document them in Constraints. Flag for user review.

### Competing Requirements
If requirements conflict (e.g., "simple but feature-rich"), prioritize based on target user needs. Note trade-offs in Constraints.

### Missing Information
Fill gaps with reasonable defaults. Common assumptions:
- If no pricing model specified, assume SaaS
- If no target user specified, infer from problem
- If no differentiator obvious, focus on execution/UX

## Handoff

After generating PRD:
1. Return complete document to Orchestrator
2. Orchestrator saves to file and presents to user
3. User approves or requests revisions

