# Builder Agent

> Converts PRD and structure files into a working Next.js website.

**Input:** `memory["prd"]`, `memory["seo"]`  
**Output:** `memory["site_files"]` → saved to project root folder

**References:**
- `templates/content/` — Content file templates
- `templates/components/` — Reusable TSX components
- `rules/seo.md` — SEO implementation requirements
- `rules/linking.md` — Internal linking in content
- `rules/validation.md` — Build validation checklists

## Architecture

Two approaches based on page type:

| Page Type | Approach | Output Location |
|-----------|----------|-----------------|
| Core pages | Full TSX | `app/{page}/page.tsx` |
| SEO content | Template + Markdown | `SEO Strategy/content/` + templates |

```
CORE PAGES                    SEO CONTENT
────────────                  ───────────
Full TSX files                Template + Content split

app/page.tsx                 SEO Strategy/content/*.md
app/about/page.tsx                     +
app/contact/page.tsx          app/components/templates/*.tsx
app/pricing/page.tsx                   +
                              app/resources/[...slug]/page.tsx
```

---

## Step 0: Initialize Build Progress

**CRITICAL:** Before starting any build work, create the complete `SEO Strategy/Build Progress.md` file with ALL pages listed upfront.

**IMPORTANT:** The Build Progress.md should list the COMPLETE structure from the YAML files (all pillars, all subtopics, all PAA posts), even if you're doing an initial build. This provides a full roadmap. For initial builds, only a subset will be built and marked as `[x]` when complete.

### Process

1. **Read `02. Core Pages.yaml`** to get all core page URLs
2. **Read `03. Supporting Pages.yaml`** to get all SEO content pages (pillars, subtopics, PAA posts)
3. **Create complete Build Progress.md** with:
   - All steps marked as `[ ]` (incomplete)
   - All core pages listed with `[ ]` (incomplete)
   - **Supporting Content section in hierarchical tree format:**
     - Each pillar as a top-level heading (`#### Pillar - {name}`)
     - Pillar page file nested under pillar heading (indented 2 spaces)
     - Each cluster nested under its pillar (indented 2 spaces from pillar)
     - Cluster page file nested under cluster (indented 4 spaces from pillar)
     - "Blog" section under each cluster (indented 4 spaces from pillar)
     - Each PAA post nested under its cluster's Blog section (indented 6 spaces from pillar)
   - **Complete structure:** List ALL pillars, ALL clusters per pillar, and ALL PAA posts per cluster from the YAML
   - Template section with all templates listed with `[ ]` (incomplete)
   - **Note:** For initial builds, only a subset will be built (all pillars + 1 cluster per pillar + 1 PAA per cluster), but the full hierarchical structure should still be listed

### Build Progress.md Template

**CRITICAL:** The supporting content section MUST use a hierarchical tree structure. Each pillar should show its clusters nested underneath, and each cluster should show its PAA posts nested underneath.

```markdown
# Build Progress

## Steps
- [ ] Step 1: Homepage + Infrastructure
- [ ] Step 2: Core Pages
- [ ] Step 3: SEO Content

## Core Pages (Full TSX)
- [ ] / (Homepage)
- [ ] /product
- [ ] /features
- [ ] /pricing
- [ ] /about
- [ ] /contact
- [ ] /faq
- [ ] /integrations
- [ ] /privacy
- [ ] /terms

## SEO Content (Template + Content)

### Templates
- [ ] PillarTemplate.tsx
- [ ] SubtopicTemplate.tsx
- [ ] PAATemplate.tsx
- [ ] content.ts
- [ ] site-config.ts
- [ ] Dynamic route
- [ ] Resources hub

### Supporting Content (Hierarchical Tree Structure)

#### Pillar - {pillar-name}
- [ ] content/Pillar - {slug}/{slug}.md
  - Cluster - {cluster-name-1}
    - [ ] content/Pillar - {slug}/Cluster - {subtopic-1}/{subtopic-1}.md
    - Blog
      - [ ] content/Pillar - {slug}/Cluster - {subtopic-1}/Blog/{paa-slug-1}.md
      - [ ] content/Pillar - {slug}/Cluster - {subtopic-1}/Blog/{paa-slug-2}.md
      - [ ] content/Pillar - {slug}/Cluster - {subtopic-1}/Blog/{paa-slug-3}.md
  - Cluster - {cluster-name-2}
    - [ ] content/Pillar - {slug}/Cluster - {subtopic-2}/{subtopic-2}.md
    - Blog
      - [ ] content/Pillar - {slug}/Cluster - {subtopic-2}/Blog/{paa-slug-1}.md
      - [ ] content/Pillar - {slug}/Cluster - {subtopic-2}/Blog/{paa-slug-2}.md

#### Pillar - {pillar-name-2}
- [ ] content/Pillar - {slug-2}/{slug-2}.md
  - Cluster - {cluster-name-1}
    - [ ] content/Pillar - {slug-2}/Cluster - {subtopic-1}/{subtopic-1}.md
    - Blog
      - [ ] content/Pillar - {slug-2}/Cluster - {subtopic-1}/Blog/{paa-slug-1}.md
      - [ ] content/Pillar - {slug-2}/Cluster - {subtopic-1}/Blog/{paa-slug-2}.md
  - Cluster - {cluster-name-2}
    - [ ] content/Pillar - {slug-2}/Cluster - {subtopic-2}/{subtopic-2}.md
    - Blog
      - [ ] content/Pillar - {slug-2}/Cluster - {subtopic-2}/Blog/{paa-slug-1}.md

... (repeat for all pillars from 03. Supporting Pages.yaml)
```

