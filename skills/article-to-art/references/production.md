# Production and tool adaptation

## Concept planning

Identify the message in a short sentence before choosing imagery. For each candidate write a concept record internally: source relationship; visual metaphor; primary direction; optional secondary direction; main subject and materials; how objects interact; composition and focal point; palette/lighting; crop and intended placement; exclusions. The record guides generation and is not an extra document the user must review unless they request it.

For one article, compare independent ideas before generating. Do not collapse three options into a single winner. Each candidate should have a clear reason for its objects, spatial arrangement, and materials. For distinct ideas, prefer different physical mechanisms, compositional structures, and media rather than superficial palette changes.

## Prompt construction

For each finished image write an independent, concrete generation instruction when the tool accepts it. Describe the source theme and metaphor, then specify main objects, spatial relationships, medium, physical surface, graphic intervention if applicable, composition, palette, lighting, print details, crop, and negative constraints. Plain-language instructions are preferable to keyword stacks. Preserve source meaning when translating the prompt into another language. A prompt-only deliverable should be fully usable without the original article, without unnecessarily copying private source material.

Recommended pattern:

1. Purpose and canvas: standalone editorial illustration, intended ratio, desired placement.
2. Central visual idea: explain the specific source relationship and how the scene expresses it.
3. Scene: objects, their position/scale and interaction, main focal point, quiet areas.
4. Medium: one primary art direction, optional supporting treatment; physical texture and light.
5. Color: limited intentional palette, one accent when appropriate.
6. Exclusions: unrequested typography, logos, watermarks, pseudo-data, unrelated decorative symbols; no multi-panel sheet unless explicitly requested.

## Composition and visual system

Use one dominant visual relationship. Balance areas of material detail with calm negative space. Preserve media contrast: real photographed surfaces need not share the lighting or edge treatment of graphic elements; hard masks, seams, overlaps and misregistration can be purposeful. Keep graphic overlays visually economical. Select texture locally (paper fibers, ink bleed, grain, stone, metal, glass, fabric, scanned marks or cut edges) rather than adding uniform noise to simulate craft.

Optional reference colors: warm paper white #FAF9F5, charcoal #141413, terracotta #D97757, warm gray #E8E6DC, muted blue #6A9BCC, olive #788C5D. Treat these as optional starting points, not a prescribed brand palette. Consider cobalt and ochre, dark green and coral, fluorescent yellow and gray-violet, or black-and-white with an accent. Vary with the idea. Use two to four dominant colors when suitable.

Do not reserve a blank title zone unless typography is intended. If an image will appear behind real text or in a fixed slide frame, plan the safe area and crop before generation. Suggested ratios: 16:9 research cover or presentation hero, 4:3 magazine interior, 3:2 general article, 1:1 social image, 3:4 portrait poster; use user-specified ratios instead. Request the closest supported ratio and only claim the dimensions actually produced. If appropriate and authorized, use deterministic cropping/resizing and inspect the resulting crop; preserve key elements and do not stretch the art.

## Coordinated series and document integration

Create a shared series brief: audience, theme, recurring palette or color family, material vocabulary, lighting, graphic weight, margins, framing, and recurring motifs. Vary each image's central meaning and composition with the page or section. Use enough consistency to read as a series, without repeating the same object or visual metaphor across unrelated sections. Allocate one output per requested placement by default, with extra variants only when justified by the request. Select cover and hero imagery more carefully than incidental illustrations.

Work with document or presentation skills for layout and editable text. Use the current accepted text and fixed content constraints. Reserve real charts, architectural diagrams, flowcharts, code, maps and measured results for accurate tools or supplied references. A conceptual editorial image can supplement a technical diagram, but should not claim to be one. In a doc/PPT, place the illustration as a visual asset and leave native titles and data editable. If external rights or confidential source material matter, use only authorized assets and tools.

## Tool availability and delivery

ChatGPT: use native image generation/editing for explicit image outputs. Respect the actual tool's parameters and rendering behavior; do not print fake calls, force an unsupported prompt field, or claim you have inspected unseen outputs. For requested separate options use the supported multi-image facility or separate generations as appropriate. Do not request an image for ordinary prose or editable source-code deliverables. For revisions to an image, preserve intended unchanged components and apply only the requested alteration.

Codex or other agents: use an already configured image-capable tool when available; use its actual API or tool contract. Do not assume that installing this Skill installs an image model, credentials, an MCP server, or a network provider. When no image capability exists, give independent ready-to-run prompts with the expected crop and note the missing capability. Do not write, run or install a provider integration unless the user explicitly authorizes it. Never send confidential full documents to an external provider merely because it is configured.

When output files are accessible, use stable descriptive filenames for individual images and verify actual paths before linking them. For direct in-chat generation, honor the host's output rules. Do not claim that the skill can guarantee a particular resolution, transparency, exact typography, or number of simultaneous outputs on every host.
