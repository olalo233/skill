# Sources

This suite assembles upstream work. Local adaptations are explicit below; do not present them as upstream defaults. Machine-readable paths and current merge baselines live in `.sync/upstreams.json`.

## Workflow engine

### Open GSD

- Repository: `open-gsd/gsd-core`
- Reviewed revision: `590edec7a7008f41f6db783541418b5b3e8eb297`
- Role: quick and phase workflows, requirements, research, plans, worker waves, state, review, UAT, and shipping.
- Packaging: not copied. Install through the official GSD installer for runtime-specific assets.
- Same-conversation integration is a suite invocation convention, not a new upstream command or a guarantee that every runtime suppresses repeated questions. Preserve native setup and approval checks; test on the installed runtime.

## Bundled skills

### Matt Pocock skills

- Repository: `mattpocock/skills`
- Current merge baseline: `.sync/upstreams.json`.
- Copied skills (`grilling` and `prototype` are now used verbatim from the
  vendored mirror, so only adapted copies remain here):
- Added entry: `skills/productivity/grill-me/SKILL.md`.
  - Local adaptation: retain delegation to grilling; add a read-based invocation for runtimes without a Skill tool, a bounded decision scope, and same-parent-conversation GSD continuation only when explicitly requested. No scheduler or new state files.
- Added adaptation: `skills/productivity/wait-what/SKILL.md`.
  - Local changes: choose Chinese/English from the user's explicit request or conversation; bilingual only on request; replace the English-only ASD-STE100 instruction with natural clear language; preserve identifiers, uncertainty, and accepted scope; use existing context without requiring a new glossary; explanation does not authorize implementation.
- Host metadata: `agents/openai.yaml` for grill-me and wait-what disables implicit Codex invocation.
- Invocation frontmatter: `triggers: [user]` (Devin) and `disable-model-invocation: true` added to grill-me only. The vendored `grilling` keeps upstream's invocable policy on purpose: `grill-with-docs` calls it through the Skill tool.
- Vendored mirror: `skills/`, `README.md`, and `LICENSE` land at `vendor/matt/` under the same baseline (`vendor_paths` in `.sync/upstreams.json`; the weekly three-way merge consumes them too — vendor destinations are confined to `vendor/` — so the mirror tracks the same revision as the promoted skills).
- Name convergence: the former adapted `skills/grilling` and `skills/prototype` copies were removed; suites and `--skill` bare-name selectors now resolve those names to `vendor/matt/skills/productivity/grilling` and `vendor/matt/skills/engineering/prototype`.
- Local addition: `vendor/matt/skills/engineering/matt-flow/` is the olalo233/mattpocock-skills fork's `ask-me` flow map, renamed to avoid colliding with `skills/ask-me`. It is fork content, not upstream; the merge leaves it alone because it is absent from the upstream snapshot.
- License: MIT, preserved under `licenses/mattpocock-skills-MIT.txt` and `vendor/matt/LICENSE`.

### HumanLayer show-me

- Repository: `humanlayer/skills`
- Current merge baseline: `.sync/upstreams.json`.
- Copied path: `plugins/show-me/skills/show-me/`
- Local adaptation: system-following shared HTML appearance, sibling `html` dependency, and an original-vs-adapted appearance question for explicit recreations. Preserve automatic discovery rather than adopting upstream's newer manual-only policy.
- License: MIT, preserved under `licenses/humanlayer-skills-MIT.txt`.

### Ponytail review

- Repository: `DietrichGebert/ponytail`
- Current merge baseline: `.sync/upstreams.json`.
- Copied path: `skills/ponytail-review/`
- Local adaptation: retain the narrow over-engineering review. The reviewed upstream update broadened it into a general correctness/security/performance review; that scope expansion is intentionally not adopted. Future updates merge against the reviewed baseline while preserving this local policy.
- License: MIT, preserved under `licenses/ponytail-MIT.txt`.

Only the narrow review skill is bundled. The always-on Ponytail skill is not included. In this suite the review is optional; deleting lines is not a delivery metric.

### Cursor pstack

- Repository: `cursor/plugins`; path: `pstack/` (whole directory, not split: it depends on sibling paths, subagents, and automations).
- Recorded revision: `2eaf46574b25cdf7ef8c849837099b866b7438ce` in `.sync/upstreams.json` (`vendor_seeded: true`); vendored whole at `vendor/pstack/` and indexed as one suite — on Cursor prefer the native plugin, elsewhere the text reads with degraded features.
- License file seeded into `licenses/cursor-plugins-pstack-MIT.txt` from the local 246bc508 plugin cache; assumed unchanged at 2eaf4657 — **unverified**.