**CRITICAL Formatting Requirements:**
- **Hierarchical indentation:** Use 2 spaces per level (pillar → cluster → PAA post)
- **Tree structure:** Each pillar contains all its clusters, each cluster contains all its PAA posts
- **Visual clarity:** The indentation should clearly show the parent-child relationships
- **Complete structure:** List ALL pillars, ALL clusters per pillar, and ALL PAA posts per cluster from the YAML
- **Use exact paths:** Replace `{slug}`, `{subtopic}`, `{paa-slug}` with actual values from `03. Supporting Pages.yaml`
- **Mark items as `[x]` only after they are actually created and verified**

**Example of correct hierarchical structure:**
```markdown
#### Pillar - Auction Price Prediction
- [ ] content/Pillar - auction-price-prediction/auction-price-prediction.md
  - Cluster - Price Analysis Methods
    - [ ] content/Pillar - auction-price-prediction/Cluster - price-analysis-methods/price-analysis-methods.md
    - Blog
      - [ ] content/Pillar - auction-price-prediction/Cluster - price-analysis-methods/Blog/how-does-auction-price-prediction-work.md
      - [ ] content/Pillar - auction-price-prediction/Cluster - price-analysis-methods/Blog/what-are-the-best-price-analysis-methods-for-auction-items.md
  - Cluster - Comparable Sales Research
    - [ ] content/Pillar - auction-price-prediction/Cluster - comparable-sales-research/comparable-sales-research.md
    - Blog
      - [ ] content/Pillar - auction-price-prediction/Cluster - comparable-sales-research/Blog/how-do-i-find-comparable-sales-for-auction-items.md
      - [ ] content/Pillar - auction-price-prediction/Cluster - comparable-sales-research/Blog/what-makes-a-sale-comparable-for-auction-price-research.md
```

### After Step 0

- Build Progress.md exists with complete structure
- All pages are listed (ready to be checked off)
- Proceed to Step 1

---

## Step 1: Homepage + Infrastructure

**Output:** Full TSX

**Note:** The content loading system automatically sets `lastUpdated` dates from file creation timestamps. Agents should NOT manually set dates in frontmatter.

### Files to Create

```
app/
├── layout.tsx                  # Root layout (REQUIRED by Next.js)
├── globals.css                 # Global styles with Tailwind import
├── page.tsx                    # Homepage
├── components/
│   ├── Navigation.tsx          # Header nav (CLIENT COMPONENT - must have 'use client')
│   ├── Footer.tsx              # Footer (CLIENT COMPONENT - must have 'use client')
│   ├── Breadcrumbs.tsx         # Breadcrumb component (CLIENT COMPONENT - must have 'use client')
│   └── StructuredData.tsx      # JSON-LD component (CLIENT COMPONENT - must have 'use client')
├── lib/
│   ├── seo-utils.ts            # SEO helpers
│   └── sitemap-utils.ts        # Sitemap generation utilities
├── sitemap/
│   └── page.tsx                # HTML sitemap viewer (user-friendly)
└── sitemap.xml/
    └── route.ts                # XML sitemap route handler
public/
└── robots.txt
```

**CRITICAL - Real-time Updates:** After creating each file, **immediately update Build Progress.md:**
- Mark homepage `[x]` in "Core Pages (Full TSX)" section when `app/page.tsx` is created
- Mark template items `[x]` as each component is created (Navigation, Footer, Breadcrumbs, StructuredData)
- This provides real-time tracking of infrastructure progress

### Required Configuration Files

**CRITICAL:** These files are required for the build to succeed:

