# Sitemap Templates

This directory contains templates for implementing dynamic sitemaps in Next.js projects.

## Files

### `sitemap-utils.ts`
Sitemap generation utilities that:
- Define core pages configuration
- Scan content directory for SEO pages
- Generate complete sitemap URLs with priorities and change frequencies
- Export `generateSitemapUrls()` function

**Usage:**
1. Copy to `app/lib/sitemap-utils.ts`
2. Update `BASE_URL` with production domain from PRD
3. Update `corePages` array with all core pages from `02. Core Pages.yaml`

### `sitemap-xml-route.ts`
XML sitemap route handler that:
- Uses `generateSitemapUrls()` to get all URLs
- Returns valid XML sitemap format
- Includes proper headers for search engines
- Has fallback for build-time errors

**Usage:**
1. Copy to `app/sitemap.xml/route.ts`
2. No modifications needed (uses sitemap-utils automatically)

### `SitemapPage.tsx`
HTML sitemap viewer (client component) that:
- Fetches `/sitemap.xml` on mount
- Parses XML and organizes URLs into sections
- Displays in user-friendly table format
- Shows statistics (total pages, sections, pillars)

**Usage:**
1. Copy to `app/sitemap/page.tsx`
2. Update `navItems` and `footerItems` from `02. Core Pages.yaml`
3. Update `brandName` from PRD
4. Update core pages filter logic if needed

## Implementation Order

1. **Step 1 (Infrastructure):** Create `sitemap-utils.ts` and `sitemap.xml/route.ts`
2. **Step 1 (Infrastructure):** Create `sitemap/page.tsx` (HTML viewer)
3. **Step 2 (Core Pages):** Sitemap automatically includes new core pages
4. **Step 3 (SEO Content):** Sitemap automatically includes all SEO pages

## Routes

- `/sitemap.xml` — XML sitemap for search engines (route handler)
- `/sitemap` — HTML sitemap viewer for users (page component)

## Notes

- Do NOT create `public/sitemap.xml` — use the dynamic route handler instead
- The HTML viewer fetches from `/sitemap.xml`, so both must be implemented

## Updating the Sitemap

### Core Pages
**CRITICAL:** When adding new core pages, you MUST manually update `sitemap-utils.ts`:
1. Open `app/lib/sitemap-utils.ts`
2. Add the new page to the `corePages` array
3. Use appropriate priority and changefreq:
   - Homepage: priority 1.0, changefreq 'weekly'
   - Main pages (product, features, pricing): priority 0.9, changefreq 'monthly'
   - Standard pages (about, contact, faq): priority 0.8, changefreq 'monthly'
   - Legal pages (privacy, terms): priority 0.5, changefreq 'yearly'
   - Resources hub: priority 0.9, changefreq 'weekly'
4. Format: `{ loc: \`${BASE_URL}{url}\`, lastmod: CURRENT_DATE, changefreq: '...', priority: ... }`

### SEO Content Pages
SEO content pages (pillars, subtopics, PAA posts) are **automatically included** via `generateContentSitemapUrls()`. This function scans the content directory, so no manual updates are needed when adding SEO content.



