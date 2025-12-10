# Component Templates

Reusable React/Next.js templates for rendering SEO content pages from markdown files.

## Files

| File | Purpose |
|------|---------|
| `site-config.ts` | Brand and site configuration |
| `content.ts` | Content loading utilities |
| `PillarTemplate.tsx` | Main pillar/topic pages |
| `SubtopicTemplate.tsx` | Subtopic/cluster pages |
| `PAATemplate.tsx` | PAA blog posts |

## Quick Start

### 1. Copy to Your Project

```
templates/components/ → your-project/app/components/templates/
```

### 2. Configure `site-config.ts`

```typescript
export const defaultSiteConfig: SiteConfig = {
  brandName: "Your Brand",
  resourcesBasePath: "/resources",
  contactUrl: "/contact",
  ctaPrimaryText: "Get Started",
  contentDirectory: "../SEO Strategy/content",
  useStandardNaming: true,
};
```

### 3. Install Dependencies

```bash
npm install gray-matter react-markdown remark-gfm
```

### 4. Create Dynamic Route

```typescript
// app/resources/[...slug]/page.tsx
import { getContentBySlug, getChildPages } from '@/components/templates/content';
import PillarTemplate from '@/components/templates/PillarTemplate';
import SubtopicTemplate from '@/components/templates/SubtopicTemplate';
import PAATemplate from '@/components/templates/PAATemplate';

export default async function Page({ params }) {
  const { slug } = await params;
  const content = await getContentBySlug(slug);
  const childPages = await getChildPages(`/resources/${slug.join('/')}`);

  switch (content.frontmatter.template) {
    case 'pillar':
      return <PillarTemplate content={content} childPages={childPages} />;
    case 'subtopic':
      return <SubtopicTemplate content={content} childPages={childPages} />;
    case 'paa':
      return <PAATemplate content={content} />;
  }
}
```

## Passing Navigation Components

Templates accept optional Navigation, Footer, Breadcrumbs, and StructuredData components:

```tsx
import Navigation from '@/components/Navigation';
import Footer from '@/components/Footer';

<PillarTemplate
  content={content}
  childPages={childPages}
  Navigation={Navigation}
  Footer={Footer}
/>
```

## Content Directory Structure

```
SEO Strategy/content/
└── Pillar - {slug}/
    ├── {slug}.md                    # Pillar page
    └── Cluster - {subtopic}/
        ├── {subtopic}.md            # Subtopic page
        └── Blog/
            └── {post-slug}.md       # PAA post
```

## Template Features

All templates include:
- Responsive design
- Table of contents (sticky sidebar)
- Reading time calculation
- Scroll-to-top button
- Child pages grid
- CTA sections
- Structured data support