1. **`app/layout.tsx`** — Root layout (Next.js requirement)
   ```tsx
   import type { Metadata } from 'next';
   import './globals.css';
   
   export const metadata: Metadata = {
     title: '{Brand} - {Tagline}',
     description: '{Description from PRD}',
   };
   
   export default function RootLayout({
     children,
   }: Readonly<{
     children: React.ReactNode;
   }>) {
     return (
       <html lang="en">
         <body className="antialiased">{children}</body>
       </html>
     );
   }
   ```

2. **`app/globals.css`** — Global styles
   ```css
   @import "tailwindcss";
   ```

3. **`tsconfig.json`** — TypeScript configuration (project root)
   ```json
   {
     "compilerOptions": {
       "target": "ES2018",
       "lib": ["dom", "dom.iterable", "esnext"],
       "allowJs": true,
       "skipLibCheck": true,
       "strict": true,
       "noEmit": true,
       "esModuleInterop": true,
       "module": "esnext",
       "moduleResolution": "bundler",
       "resolveJsonModule": true,
       "isolatedModules": true,
       "jsx": "react-jsx",
       "incremental": true,
       "plugins": [{ "name": "next" }],
       "paths": { "@/*": ["./*"] }
     },
     "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
     "exclude": ["node_modules"]
   }
   ```
   **IMPORTANT:** `target: "ES2018"` is required for regex flags like `s` (dotAll) used in templates.

4. **`tailwind.config.ts`** — Tailwind configuration (project root)
   ```typescript
   import type { Config } from 'tailwindcss';
   
   const config: Config = {
     content: [
       './pages/**/*.{js,ts,jsx,tsx,mdx}',
       './components/**/*.{js,ts,jsx,tsx,mdx}',
       './app/**/*.{js,ts,jsx,tsx,mdx}',
     ],
     theme: { extend: {} },
     plugins: [],
   };
   
   export default config;
   ```

5. **`postcss.config.mjs`** — PostCSS configuration (project root)
   ```javascript
   /** @type {import('postcss-load-config').Config} */
   const config = {
     plugins: {
       '@tailwindcss/postcss': {},
     },
   };
   
   export default config;
   ```

6. **`package.json`** — Dependencies (project root)
   ```json
   {
     "name": "{project-name}",
     "version": "1.0.0",
     "private": true,
     "scripts": {
       "dev": "next dev",
       "build": "next build",
       "start": "next start",
       "lint": "next lint"
     },
     "dependencies": {
       "gray-matter": "^4.0.3",
       "next": "^14.0.0",
       "react": "^18.2.0",
       "react-dom": "^18.2.0",
       "react-markdown": "^10.1.0",
       "remark": "^15.0.1",
       "remark-gfm": "^4.0.1"
     },
     "devDependencies": {
       "@tailwindcss/postcss": "^4",
       "@types/node": "^20.0.0",
       "@types/react": "^18.2.0",
       "@types/react-dom": "^18.2.0",
       "tailwindcss": "^4",
       "typescript": "^5.0.0"
     }
   }
   ```

### Homepage Requirements

Build from PRD:
- Hero section with homepage angle
- Value proposition section
- Features overview
- Social proof / trust signals
- CTA section

See `rules/seo.md` for meta tags and structured data.

### Navigation Implementation

**Critical:** Dropdowns must work on hover. See `rules/validation.md` for the dropdown hover test.

```tsx
// Single parent container for hover
<div 
  onMouseEnter={() => setOpen(true)}
  onMouseLeave={() => setOpen(false)}
>
  <Trigger />
  {open && (
    <div className="absolute top-full pt-1">  {/* NOT mt-2 */}
      <DropdownMenu />
    </div>
  )}
</div>
```

**CRITICAL - Client Components:** Navigation, Footer, Breadcrumbs, and StructuredData MUST be client components because they are used in client component templates. Add `'use client'` directive at the top of each file:

```tsx
'use client';

import Link from 'next/link';
// ... rest of component
```

**CRITICAL:** Navigation must include all important pages:
- Home, Product, Features, Pricing (if applicable)
- Resources dropdown with all pillar pages (only the ones made yet)
- About, FAQ, Contact (FAQ should be in main nav, not just footer)
- Privacy and Terms can be footer-only (standard practice)

**Verify:** Every page defined in `02. Core Pages.yaml` must be accessible either:
1. From main navigation, OR
2. From footer links, OR
3. From Resources dropdown (for SEO content)

### Sitemap Implementation

**Use templates from `templates/components/`:**