### Impeccable

- Repository: `pbakaus/impeccable`; upstream path `.agents/skills/impeccable`.
- Vendored verbatim at `vendor/impeccable/` (LICENSE and NOTICE.md kept; local-changes ledger at `vendor/impeccable/MODIFICATIONS.md` per Apache-2.0).
- Adapted copy synced to `skills/impeccable/` (`paths` in `.sync/upstreams.json`; three-way merge preserves the adaptation): manual trigger only, no `scripts/` detector CLI or live-browser helpers (optional extra), `live`/`generate`/Pin-Unpin/Hooks/Doctor dropped, `critique` compares against a Kimi export item by item when one exists.
- License: Apache-2.0, preserved in `licenses/impeccable-Apache-2.0.txt` and `vendor/impeccable/LICENSE`.

### Addy Osmani agent-skills

- Repository: `addyosmani/agent-skills`; only `skills/api-and-interface-design` is taken.
- Vendored verbatim at `vendor/addy/`; adapted copy synced to `skills/api-and-interface-design/`: description notes the boundary with `codebase-design`, and the pointer to the sibling `deprecation-and-migration` skill is inlined since the rest of the Addy collection is not vendored.
- License: MIT, preserved in `licenses/addyosmani-agent-skills-MIT.txt` and `vendor/addy/LICENSE`.

### Proyecto 26 system-design-skills

- Repository: `proyecto26/system-design-skills`; five skills vendored verbatim at `vendor/system-design/` as reference material.
- `skills/system-design/` is a local rewrite (reasoning loop, C4-in-Mermaid diagrams, estimation and diagramming references one layer deep), credited to the MIT source inside the file; it sits in `local_skills`, not in a sync path.
- License: MIT, preserved in `licenses/proyecto26-system-design-skills-MIT.txt` and `vendor/system-design/LICENSE`.

### BMAD-METHOD

- Origin reference: `bmad-code-org/BMAD-METHOD` (`skills/bmad-ux` at `a867e1604b365d48ea03cbd109da1066ba0c84bc` and external-tool handoff ideas from `skills/method/bmad-agent-ux-designer` at `2d4b685ca8aa79c9d660beddca9f018d74ebe9c7`).
- Status: **decoupled (`local_skills`)** — no longer tracked for upstream auto-sync, and `vendor/bmad/` has been removed since upstream migrated `bmad-ux` into a framework-bound agent (`_bmad/scripts/`). `skills/ux-spec` is maintained locally.
- License: MIT, preserved in `licenses/bmad-method-MIT.txt` and `skills/ux-spec/LICENSE`.

### Google Chrome Modern Web Guidance

- Repository: `GoogleChrome/modern-web-guidance`; upstream path `skills/modern-web-guidance`.
- Synced verbatim to `skills/modern-web-guidance/` (`paths` in `.sync/upstreams.json`), including all bundled `guides/` and upstream's original model-invocable `description`.
- License: Apache-2.0 for code and CC-BY-4.0 for `guides/` documentation (with MDN/W3C/WHATWG/IETF attribution), preserved in `licenses/modern-web-guidance-Apache-2.0.txt`, `skills/modern-web-guidance/LICENSE`, and `skills/modern-web-guidance/NOTICE.md`.

### Vercel UI SDK

- Repository: `vercel-labs/ui`; upstream path `packages/core/skills/ui-sdk`.
- Synced verbatim to `skills/ui-sdk/` (`paths` in `.sync/upstreams.json`), keeping upstream's `SKILL.md` and `references/` unchanged.
- License: Apache-2.0, preserved in `licenses/vercel-ui-Apache-2.0.txt` and `skills/ui-sdk/LICENSE`.

### Cathryn Lavery Diagram Design

- Repository: `cathrynlavery/diagram-design`; upstream path `skills/diagram-design`.
- Synced to `skills/diagram-design/` (`paths` in `.sync/upstreams.json`), keeping upstream's `references/`, `scripts/`, `assets/`, and default model-invocable policy. One local adaptation: the frontmatter `description` is rewritten from a list of 52 diagram types into a purpose-driven trigger (the diagram itself is the deliverable) with boundaries against `show-me`, `system-design` and draw.io; see `skills/diagram-design/MODIFICATIONS.md`. Three-way sync preserves it. Included in `design` suite (`suites/design.json`).
- License: MIT, preserved in `licenses/cathrynlavery-diagram-design-MIT.txt` and `skills/diagram-design/LICENSE`.

