---
name: gen-box-skill
description: Generate one or many complete product asset sets for DIY cardboard, paper, corrugated board, carton, packaging, box, desktop organizer, storage, shelf, tray, display stand, craft template, or laser/CNC cut-plan products. Use when Codex must turn a product name, product request, reference infographic, or a prompt such as "gen 10 products related to this theme" into buildable product architectures and separate image files such as 3d.png, kichthuoc.png, banvekythuat.png, latcat.png, huongdan.png, gioithieu.png, plus blueprint.md as the locked product source of truth, cnc.md as the CNC cutting handoff document, and detail.md with prompts, outputs, and validation checklist.
---

# Gen Box Skill

## Objective

Create a complete product image package from a user request, not a single combined infographic. Split each product concept into six standalone images and three Markdown files. Codex is responsible for analyzing the product and choosing a practical, buildable cardboard architecture when the user gives only a product name or a broad theme. All six images must depict the same locked product, from `gioithieu.png` through `huongdan.png`.

Single-product output contract:

```text
<product-folder>/
  blueprint.md
  cnc.md
  gioithieu.png
  3d.png
  kichthuoc.png
  banvekythuat.png
  latcat.png
  huongdan.png
  detail.md
```

Batch output contract:

```text
<theme-folder>/
  product-index.md
  01-<product-folder>/
    blueprint.md
    cnc.md
    gioithieu.png
    3d.png
    kichthuoc.png
    banvekythuat.png
    latcat.png
    huongdan.png
    detail.md
  02-<product-folder>/
    ...
```

Use the exact filenames above unless the user provides a different naming scheme. Derive folder names from the product or theme name by normalizing to lowercase ASCII, replacing spaces with hyphens, and removing unsafe path characters. If the user explicitly provides an output folder name, use it exactly.

## Input Modes

### Single Product

Use when the user names one product, for example "ke tu de ban carton" or "hop dung my pham bang bia cung".

Required behavior:
- Infer the best cardboard product architecture from the name and use case.
- Choose practical dimensions if the user did not provide them.
- Create one product folder with `blueprint.md`, `cnc.md`, the six required images, and `detail.md`.

### Theme Or Batch Products

Use when the user asks for multiple products related to a theme, for example "gen 10 san pham lien quan den goc hoc tap" or "tao 10 mau hop qua bang carton".

Required behavior:
- Generate the requested count; default to 10 products when the user says "gen 10" or gives no count for a batch request.
- Pick products that are distinct, useful, and realistic to fabricate from cardboard.
- Prefer varied architectures, not ten superficial style variants of the same box.
- Create `<theme-folder>/product-index.md` summarizing all products.
- Create one subfolder per product, each with `blueprint.md`, `cnc.md`, the six required images, and `detail.md`, unless the user explicitly asks only for ideas.

## Workflow

1. Parse the user's product request.
   - Identify product name, material, use case, dimensions, compartments, visible text language, style, aspect ratio, and required outputs.
   - Detect whether the request is a single product or a batch/theme request.
   - Treat any attached sample infographic as layout/style reference, not as something to crop, unless the user explicitly asks for cropping.
   - Default language for visible image text to Vietnamese with correct diacritics when the request is in Vietnamese.

2. Design the buildable architecture before generating images.
   - Define the structural system: one-piece foldable body, multi-part interlocking panels, drawer sleeve, tray insert, slot-and-tab frame, glue-flap box, or reinforced laminated panels.
   - Define material thickness and assembly tolerances. Default to 2-3 mm corrugated cardboard for sturdy desk/storage products, or 1-1.5 mm kraft/cardstock for small light-duty products.
   - Size slots to material thickness plus clearance, usually thickness + 0.2-0.5 mm.
   - Include tabs, slots, fold lines, glue flaps, locks, sleeves, back stops, and reinforcement where needed.
   - Avoid impossible construction: floating shelves, closed compartments with no assembly path, drawers with no clearance, load-bearing walls without support, tiny tabs that will tear, or parts that require bending through solid panels.
   - Lock a canonical blueprint before image generation: overall silhouette, number of legs/walls, number of drawers/shelves/compartments, part labels, visible slots, visible tabs, reinforcement count, dimensions, and assembly order.