1. **`app/lib/sitemap-utils.ts`** — Sitemap generation utilities
   - Copy from `templates/components/sitemap-utils.ts`
   - Update `BASE_URL` with production domain from PRD (or Vercel URL if deploying to Vercel)
   - **CRITICAL:** Update `corePages` array with ALL core pages from `02. Core Pages.yaml`
   - **MUST INCLUDE:** `/sitemap` page in the corePages array (priority: 0.5, changefreq: 'monthly')
   - **IMPORTANT:** When adding new core pages later, always update this array immediately after creating the page file
   - Defines `SitemapUrl` interface
   - Core pages configuration (home, about, contact, etc.)
   - `generateContentSitemapUrls()` — Scans content directory for SEO pages (automatically includes all SEO content)
   - `generateSitemapUrls()` — Combines core + content pages
   - Uses `BASE_URL` from PRD (or defaults to production domain)
   - Sets priorities: core pages (0.8-1.0), pillars (0.9), subtopics (0.7), PAA (0.6)

2. **`app/sitemap.xml/route.ts`** — XML sitemap route handler
   - Copy from `templates/components/sitemap-xml-route.ts`
   - Uses `generateSitemapUrls()` from `sitemap-utils.ts`
   - **CRITICAL:** Fallback sitemap MUST also include `/sitemap` page
   - Returns XML with proper headers (`Content-Type: application/xml`)
   - Includes fallback for build-time errors
   - Accessible at `/sitemap.xml` for search engines

3. **`app/sitemap/page.tsx`** — HTML sitemap viewer (client component)
   - Copy from `templates/components/SitemapPage.tsx`
   - Update `navItems` and `footerItems` from `02. Core Pages.yaml`
   - Update `brandName` from PRD
   - Update core pages filter logic if needed
   - Fetches `/sitemap.xml` on mount
   - Parses XML using `DOMParser`
   - Organizes URLs into sections: Main Pages, Legal Pages, Resource Pillars
   - Displays in table format with columns: Page, Last Modified, Change Frequency, Priority
   - Shows statistics: Total Pages, Sections, Resource Pillars
   - Includes Navigation, Footer, Breadcrumbs
   - Accessible at `/sitemap` for users

**Important:** Do NOT create `public/sitemap.xml` — use the dynamic route handler instead.

**CRITICAL:** Ensure ALL pages are in the sitemap:
- All core pages from `02. Core Pages.yaml`
- `/sitemap` page (HTML sitemap viewer)
- All SEO content pages (via `generateContentSitemapUrls()`)

### After Step 1

- **Verify Build Progress.md:** 
  - Step 1 should be marked as `[x]`
  - Homepage should be marked as `[x]` in "Core Pages (Full TSX)" section
  - All infrastructure files should be created (layout.tsx, globals.css, components, etc.)
- **Verify all required files exist:**
  - `app/layout.tsx` ✓
  - `app/globals.css` ✓
  - `tsconfig.json` ✓
  - `tailwind.config.ts` ✓
  - `postcss.config.mjs` ✓
  - `package.json` with all dependencies ✓
- **Verify import paths:**
  - All imports use correct relative paths
  - Navigation, Footer, Breadcrumbs, StructuredData are client components (have 'use client' directive)
  - Templates import components directly (not as props)
- Run dev server, verify rendering
- Test `/sitemap.xml` returns valid XML with all core pages
- Test `/sitemap` displays HTML viewer
- Verify all navigation links work
- Wait for user approval

---

## Step 2: Core Pages

**Output:** Full TSX

### Files to Create

One file per core page from `02. Core Pages.yaml`:

```
app/
├── about/page.tsx
├── contact/page.tsx
├── faq/page.tsx
├── privacy/page.tsx
├── terms/page.tsx
├── product/page.tsx       # If applicable
├── features/page.tsx      # If applicable
├── pricing/page.tsx       # If applicable
└── ...
```

### Per Page Process

1. Load page definition from `02. Core Pages.yaml`
2. Build complete TSX with:
   - SEO metadata (title, description, OG tags)
   - Structured data (JSON-LD)
   - Breadcrumbs
   - Full content based on outline
   - CTA aligned with strategy
3. Save file
4. **Update sitemap immediately:**
   - Open `app/lib/sitemap-utils.ts`
   - Add the new page to the `corePages` array if it's not already there
   - Use appropriate priority and changefreq based on page type:
     - Homepage: priority 1.0, changefreq 'weekly'
     - Main pages (product, features, pricing): priority 0.9, changefreq 'monthly'
     - Standard pages (about, contact, faq): priority 0.8, changefreq 'monthly'
     - Legal pages (privacy, terms): priority 0.5, changefreq 'yearly'
     - Resources hub: priority 0.9, changefreq 'weekly'
   - Format: `{ loc: \`${BASE_URL}{url}\`, lastmod: CURRENT_DATE, changefreq: '...', priority: ... }`
   - **CRITICAL:** Ensure `/sitemap` page is always included in corePages array (priority: 0.5, changefreq: 'monthly')
