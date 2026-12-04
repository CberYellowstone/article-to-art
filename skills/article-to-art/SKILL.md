---
name: article-to-art
description: Turn articles, technical reports, research papers, and other source material into original conceptual editorial illustrations, article covers, research hero images, or coordinated illustration series. Extract the central meaning, develop distinct visual metaphors, select from ten mixed-media art directions, generate finished images with an available image tool, and review the results. Use when the user explicitly wants editorial illustration, conceptual visual storytelling, research-inspired art, or art direction for an article or document; not for ordinary prose, exact diagrams, data charts, UI mockups, or requests that only analyze an image.
---

# Article to Art

Translate what a source means into original editorial imagery. Work as an art director: make the concept, physical materials, composition, and visual hierarchy serve the source's message. Prefer specific visual relationships and tactile details over generic AI motifs. The artwork should be usable by a publication, blog, research site, or presentation.

## 1. Establish the deliverable

Honor explicit user instructions on count, dimensions, format, medium, style, typography, and delivery. An article cover or illustration request warrants image generation; a request to analyze a source, plan an article, or write a document alone does not. If it is genuinely unclear whether the user wants images or an editable diagram, resolve that question first.

Choose the production mode:

| Mode | Default output |
|---|---|
| Single article, cover, or standalone editorial illustration | Three separate finished images with distinct primary styles and metaphors; 16:9, no text |
| Explicit one-image or fixed-count request | Exactly the requested number, subject to actual tool limits |
| Article or presentation series, multiple placements, or bulk illustration | One finished image per requested placement; use a coherent art direction across the set. Offer alternatives only for key placements when requested or valuable within the authorized output scope |
| Art direction / prompt-only request | Distinct, production-ready concepts and prompts; do not generate images unless requested |
| Image generation unavailable | Provide production-ready prompts for the requested concepts and state the limitation |

For a single-article default set, develop three genuinely different ideas. Each image must stand alone; never use a triptych, comparison grid, or color swaps to satisfy the count. If a user requests more than ten distinct candidates, vary the composition, metaphor and media even when a primary category must recur. Use a 4:3, 3:2, 1:1, or 3:4 canvas when appropriate for the specified destination. Do not claim an exact resolution, format, or aspect ratio unless verified; preserve the requested crop or safe area where feasible.

## 2. Read and interpret the source

Read the supplied material or relevant complete sections before designing. For URLs and files, use available retrieval tools; never invent inaccessible contents. Determine the intended audience, the central thesis or research question, major findings, relevant facts and caveats, and the relationship that the reader should remember. Distinguish findings from hypotheses and metaphors from evidence. If a source cannot be fully accessed, use only the confirmed material and disclose the limitation outside the artwork.

For authored reports and articles, use living-document for coherent content and revision continuity and readable-ai-writing for natural Chinese prose when available. Consume the current accepted document, not an obsolete draft. Use domain-specific authoring skills for document/PPT layout and precise technical visuals; this skill supplies only requested conceptual artwork.

## 3. Develop concepts and choose visual directions

Identify one central relationship (boundary, uncertainty, convergence, hidden mechanism, control, fragility, signal/noise, tension, or other source-specific relation). Explore physical/material, structural/spatial, and symbolic/collage metaphors. Make prominent objects express a specific role. Select independent candidates by relevance, originality, legibility at thumbnail size, and feasibility, not by ease of generation alone.

Read [art-directions.md](references/art-directions.md) for the ten art directions A-J and the style selection map. Assign one primary direction to each candidate, optionally one secondary direction. For the default three-image set choose three different primaries, distinct central metaphors and spatial arrangements. A requested primary style takes precedence; vary the idea and composition within it if required. Avoid imitating a specific publication's recognizable artwork, brand assets, or artist's distinctive composition; use broad editorial design principles.

## 4. Design the image(s)

For each candidate specify a focal subject, meaningful object/material relationships, composition, negative space, lighting or graphic treatment, a restrained palette, surface details, crop, and any exclusions. Preserve differences between real photography, printed or hand-drawn marks, geometry, and physical materials. Aim for one dominant visual idea, two to four main colors when suitable, plausible physical texture, and good small-scale readability. Do not add ornamental pseudo-data, fake writing, random arrows, generic robots, holograms or glowing circuits unless source-specific and relevant. Text is absent by default; if explicitly requested, render only the supplied wording, verify it or typeset it separately when an editable document is required.

For detailed prompt construction, series consistency, composition and tool adaptation, read [production.md](references/production.md). Use reference images only when available and authorized; use them as aesthetic or compositional guidance rather than cloning existing art. Do not fabricate a photo, chart, historical record, experimental result, or provenance that a reader could mistake for evidence.

## 5. Generate and deliver

When the user requests images, use the environment's actual image-generation or image-editing capability. Follow its supported schema and limitations; supply each independent concept through the appropriate context or prompt mechanism. If multiple distinct outputs require separate calls, make those calls when supported. Never route through an unconfigured API, collect API keys, or install third-party software without authorization. Do not claim a result exists unless the tool has returned it. When the requested count, crop or format cannot be achieved, report what was produced and supply usable prompts for missing options if helpful.

For a series, maintain a shared visual system and plan image placements before generating; deliver each image as a separately usable asset. For editable slides/docs, compose actual text, charts, diagrams, and layout in the host authoring workflow rather than generating a flattened screenshot of the complete document. Follow the user's artifact format.

Review the returned visuals using [quality-review.md](references/quality-review.md): verify source relevance, clear focal point, requested crop, material/lighting credibility, accuracy, unwanted text, and meaningful set-level diversity. Revise targeted defects when editing is possible (normally up to two intentional rounds for a selected concept unless the user asks for more). Preserve the useful parts of a successful image. If inspection is unavailable, do not imply that visual QA was performed.

Present finished images as individual options or named placements, with concise style and metaphor labels when the host permits. Keep production notes separate from the final artifact. When the image tool presents the image directly and requires no additional text, follow that tool's interaction rules. Let the user choose a preferred candidate for refinement unless the deliverable calls for an already integrated set.

For regression examples and acceptance tests, see [evaluation.md](references/evaluation.md). These are evaluation fixtures, not measured results. See LICENSE and NOTICE.md for attribution.
