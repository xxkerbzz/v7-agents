# System Flowchart

## High-Level Pipeline

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              USER INPUT                                      │
│                     (URL or Idea Description)                                │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ORCHESTRATOR                                         │
│                   Manages workflow and user interaction                      │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
              ┌─────────┐     ┌─────────┐     ┌─────────┐
              │   PRD   │ ──▶ │STRUCTURE│ ──▶ │ BUILDER │
              │  Agent  │     │  Agent  │     │  Agent  │
              └─────────┘     └─────────┘     └─────────┘
                    │               │               │
                    ▼               ▼               ▼
            project-doc.md    YAML files      TSX + Content
```

## Agent Pipeline Detail

```
┌────────────────────────────────────────────────────────────────────────────┐
│                              PRD AGENT                                      │
│                                                                            │
│  Input: User idea/URL                                                      │
│  Output: project-document.md                                               │
│                                                                            │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │ 1. Analyze input (URL fetch or parse text)                           │  │
│  │ 2. Research business model, target market, competitive landscape     │  │
│  │ 3. Generate PRD with 10 sections                                     │  │
│  │ 4. Save to Project Files/project-document.md                         │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                                                            │
│  [User Approval Required]                                                  │
└────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                           STRUCTURE AGENT                                   │
│                                                                            │
│  Input: PRD                                                                │
│  Output: SEO Strategy/ folder                                              │
│                                                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Task 1: Topical Map                                                 │   │
│  │   → 01. Topical Map.md                                              │   │
│  │   [User Approval]                                                   │   │
│  ├─────────────────────────────────────────────────────────────────────┤   │
│  │ Task 2: Core Pages YAML                                             │   │
│  │   → 02. Core Pages.yaml                                             │   │
│  │   [User Approval]                                                   │   │
│  ├─────────────────────────────────────────────────────────────────────┤   │
│  │ Task 3: Supporting Pages YAML                                       │   │
│  │   → 03. Supporting Pages.yaml                                       │   │
│  │   [User Approval]                                                   │   │
│  ├─────────────────────────────────────────────────────────────────────┤   │
│  │ Task 4: Review & Finalize                                           │   │
│  │   → Cross-reference validation                                      │   │
│  │   [User Approval]                                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                            BUILDER AGENT                                    │
│                                                                            │
│  Input: PRD + Structure files                                              │
│  Output: Next.js project in root folder                                    │
│                                                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Step 1: Homepage + Infrastructure                                   │   │
│  │   → app/page.tsx, components/*, robots.txt, sitemap.xml            │   │
│  │   [User Approval]                                                   │   │
│  ├─────────────────────────────────────────────────────────────────────┤   │
│  │ Step 2: Core Pages                                                  │   │
│  │   → app/about/page.tsx, app/contact/page.tsx, etc.                 │   │
│  │   [User Approval]                                                   │   │
│  ├─────────────────────────────────────────────────────────────────────┤   │
│  │ Step 3a: Templates                                                  │   │
│  │   → Copy from templates/components/                                 │   │
│  │   → Configure site-config.ts                                        │   │
│  │   → Create dynamic route                                            │   │
│  │   [User Approval]                                                   │   │
│  ├─────────────────────────────────────────────────────────────────────┤   │
│  │ Step 3b: Content                                                    │   │
│  │   → Generate markdown content files                                 │   │
│  │   → Update sitemap.xml                                              │   │
│  │   [User Approval]                                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────────┘
```

## Content Hierarchy

```
/resources (Hub)
│
├── /resources/{pillar}                    ← PILLAR (3,000+ words)
│   └── /resources/{pillar}/{subtopic}     ← SUBTOPIC (2,000+ words)
│       └── /resources/.../{ question}      ← PAA POST (1,200 words)
```

## File Structure

```
project-folder/
│
├── Project Files/
│   └── project-document.md              ← PRD Agent
│
├── SEO Strategy/
│   ├── 01. Topical Map.md               ← Structure Agent Task 1
│   ├── 02. Core Pages.yaml              ← Structure Agent Task 2
│   ├── 03. Supporting Pages.yaml        ← Structure Agent Task 3
│   ├── Build Progress.md                ← Builder Agent tracking
│   └── content/                         ← Builder Agent Step 3b
│       └── Pillar - {slug}/
│           ├── {slug}.md
│           └── Cluster - {subtopic}/
│               ├── {subtopic}.md
│               └── Blog/
│                   └── {post}.md
│
├── app/                                 ← Builder Agent output (root level)
│   ├── page.tsx                         ← Step 1
│   ├── about/page.tsx                   ← Step 2
│   ├── contact/page.tsx
│   ├── resources/
│   │   ├── page.tsx                     ← Step 3a
│   │   └── [...slug]/page.tsx
│   └── components/
│       ├── Navigation.tsx               ← Step 1
│       ├── Footer.tsx
│       └── templates/                   ← Step 3a
└── public/
    ├── robots.txt
    └── sitemap.xml
```

## Memory Flow

```
memory["idea"]     ──▶  PRD Agent      ──▶  memory["prd"]
memory["prd"]      ──▶  Structure Agent ──▶  memory["seo"]
memory["prd"]      ┐
memory["seo"]      ┴──▶  Builder Agent  ──▶  memory["site_files"]
```

## Build Progress Tracking

```
After EACH file:

┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ Create File │ ──▶ │ Save File   │ ──▶ │ Update      │
│             │     │             │     │ Progress.md │
└─────────────┘     └─────────────┘     └─────────────┘
                                              │
                                              ▼
                                        Mark [x] done
```