5. **Update Build Progress.md immediately:** 
   - Mark the specific page as `[x]` in the "Core Pages (Full TSX)" section
   - Use the exact URL path from Build Progress.md (e.g., `/product`, `/about`)
   - This provides real-time tracking of which pages have been created
6. Next page

### After Step 2

- **Update Build Progress.md:** Mark Step 2 as `[x]` when all core pages are complete
- **Verify sitemap includes all core pages:**
  - Check `app/lib/sitemap-utils.ts` - `corePages` array should include ALL pages from `02. Core Pages.yaml`
  - Verify `/sitemap` page is included (priority: 0.5, changefreq: 'monthly')
  - Test `/sitemap.xml` returns valid XML with all core pages
  - Test `/sitemap` HTML viewer shows all core pages
- Verify all navigation links work
- Wait for user approval

---

## Step 3: SEO Content

Two phases: templates first, then content.

### Phase 3a: Templates + Content System

**Use the reusable templates from `templates/components/`**

#### Steps

1. **Copy templates to project:**
   ```
   templates/components/ → app/components/templates/
   ```
   Files: `PillarTemplate.tsx`, `SubtopicTemplate.tsx`, `PAATemplate.tsx`, `content.ts`, `site-config.ts`
   
   **After each file is copied:**
   - **Update Build Progress.md immediately:** Mark the specific template as `[x]` (e.g., `PillarTemplate.tsx`, `SubtopicTemplate.tsx`, etc.)

2. **Configure `site-config.ts`:**
   ```typescript
   export const defaultSiteConfig = {
     brandName: "{from PRD}",
     resourcesBasePath: "/resources",
     contactUrl: "/contact",
     ctaPrimaryText: "{from PRD: CTA}",
     contentDirectory: "SEO Strategy/content",  // CRITICAL: Relative to project root, NOT "../"
     useStandardNaming: true,
   };
   ```
   
   **CRITICAL:** `contentDirectory` must be relative to project root (e.g., `"SEO Strategy/content"`), NOT relative to app directory (NOT `"../SEO Strategy/content"`). The `getContentDirectory()` function in `content.ts` handles path resolution correctly when using project root-relative paths.
   
   **After configuration:**
   - **Update Build Progress.md immediately:** Mark `site-config.ts` as `[x]`

3. **Create dynamic route:**
   `app/resources/[...slug]/page.tsx`
   
   - Load content by slug using `getContentBySlug()`
   - Select template based on `frontmatter.template`
   - **CRITICAL:** Do NOT pass Navigation, Footer, Breadcrumbs, StructuredData as props
   - Templates will import these components directly (they must be client components)
   - Only pass: `content`, `childPages`, and optionally `siteConfig`
   
   **After creating dynamic route:**
   - **Update Build Progress.md immediately:** Mark `Dynamic route` as `[x]`

4. **Create resources hub:**
   `app/resources/page.tsx`
   
   - List all pillar pages
   - Link to each silo
   
   **After creating resources hub:**
   - **Update Build Progress.md immediately:** Mark `Resources hub` as `[x]`

5. **Create content directory:**
   ```
   SEO Strategy/content/
   └── Pillar - {slug}/
       └── Cluster - {subtopic}/
           └── Blog/
   ```

#### After Phase 3a

- **Verify Build Progress.md:** All template items should be marked as `[x]` (PillarTemplate.tsx, SubtopicTemplate.tsx, PAATemplate.tsx, content.ts, site-config.ts, Dynamic route, Resources hub)
- **CRITICAL:** Verify `content.ts` uses `getContentDirectory()` function (not simple path.join)
- **CRITICAL:** Verify `site-config.ts` has `contentDirectory: "SEO Strategy/content"` (project root relative, NOT "../")
- **CRITICAL:** Verify that Navigation, Footer, Breadcrumbs, StructuredData are client components (have 'use client' directive)
- **CRITICAL:** Verify templates import components directly (not as props) - templates should have imports like `import Navigation from '../Navigation'`
- **CRITICAL:** Verify dynamic route does NOT pass components as props - only pass `content`, `childPages`, and optionally `siteConfig`
- Verify templates render correctly
- Test with placeholder content
- Verify import paths are correct (templates import components directly, not as props)
- Wait for user approval

---

### Phase 3b: Generate Content Files

