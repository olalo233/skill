<!-- Modified from pbakaus/impeccable (Apache-2.0) for this repository; see MODIFICATIONS.md. -->

# New visual work: the comp-led build

The comp-led branch of [new-work.md](new-work.md) step 6. Both paths and step 7 of new-work.md still apply.

### Comp-led: the comp is a measured contract

When an approved comp exists, it is a spatial contract, not a mood board: only the user can downgrade its authority, in explicit words. Track the phase checklist in `.impeccable/build/state.json` (recording the direction, approved comp path, entry artifact, and each phase's exit status) and do not write code for a later phase while an earlier phase is open:

0. **comps.** The comp round from [visualize.md](visualize.md): three compositional comps of the requested surface at its own viewport under `.impeccable/mocks/`, each with a `.prompt.txt` or `.json` sidecar, put in front of the user; mark the chosen one `"approved": true`. Skip this phase when a surface round already locked a comp.
1. **spec.** Author the region map per [region-map.md](region-map.md) (kind `plate` / `image` / `texture` for painted material; `text` / `control` / `chrome` for code-drawn elements; every region with normalized bounding box, sampled palette, and `note`). Record typography measurements (cap height, weight, width class, chosen self-hosted face) in the spec. Split regions by what varies independently; anything drawn past an icon's budget (<64px) is a plate, not an inline SVG. Anything not in the spec does not exist on the page.
2. **plates.** Produce every raster region at asset resolution (at least 1.5x the region's size, UI text removed, transparent PNG for isolated cutouts and opaque for full-frame photos/textures) using the harness-native image tool or user-provided imagery, recording each prompt in a `<file>.prompt.txt` sidecar or `.impeccable/provenance.md`. A crop of the comp is a reference, never a shipping pixel. Present the plates and code-vs-plate plan in [component-review.md](component-review.md) before writing page code.
3. **hero.** Build only the first viewport first, at the comp's own dimensions with the comp's words verbatim, self-hosted fonts, and every plate placed at its spec box before laying semantic text/controls over them. Capture `.impeccable/review/hero-repro.png` and perform a manual region-by-region fidelity pass recorded in `.impeccable/review/diff/hero/report.md` (checking presence, proportions, cap height, ink color, and absence of invented chrome). After three failed iterations, present the first-viewport review from [component-review.md](component-review.md).
4. **sections.** Build the rest of the surface inside the spec's system: the same corner language, line weights, and palette, and nothing the comp never shows.
5. **motion.** The signature interaction, reveals, and motion, orchestrated once rather than scattered.
6. **responsive.** Verify desktop (1440 wide, full page) and mobile (390 wide) captures under `.impeccable/review/desktop.png` and `.impeccable/review/mobile.png`, ensuring nothing in the first viewport is displaced at common desktop widths (1280–1600).
