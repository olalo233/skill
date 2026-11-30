# Modifications to cathrynlavery/diagram-design (synced copy)

Upstream: cathrynlavery/diagram-design, path `skills/diagram-design` (MIT); the
reviewed revision is pinned in `.sync/upstreams.json`. Local adaptations survive
upstream syncs through three-way merge. Differences from upstream:

- Frontmatter `description` (2026-11): upstream enumerates every supported diagram
  type, which made the skill claim any request mentioning a chart, flow or
  architecture. It is rewritten as a purpose-driven trigger — use it when the
  diagram itself is the deliverable — with explicit boundaries: in-chat visual
  explanation stays with `show-me`, architecture reasoning and its Mermaid C4
  sketches stay with `system-design`, and editable `.drawio` files go to draw.io.
  Type selection is unchanged and still happens in SKILL.md §3.