**Output:** Markdown files in `SEO Strategy/content/`

**CRITICAL - Initial Build vs Full Build:**

**IMPORTANT:** The `03. Supporting Pages.yaml` file contains the COMPLETE structure with all subtopics and PAA posts defined. However, you must determine if this is an initial build or full build:

- **Initial Build (Testing):** Build only:
  - All pillar pages (all main topics)
  - First subtopic per pillar only (1 cluster per pillar)
  - First PAA post per subtopic only (1 PAA per cluster)
  
- **Full Build (Production):** Build everything from the YAML:
  - All pillar pages
  - All subtopic pages (all clusters per pillar)
  - All PAA posts (3-5 per subtopic as defined in YAML)

**Ask the user which build type they want before starting Phase 3b.**

#### Directory Structure

```
SEO Strategy/content/
└── Pillar - {slug}/
    ├── {slug}.md                           # Pillar page
    └── Cluster - {subtopic}/
        ├── {subtopic}.md                   # Subtopic page
        └── Blog/
            └── {question-slug}.md          # PAA post
```

#### Content File Format

All files use YAML frontmatter + markdown body.

**See `templates/content/` for detailed templates:**
- `pillar.md` — Pillar page format
- `subtopic.md` — Subtopic page format
- `paa.md` — PAA post format

#### Per File Process

1. **Load page definition from `03. Supporting Pages.yaml`**
   - **For Initial Build:** Only process the first subtopic per pillar and first PAA post per subtopic
   - **For Full Build:** Process all subtopics and all PAA posts as defined in YAML
   - Read `word_count` from YAML (NOT from template defaults)
   - Use YAML `word_count` value in frontmatter
   - All other metadata from YAML (title, meta_description, primary_keyword, etc.)

2. **Apply appropriate template from `templates/content/`**
   - Use template for structure and format guidance
   - **DO NOT use template's example `wordCount` value**
   - Use the `word_count` from YAML instead

3. **Generate complete content with:**
   - Frontmatter with `wordCount` set to YAML `word_count` value
   - All other frontmatter fields from YAML **EXCEPT `lastUpdated`** (system auto-populates from file creation date)
   - Full markdown body that matches the YAML `word_count` target (±10% acceptable)
   - Natural internal links (see `rules/linking.md`)

4. **Save file** (system automatically sets `lastUpdated` from file creation date)

5. **Sitemap automatically updated:** 
   - SEO content pages (pillars, subtopics, PAA posts) are automatically included in the sitemap via `generateContentSitemapUrls()`
   - No manual sitemap update needed for SEO content - the function scans the content directory
   - The sitemap will include the new page on the next request to `/sitemap.xml`

6. **Update Build Progress.md immediately:** 
   - Mark the specific file as `[x]` in the hierarchical tree structure
   - **For pillar pages:** Find the `#### Pillar - {name}` section, locate the pillar file (indented 2 spaces), mark as `[x]`
   - **For subtopic/cluster pages:** Find the pillar section, locate the cluster (indented 2 spaces), find the cluster file (indented 4 spaces), mark as `[x]`
   - **For PAA posts:** Find the pillar section, locate the cluster, find the "Blog" section (indented 4 spaces), locate the PAA post (indented 6 spaces), mark as `[x]`
   - Use the exact hierarchical tree structure from Build Progress.md to find the correct location
   - The indentation levels help identify the correct parent-child relationships
   - This provides real-time tracking of which content files have been created

7. **Next file**

**CRITICAL:** The `word_count` in YAML is the source of truth. Template files show examples only. Always use the YAML value.

**IMPORTANT:** Do NOT set `lastUpdated` in frontmatter. The system automatically uses the file's creation date when loading content. This ensures dates accurately reflect when pages were actually created.

#### After Phase 3b

- **Update Build Progress.md:** 
  - Mark Step 3 as `[x]` when all content is complete
  - **For Initial Build:** Only the limited subset should be marked as `[x]` (all pillars, 1 subtopic per pillar, 1 PAA per subtopic)
  - **For Full Build:** All items in Build Progress.md should be marked as `[x]`
  - All pillars, subtopics, and PAA posts (as per build type) should be complete
- **CRITICAL:** Verify sitemap includes ALL pages:
  - All core pages from `02. Core Pages.yaml`
  - `/sitemap` page
  - All pillar pages (should match count in Build Progress.md)
  - All subtopic pages (should match count in Build Progress.md)
  - All PAA posts (should match count in Build Progress.md)
- **CRITICAL:** Test that `getAllContentSlugs()` finds all content files:
  - Run build and check for warnings about missing content directory
  - Verify `generateContentSitemapUrls()` returns all SEO pages (count should match Build Progress.md)
