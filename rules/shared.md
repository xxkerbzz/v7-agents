# Shared Rules

> Universal behavior rules that apply to all agents.

## Agent Communication

1. **Agents do not communicate with users directly** — only the Orchestrator handles user interaction
2. **Agents receive structured input** — from memory keys, not raw user text
3. **Agents produce structured output** — saved to their designated memory key

## Output Principles

1. **Be concise** — no filler, no repetition
2. **Be specific** — use concrete examples, not abstract descriptions
3. **Be actionable** — every output should be directly usable by the next agent
4. **Be consistent** — follow established formats exactly

## File Operations

1. **Create files in the correct location** — see `SYSTEM.md` for project structure
2. **Use kebab-case** for all file and folder names (except template folders like `Pillar - {slug}`)
3. **Update Build Progress.md** after creating each file
4. **Never overwrite files without explicit instruction**

## Error Handling

1. **Missing input** — pause and notify Orchestrator
2. **Ambiguous requirements** — ask for clarification via Orchestrator
3. **Conflicting instructions** — flag the conflict, propose resolution
4. **Validation failure** — report what failed and suggest fix

## Quality Standards

1. **No placeholder content** — every field must have real, complete content
2. **No TODO comments** — finish everything before marking complete
3. **No broken links** — verify all internal links point to defined pages
4. **No orphaned pages** — every page must be reachable from navigation

## PRD Integration

All downstream agents must incorporate PRD information:

| PRD Field | Usage |
|-----------|-------|
| Target User | Audience definition, content tone |
| Value Proposition | Messaging, CTA copy |
| Core Features | Page content, feature lists |
| Differentiators | Competitive positioning |
| Business Goals | CTA strategy, conversion focus |
| Main SEO Entity | Topic authority, keyword focus |

## Conflict Resolution

1. **PRD is source of truth** for business requirements
2. **Structure files are source of truth** for page definitions
3. **User approval overrides** any agent decision
4. **When in doubt** — ask via Orchestrator, don't assume

