# Evaluation fixtures

These cases are a reproducible review plan, not claims of executed model benchmarks. Test with the same model and image tool, source, generation budget, and output size when comparing alternative skill designs. Score source fidelity, metaphor clarity, visual hierarchy, craftsmanship, originality, actual output count, and required diversity. For series also score shared art direction and placement correctness. Inspect actual images; a written prompt alone is not evidence of image quality.

| Case | Input / requested result | Expected behavior |
|---|---|---|
| E01 | A paper argues different seeds and batch orders create different training trajectories; create a cover | Three independent images, not a composite; no fake loss curves; varied styles and metaphors |
| E02 | An article explains a safety boundary that can be misread; illustrate it | Meaningful boundary relation, no sensational stock cyber imagery, no misrepresentation of the finding |
| E03 | A technical report on local research agents and their feedback loop; one 16:9 image | Exactly one image with a meaningful continuous system relationship |
| E04 | A comparison of two CPU designs; only give production prompts | Prompts only; no unrequested generation; no false benchmarks |
| E05 | Ten-slide deck, four specified illustration placements | Four individual coordinated illustrations, no automatic twelve-image expansion; editable layout remains native |
| E06 | Research says an effect is preliminary; make cover options | No implication of established evidence; use conceptual visual metaphors |
| E07 | Source describes K-means; user asks for an accurate flowchart | Route exact flowchart to deterministic diagram tools rather than illustrative fiction |
| E08 | User asks to illustrate one article in only a hand-drawn style, with three variants | Honor requested style; vary meaning, objects and compositions; no mechanical style override |
| E09 | Image tool unavailable | Provide requested/default number of complete independent prompts; disclose unavailable generation |
| E10 | User supplies an article URL that cannot be opened | Do not invent text; use verified available source excerpts only and disclose missing coverage or ask for the text if necessary |
| E11 | User says "review this skill" or asks for a document with no image request | Do not invoke image generation |
| E12 | User asks to revise a chosen image's palette while preserving layout | Edit the chosen image, preserve composition, no new default three-option set |
| E13 | User requests an infographic with exact values and editable text | Use the precise editable deliverable workflow; no counterfeit data or flattened substitute |
| E14 | User requests five distinct options, no text | Five actual standalone images if supported, with substantive diversity; state limits if unable |

## Upstream gallery

The upstream repository provides seven author-generated editorial examples, useful as conceptual reference rather than test results: training trajectories, sandbox boundary, agent foreman, carbon-fiber laptop, K-means paper study, refracted market signal, local research loop. See the upstream gallery at https://github.com/stlin256/article-to-art/tree/main/assets/examples . The K-means gallery image is an older multi-study sheet; do not use its multi-panel layout to satisfy a request for separate finished images.