3. Write `blueprint.md` before any image generation.
   - Treat `blueprint.md` as the source of truth for the product.
   - Record every product decision that affects the images: exact dimensions, material thickness, silhouette, parts, support count, compartment count, tabs, slots, fold lines, assembly order, visible product details, and non-negotiable consistency anchors.
   - Do not generate images until `blueprint.md` is complete.
   - If the user did not give exact dimensions, choose plausible dimensions and mark them as assumed.

4. Write `cnc.md` from `blueprint.md` before image generation.
   - Treat `cnc.md` as the production handoff for a CNC/laser cutting shop.
   - Include material, thickness, sheet size assumptions, unit system, kerf/tolerance, part list, cut/fold/score/engrave operations, tab-slot dimensions, quantities, quality checks, assembly notes, and open assumptions.
   - Keep `cnc.md` text precise enough for a shop to redraw vectors/CAD files without guessing the product architecture.
   - Do not let `cnc.md` contradict `blueprint.md`; update `blueprint.md` first if a structural correction is needed.

5. Write `detail.md` before or alongside image generation.
   - Summarize the product and reference `blueprint.md`.
   - Reference `cnc.md` for production handoff details.
   - Include benefits, output filenames, image prompts, validation matrix, and validation notes.
   - Do not duplicate long structural details when they already live in `blueprint.md` or `cnc.md`; keep `detail.md` focused on execution and audit.

6. Run validation round 1 before generating images.
   - Compare the six image prompts against `blueprint.md` and `cnc.md`.
   - Every prompt must repeat the same product anchors: dimensions, silhouette, part count, support count, compartment count, tab/slot placement, and assembly logic.
   - Do not allow vague prompt phrases such as "small product thumbnail" unless they also restate the exact canonical product geometry.
   - Do not proceed if `gioithieu.png`, `3d.png`, `kichthuoc.png`, `banvekythuat.png`, `latcat.png`, and `huongdan.png` describe different product details.

7. Generate six separate images.
   - Each image must stand alone and avoid combining multiple sections into one poster.
   - Keep a consistent product design, color, material grain, compartment count, and dimensions across all six images.
   - Use clean ecommerce/infographic composition: white or very light background, crisp shadows, readable typography, no unrelated props.
   - Prefer generating `3d.png` first as the visual anchor. Use that render as the reference for the product thumbnail in `gioithieu.png` and the final product view in `huongdan.png` when the tool supports image references. If no reference flow is available, repeat the canonical blueprint verbatim in those prompts.
   - Generate `banvekythuat.png` from `cnc.md`, not from the marketing/intro prompts.

8. Save outputs in the product folder.
   - Use PNG for all images.
   - Do not overwrite an existing product folder without checking whether the new request is an intentional revision.
   - If a generated image is unsatisfactory, regenerate only that file and update `detail.md`.

9. Run validation round 2 after generating images.
   - Confirm all six PNG files exist.
   - Confirm filenames match the output contract.
   - Confirm `blueprint.md` describes the same product shown in the images.
   - Confirm `cnc.md` matches `blueprint.md`, `latcat.png`, and `banvekythuat.png`.
   - Confirm `detail.md` references the same product and has current prompts/validation notes.
   - Compare each image against `blueprint.md`, not only against the prompt for that image.
   - Check these consistency anchors across all images: silhouette, part labels, support count, compartment count, drawer/shelf count, visible slots, visible tabs, material color, dimensions, and assembly sequence.
   - Mark any mismatching file as failed in `detail.md`, regenerate that file, then run validation round 2 again.
   - Confirm the product can be assembled from the cut plan and assembly steps.
   - Inspect visible text for spelling, broken characters, and layout overflow.
   - Confirm `banvekythuat.png` contains production-oriented dimensions and tolerances, not only a marketing overview.
   - Confirm no single PNG is a collage of all six required outputs.