## Base suite and invocation policy

- `skills/ask-me/` is a local skill: index router that recommends, then waits. User-invoked only.
- User-invoked skills carry all three configs: `disable-model-invocation: true` (Claude Code frontmatter, also read by Cursor per the shared skills spec — **unverified for Cursor**), `triggers: [user]` (Devin, per CLI docs), and `agents/openai.yaml` `policy.allow_implicit_invocation: false` (Codex). Applied to `ask-me`, `wait-what`, `grill-me`, and the manual design/ui-kit members `ux-spec`, `system-design`, `impeccable`.
- `html` and `show-me` stay model-invocable; descriptions rewritten as passive conditional sentences (`Use when the user asks for …`). `html` gained an explicit `agents/openai.yaml` with `allow_implicit_invocation: true`.
- `wait-what` merged the divergent `~/.agents/skills` variant: consult `CONTEXT.md`/`CONTEXT-MAP.md` when present, and rephrase rather than repeat verbatim. The older `~/.claude` STE100 variant contributed nothing new.
- `INDEX.md` and `index.json` are generated by `scripts/build_index.py` from `skills/` and `vendor/`; suite membership, dependencies, and per-directory retired lists live in `.sync/index-source.json`. `scripts/install-base` installs the base suite from a pinned clean clone (`--source`, required `--ref`; dry-run by default). All changes — retired entries, replaced installs, root index files — are recorded in one manifest inside a single backup directory before apply, a failure restores from it, and `--rollback <backup-dir>` replays the restore. Retirement runs only for user-level installs; `--project` copies and never moves anything.

## Installation references

- `vercel-labs/skills`: standard Git/SSH/local-directory installation, selected skills and runtimes, and updates. It installs skill folders, not this repository's root AGENTS.md.
- `RealZST/HarnessKit`: native Git/local skill import, project deployment, and portable `.hk-kit.zip` export/import. Use its actual UI and schema rather than inventing an import manifest.
- OpenAI Codex skill documentation: `agents/openai.yaml` / `policy.allow_implicit_invocation`, progressive disclosure, and repository-scoped discovery.

## Evaluated but not bundled

- `warpdotdev/common-skills` `skill-doctor`: external maintenance after real transcripts exist.
- `mattpocock/skills` `retro`: maintenance, not a delivery stage.
- `cursor/plugins` `unslop`: prose/presentation work, not essential to coding.
- `yizhiyanhua-ai/fireworks-open-eli5`: too heavy as a default alignment step.
- `anthropics/claude-plugins-community` `eli5`: removed from the base suite (2026-11); its big-picture HTML explainer duplicated `show-me`. Listed in `retired` so `install-base` backs up and removes earlier user-level copies.
- `inkboard/system-atlas`: not needed for ordinary implementation.
- `openai/skills` `define-goal`: tied to a goal runtime not assumed here.
- `to-spec`, `to-tickets`, `implement`, and another `code-review` workflow: duplicate GSD ownership.
- `grill-with-docs` / `domain-modeling`: specialist candidates, not a mandatory second documentation system.
- Legacy Engineering Core and external-worker controllers remain historical branches, not default dependencies.

## Update rule

Review upstream diffs, preserve licenses, record local changes, and test a real bounded GSD phase before adopting an update broadly. Mainline promotion and structural checks are not evidence of successful execution in every Agent or in the user's HarnessKit installation.

## HTML and explanations

### mathbullet HTML

- Origin reference: `mathbullet/skills`; path: `plugins/html/skills/html/` (last reviewed at `3b039715d24b401eb3495dd4154ce9b6f39b3c68`).
- Status: **decoupled (`local_skills`)** — no longer tracked for upstream auto-sync. Retained as a locally maintained skill with original MIT attribution.
- Local changes: English instructions with Chinese reading examples, system-following light/dark assets, redesigned typography/components, optional Canvas theme bridge, and portable asset reuse.
- License: MIT, preserved in `licenses/mathbullet-skills-MIT.txt` and `skills/html/LICENSE`.
- The optional PDF helper currently targets macOS Chrome; ordinary HTML is browser-based and has no build requirement.

Original repository maintenance code and original additions are MIT licensed. Bundled third-party materials retain their respective licenses and notices.