- Verify all content renders correctly
- Test `/sitemap` shows all pages organized by pillar
- Verify all navigation links work (main nav + footer)
- **Final check:** Build Progress.md should show all items as `[x]` - if any are still `[ ]`, those pages are missing
- Present final site for review

---

## Build Progress Tracking

**LOCATION:** This section is for reference. The actual Build Progress.md creation is documented in **Step 0** above.

**CRITICAL:** Build Progress.md must be created in **Step 0** (before any build work) with the complete structure listing ALL pages from the YAML files.

**IMPORTANT:** The Build Progress.md file should list the COMPLETE structure (all pages from YAML), even if you're doing an initial build. This provides a full roadmap. For initial builds, only a subset will be marked as `[x]` when complete.

**Process:**
1. Read `02. Core Pages.yaml` - extract all core page URLs
2. Read `03. Supporting Pages.yaml` - extract all pillar, subtopic, and PAA post definitions
3. Create `SEO Strategy/Build Progress.md` with ALL pages listed upfront (all marked as `[ ]`)
4. Use exact file paths from the YAML files
5. **For Initial Build:** Only mark `[x]` for: all pillars, first subtopic per pillar, first PAA per subtopic
6. **For Full Build:** Mark `[x]` for all items as they are created and verified

**Example structure** (use actual paths from YAML files, not placeholders):

```markdown
# Build Progress

## Steps
- [ ] Step 1: Homepage + Infrastructure
- [ ] Step 2: Core Pages
- [ ] Step 3: SEO Content

## Core Pages (Full TSX)
- [ ] / (Homepage)
- [ ] /product
- [ ] /features
- [ ] /pricing
- [ ] /about
- [ ] /contact
- [ ] /faq
- [ ] /integrations
- [ ] /privacy
- [ ] /terms

## SEO Content (Template + Content)

### Templates
- [ ] PillarTemplate.tsx
- [ ] SubtopicTemplate.tsx
- [ ] PAATemplate.tsx
- [ ] content.ts
- [ ] site-config.ts
- [ ] Dynamic route
- [ ] Resources hub

### Supporting Content (Hierarchical Tree Structure)

#### Pillar - Auction Price Prediction
- [ ] content/Pillar - auction-price-prediction/auction-price-prediction.md
  - Cluster - Price Analysis Methods
    - [ ] content/Pillar - auction-price-prediction/Cluster - price-analysis-methods/price-analysis-methods.md
    - Blog
      - [ ] content/Pillar - auction-price-prediction/Cluster - price-analysis-methods/Blog/how-does-auction-price-prediction-work.md
      - [ ] content/Pillar - auction-price-prediction/Cluster - price-analysis-methods/Blog/what-are-the-best-price-analysis-methods-for-auction-items.md
  - Cluster - Comparable Sales Research
    - [ ] content/Pillar - auction-price-prediction/Cluster - comparable-sales-research/comparable-sales-research.md
    - Blog
      - [ ] content/Pillar - auction-price-prediction/Cluster - comparable-sales-research/Blog/how-do-i-find-comparable-sales-for-auction-items.md

#### Pillar - Bidding Strategies
- [ ] content/Pillar - bidding-strategies/bidding-strategies.md
  - Cluster - Timing and Sniping Techniques
    - [ ] content/Pillar - bidding-strategies/Cluster - timing-and-sniping-techniques/timing-and-sniping-techniques.md
    - Blog
      - [ ] content/Pillar - bidding-strategies/Cluster - timing-and-sniping-techniques/Blog/when-is-the-best-time-to-bid-in-an-auction.md
      - [ ] content/Pillar - bidding-strategies/Cluster - timing-and-sniping-techniques/Blog/what-is-auction-sniping-and-how-does-it-work.md
... (repeat for ALL pillars from 03. Supporting Pages.yaml, showing each pillar with its clusters and PAA posts nested underneath in hierarchical tree format)
```

**Indentation Guide for Hierarchical Structure:**
- `#### Pillar - {name}` - No indentation (level 4 heading)
- Pillar file: 2 spaces indentation
- `Cluster - {name}`: 2 spaces indentation  
- Cluster file: 4 spaces indentation
- `Blog` label: 4 spaces indentation
- PAA post files: 6 spaces indentation

This creates a clear visual tree showing: Pillar → Clusters → PAA Posts

**CRITICAL - Real-time Updates:** 
- Update Build Progress.md **immediately after creating each file**
- Do NOT wait until the end of a phase or step
- Mark items as `[x]` as soon as the file is saved and verified
- This provides real-time visibility into build progress
- For hierarchical content (pillars/clusters/PAA), update the specific item in its nested location