10. Run manufacturing consistency review before marking the package complete.
   - Trace every visible structural element in `3d.png` back to a part in `blueprint.md`, `cnc.md`, `banvekythuat.png`, and `latcat.png`.
   - Verify every part needed for assembly has complete cut dimensions, quantity, material thickness, operation type, slots/tabs, and tolerances.
   - Verify every slot has a matching tab and every tab has a matching slot, with compatible dimensions and clearance.
   - Verify fold/score lines are present for every folded part and the fold direction/sequence is clear enough to assemble.
   - Verify `huongdan.png` assembles only the parts present in `latcat.png`/`cnc.md` and reaches the same final product shown in `3d.png`.
   - Do not mark validation as passed if the CNC shop would need to guess any structural dimension, part count, slot/tab location, fold line, or assembly order.
   - If a mismatch is found, update `blueprint.md` first, then update `cnc.md`, then regenerate any affected image.

## Product Selection For Batch Requests

When generating products from a theme, choose concepts using these criteria:

- Feasible from cardboard sheets with folds, slots, tabs, glue, or simple lamination.
- Useful for the target theme and visually understandable in six images.
- Different structural types across the set, such as drawer organizer, open tray, tiered shelf, hanging holder, foldable stand, modular box, insert divider, display rack, file sorter, cable manager, or gift/package form.
- Reasonable part count for DIY assembly: usually 3-12 parts, unless the user asks for advanced complexity.
- Clear differentiator for each product: use case, shape, compartment layout, portability, modularity, display angle, or storage target.

`product-index.md` must include:

```markdown
# <Theme> Product Set

## Selection Criteria
- Theme:
- Count:
- Material baseline:
- Design goal:

## Products
| # | Folder | Product | Use Case | Architecture | Assumed Size |
|---|---|---|---|---|---|
| 01 | 01-... | ... | ... | ... | ... |
```

## Buildability Rules

- Prefer simple planar parts that can be cut from flat sheets.
- Every vertical panel needs a connection method: fold spine, slots, tabs, glue flap, or interlocking notch.
- Every drawer needs an outer sleeve, side clearance, pull notch, and stop or back panel.
- Every shelf needs side supports or tabbed walls; wide shelves need reinforcement folds or double layers.
- Every foldable one-piece design must show connected panels in `latcat.png`; every multi-part design must label separate parts.
- Keep fold lines dashed and cut lines solid in `latcat.png`.
- Use mirrored tabs and matching slots where panels interlock.
- Prefer rounded or notched pull openings that are wide enough to cut by hand.
- State assumptions clearly when real fabrication would require a prototype.

## CNC Production Rules

- Treat `blueprint.md` as the design source, `cnc.md` as the production source, and `banvekythuat.png`/`latcat.png` as visual production references.
- Every structural part must have: part ID, name, quantity, flat size, finished size if different, material thickness, cut/fold/score operations, and connection notes.
- Every slot and tab must have: joint name, slot width, slot length, tab width, tab depth, clearance, quantity, and matching part IDs.
- Every panel that folds into a box or support must show fold lines, glue/flap/lock areas, and final folded dimensions.
- Every repeated part must state whether it is identical, mirrored, or unique.
- Dimensions must be in millimeters unless the user requests another unit.
- If exact CAD/CNC vectors are not produced, `cnc.md` must clearly state that the shop should redraw vectors from the listed dimensions and prototype-test fit.
- A package is not complete for production if any visible part in `3d.png` is missing from `cnc.md`, `banvekythuat.png`, or `latcat.png`.

## Consistency Rules

- Treat `blueprint.md` as the source of truth for all images.
- Treat `cnc.md` as the source of truth for manufacturing dimensions after it has been derived from `blueprint.md`.
- `gioithieu.png` may simplify the scene, but its product thumbnail must still match the same silhouette, supports, compartments, and visible tab/slot layout as `3d.png`.
- `3d.png` must match the dimensions and part structure in `kichthuoc.png`.
- `banvekythuat.png` must match `cnc.md` exactly for part IDs, quantities, dimensions, material thickness, slot width, tab dimensions, fold/score lines, and tolerance notes.
- `latcat.png` must contain every structural part visible in `3d.png` and `kichthuoc.png`; it must not invent a different construction.
- `huongdan.png` must assemble the exact parts shown in `latcat.png` into the exact product shown in `3d.png`.
- Do not accept a set when one image shows a different number of shelves, drawers, legs, ribs, compartments, tabs, side walls, or support panels.
- Do not accept a set when the CNC files imply a product that would assemble differently from `3d.png`.
- If one image is visually better but structurally inconsistent, regenerate it. Do not adjust `detail.md` after the fact to justify a mismatch unless the user asks to redesign the whole product.

## Six Required Images

### 1. `gioithieu.png`

Purpose: product title and main selling points.

Content:
- Product name as the main heading.
- Three to five concise benefits.
- Simple check icons or clean bullet markers.
- Optional small product thumbnail only if it does not crowd the text.

Prompt guidance:
- Ask for a clean product introduction card, not a full infographic poster.
- Keep large, readable text and generous spacing.
- Avoid dimensions, cut plans, and assembly steps in this image.

### 2. `3d.png`

Purpose: realistic 3D product render.

Content:
- Main product in three-quarter front view.
- Open compartments, drawers, slots, tabs, folds, or connectors visible when relevant.
- Optional scale props such as pens, scissors, ruler, notebooks, or stationery for desk organizers.

Prompt guidance:
- Make this the hero render.
- Use consistent cardboard/carton material: kraft paper brown, corrugated edges, subtle paper fibers, fold lines, slot details.
- Avoid adding text unless the user specifically wants labels.

### 3. `kichthuoc.png`

Purpose: technical dimension drawing.

Content:
- Front, side, top, or exploded technical views as needed.
- Dimension arrows and labels.
- Width, depth, height, compartment sizes, drawer sizes, and slot spacing.

Prompt guidance:
- Use black technical line art on white background with minimal tan fills.
- Keep labels readable and consistent with `detail.md`.
- Do not show decorative product marketing copy here.

### 4. `banvekythuat.png`

Purpose: production technical drawing image for CNC/laser cutting handoff.

Content:
- Part-level technical drawing with dimensions for every cut part.
- Material thickness, slot width, tab dimensions, kerf/tolerance, fold/score line rules, and quantity per part.
- Compact title block containing product name, unit, scale note, material, thickness, and revision.
- Part table matching `cnc.md` and `blueprint.md`.

Prompt guidance:
- Build this image from `cnc.md`; do not improvise new dimensions.
- Use clean engineering drawing style: white background, black lines, tan part fills optional, readable labels.
- Prefer orthographic part diagrams and tables over decorative 3D views.
- Do not use marketing copy, lifestyle props, or assembly panels.
- Reject and regenerate if any part count, dimension, slot width, or material thickness conflicts with `cnc.md`.

### 5. `latcat.png`

Purpose: flat cut/fold layout.

Content:
- Flattened dieline/cut template for the product.
- Solid cut lines, dashed fold lines, tabs, slots, glue areas, and part labels.
- Sheet boundary or page frame if helpful.

Prompt guidance:
- Make it look like a printable craft template or die-cut plan.
- Prefer top-down orthographic view.
- Avoid perspective render, shadows, props, and lifestyle elements.

### 6. `huongdan.png`

Purpose: assembly instructions.

Content:
- Three to six steps depending on product complexity.
- Small step diagrams with arrows.
- Short captions for each step in the requested language.
- Final assembled product in the last step.