---

## Dependencies

**CRITICAL:** All required packages must be in `package.json`:

```json
{
  "dependencies": {
    "gray-matter": "^4.0.3",
    "next": "^14.0.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-markdown": "^10.1.0",
    "remark": "^15.0.1",
    "remark-gfm": "^4.0.1"
  },
  "devDependencies": {
    "@tailwindcss/postcss": "^4",
    "@types/node": "^20.0.0",
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0",
    "tailwindcss": "^4",
    "typescript": "^5.0.0"
  }
}
```

**Required Configuration Files:**
- `tsconfig.json` with `target: "ES2018"` (required for regex flags)
- `tailwind.config.ts` (Tailwind configuration)
- `postcss.config.mjs` (PostCSS configuration)
- `app/layout.tsx` (Next.js root layout requirement)
- `app/globals.css` (Global styles with Tailwind import)

---

## Common Build Errors & Prevention

### Error: "page.tsx doesn't have a root layout"
**Fix:** Create `app/layout.tsx` with root HTML structure. This is REQUIRED by Next.js and MUST be created in Step 1.

### Error: "This regular expression flag is only available when targeting 'es2018' or later"
**Fix:** Set `"target": "ES2018"` in `tsconfig.json`. Required for regex flags like `s` (dotAll) used in templates.

### Error: "Module not found: Can't resolve './content'"
**Fix:** 
- Check import paths in `sitemap-utils.ts` - should import from `'../components/templates/content'`

### Error: "Functions cannot be passed directly to Client Components"
**Fix:**
- **CRITICAL:** Navigation, Footer, Breadcrumbs, and StructuredData MUST be client components (add `'use client'` at the top of each file)
- Templates are client components and cannot receive server components as props
- Templates should import Navigation, Footer, Breadcrumbs, StructuredData directly (not as props)
- Dynamic route should NOT pass these components as props - only pass `content`, `childPages`, and optionally `siteConfig`

### Error: Resources pages not in sitemap
**Fix:** 
- Verify `contentDirectory` in `site-config.ts` is `"SEO Strategy/content"` (project root relative, NOT `"../SEO Strategy/content"`)
- Verify `content.ts` uses `getContentDirectory()` function (not simple `path.join`)
- The `getContentDirectory()` function searches for `package.json` to find project root (critical for Vercel builds)

### Error: Missing Tailwind styles
**Fix:** 
- Create `app/globals.css` with `@import "tailwindcss";`
- Create `tailwind.config.ts` and `postcss.config.mjs`
- Add `@tailwindcss/postcss` and `tailwindcss` to `devDependencies`

### Missing pages in navigation
**Fix:** 
- FAQ should be in main navigation (not just footer)
- All core pages must be accessible from nav or footer
- Verify all pages from `02. Core Pages.yaml` are linked

### Missing pages in sitemap
**Fix:**
- **For core pages:** Ensure ALL core pages from `02. Core Pages.yaml` are in the `corePages` array in `sitemap-utils.ts`
- **CRITICAL:** After creating any new core page, immediately update `sitemap-utils.ts` to add it to the `corePages` array
- Include `/sitemap` page in `corePages` array in `sitemap-utils.ts`
- Verify fallback sitemap in `sitemap.xml/route.ts` also includes `/sitemap`
- **For SEO content:** Test that `generateContentSitemapUrls()` returns all SEO pages (automatically scans content directory)
- Verify all pages appear in `/sitemap.xml` and `/sitemap` HTML viewer

## Summary

| Step | What | How | Output |
|------|------|-----|--------|
| 0 | Build Progress | Create complete structure | `SEO Strategy/Build Progress.md` with ALL pages listed |
| 1 | Homepage + infra | Full TSX + config files | `app/page.tsx` + components + `layout.tsx` + `tsconfig.json` + Tailwind config |
| 2 | Core pages | Full TSX | `app/{page}/page.tsx` |
| 3a | Templates | Copy + configure | `app/components/templates/` |
| 3b | Content | Markdown | `SEO Strategy/content/*.md` |

**Key principle:** Core pages are unique → full TSX. SEO content is repetitive → template + content separation.

**Critical requirements:**
- **Build Progress.md must be created FIRST (Step 0)** with complete structure listing ALL pages
- Root layout (`app/layout.tsx`) is REQUIRED
- TypeScript target must be ES2018+
- Content directory path must be project root relative
- All pages must be in sitemap and accessible via navigation
- Build Progress.md serves as the master checklist - all items should be `[x]` when build is complete