Prompt guidance:
- Use numbered panels with equal spacing.
- Keep text short enough to render reliably.
- Match the parts and fold directions from `latcat.png`.
- Build the prompt from `blueprint.md`, `latcat.png`, and `3d.png`; do not write the assembly prompt from memory.
- Each panel must name the exact part IDs it uses, such as A, B, C-D, E1-E3, F, and G.
- The final panel must visually match `3d.png`, including the same support count, rib count, keyboard bay, and side box legs.
- Prefer short captions with part IDs to reduce text errors, for example "1. Cắt A-G", "2. Gấp C-D", "3. Lắp E+F", "4. Gắn A", "5. Lắp B". Inspect the output and regenerate on any typo.
- Reject and regenerate `huongdan.png` if a panel changes the product architecture, invents extra parts, omits required supports/ribs, uses a different final product, or contains a materially wrong verb/label.

## Assembly Image Gate

Before accepting `huongdan.png`, inspect it against this gate:

- Panel 1 shows the same flat parts as `latcat.png` at the necessary level: A, B, C-D, E1-E3, F, and optional G.
- Panel 2 folds only the two side box legs C-D.
- Panel 3 connects E1-E3 with rear brace F; it does not create a different shelf/body.
- Panel 4 attaches the C-D/E/F assembly to top panel A and shows B only as the reinforcement layer, not as a second shelf.
- Panel 5 shows the same final product as `3d.png`: one flat top, two side box legs, three central ribs, one open keyboard bay, no drawers, no extra shelves.
- Captions are short, readable, and semantically correct. Regenerate for wrong words such as "Gân" when the intended word is "Gắn".

## `blueprint.md` Template

Write this file first. Use it as the locked master spec for every image prompt.

```markdown
# <Product Name> Blueprint

## Product Identity
- Product:
- Output folder:
- Intended use:
- Language for visible text:

## Material
- Material:
- Thickness:
- Finish/color:
- Slot clearance:
- Cut method assumptions:

## Canonical Geometry
- Overall dimensions:
- Overall silhouette:
- Front view:
- Side view:
- Top view:
- Required visible features:
- Forbidden variations:

## Structure
- Structural concept:
- Supports / legs:
- Compartments / shelves / drawers:
- Reinforcement:
- Load path:

## Parts List
| Part | Name | Qty | Size | Function | Connections |
|---|---|---:|---|---|---|

## Joinery And Cut Plan Rules
- Cut lines:
- Fold lines:
- Tabs:
- Slots:
- Glue flaps:
- Locks/stops:

## Assembly Order
1.
2.
3.
4.
5.

## Image Consistency Anchors
- Every image must show the same:
- `gioithieu.png` must show:
- `3d.png` must show:
- `kichthuoc.png` must show:
- `banvekythuat.png` must show:
- `latcat.png` must show:
- `huongdan.png` must show:
```

## `cnc.md` Template

Write this file after `blueprint.md` and before image generation. Use it as the production handoff document for a CNC/laser cutting shop.

```markdown
# <Product Name> CNC Cutting Specification

## Job Summary
- Product:
- Output folder:
- Source blueprint:
- Units:
- Material:
- Material thickness:
- Sheet size assumption:
- Quantity:
- Revision:

## Manufacturing Assumptions
- Cutting method:
- Kerf:
- Dimensional tolerance:
- Slot clearance:
- Fold/score method:
- Grain/flute direction:

## Operation Legend
| Line type | Operation | Notes |
|---|---|---|
| Solid black | Through cut | |
| Dashed black | Fold/score | |
| Light engraving | Part label | |
| Hatched area | Glue/flap area | |

## Part Schedule
| Part | Name | Qty | Finished/flat size | Material | Operation | Notes |
|---|---|---:|---|---|---|---|

## Slot And Tab Schedule
| Joint | Slot size | Tab size | Clearance | Qty | Notes |
|---|---|---|---|---:|---|

## Cut Layout Notes
- Nesting:
- Minimum web between cuts:
- Edge margin:
- Mirrored parts:
- Optional parts:

## Quality Check
- Verify part count:
- Verify slot width:
- Verify slot/tab pairs:
- Verify fold direction:
- Verify assembly fit:
- Verify final assembled product matches `3d.png`:
- Prototype/load test notes:

## Shop Notes
- Open assumptions:
- Questions for production:
```

## `detail.md` Template

Use this structure:

```markdown
# <Product Name>

## Summary
- Product:
- Output folder:
- Blueprint file: `blueprint.md`
- CNC handoff file: `cnc.md`
- Language:
- Material:
- Style:

## Product Details
- Use case:
- Main features:
- Blueprint summary:
- Key assumptions:

## Output Files
- blueprint.md:
- cnc.md:
- gioithieu.png:
- 3d.png:
- kichthuoc.png:
- banvekythuat.png:
- latcat.png:
- huongdan.png:

## Consistency Matrix
| Anchor | Canonical Blueprint | cnc.md | gioithieu.png | 3d.png | kichthuoc.png | banvekythuat.png | latcat.png | huongdan.png |
|---|---|---|---|---|---|---|---|---|
| Overall silhouette | | | | | | | | |
| Main dimensions | | | | | | | | |
| Supports / legs | | | | | | | | |
| Compartments / shelves / drawers | | | | | | | | |
| Tabs / slots / fold lines | | | | | | | | |
| Part labels and assembly order | | | | | | | | |

## Image Prompts
### gioithieu.png
<prompt>

### 3d.png
<prompt>

### kichthuoc.png
<prompt>

### banvekythuat.png
<prompt>

### latcat.png
<prompt>

### huongdan.png
<prompt>

## Validation Checklist
- [ ] `blueprint.md` exists before image generation.
- [ ] `cnc.md` exists before image generation and matches `blueprint.md`.
- [ ] Validation round 1 passed: all prompts match `blueprint.md` and `cnc.md` before generation.
- [ ] Six PNG files exist.
- [ ] Product design is consistent across all images.
- [ ] Dimensions are consistent across images and this file.
- [ ] `banvekythuat.png`, `latcat.png`, and `cnc.md` agree on part IDs, quantities, dimensions, slot widths, and material thickness.
- [ ] Cut plan, tabs, slots, folds, and assembly steps are physically buildable.
- [ ] Every structural part has complete dimensions and a matching place in the assembly.
- [ ] Every tab/slot pair has matching dimensions and clearance.
- [ ] A CNC shop can redraw/cut from `cnc.md` and `banvekythuat.png` without guessing structural dimensions.
- [ ] Parts cut from the CNC handoff can assemble into the same final product shown in `3d.png`.
- [ ] Visible text is readable and spelled correctly.
- [ ] Each image is standalone, not a combined poster.
- [ ] Validation round 2 passed: all generated images match `blueprint.md` after visual inspection.
```

## Prompt Rules

- Generate bitmap images with the available image generation/editing tool when the user asks to create the assets.
- Prefer exact, concrete product details over generic descriptions.
- Build every image prompt from `blueprint.md`; do not rely on memory or improvised product descriptions.
- Repeat stable visual anchors in every prompt: material, color, silhouette, support count, number of compartments, dimensions, visible slots/tabs, reinforcement count, and product angle.
- For product thumbnails in introduction images, still specify the full canonical structure. Do not let the thumbnail become a different product.
- For Vietnamese requests, visible text in images must be Vietnamese with correct accents; keep captions short to reduce text rendering errors.
- Avoid brand names, watermarks, QR codes, barcodes, random logos, fake UI, and unreadable microtext unless requested.
- Avoid turning the six outputs into one large poster. The sample image style can be reused, but the final deliverable must be six separate images.

## Revision Rules

- If the user changes the product structure, update `detail.md` first, then regenerate every image affected by the structural change.
- If the user changes only text, style, color, aspect ratio, or language, regenerate only the affected images.
- If an image has bad text, simplify that image's visible text and keep fuller wording in `detail.md`.
