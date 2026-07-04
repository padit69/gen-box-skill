---
name: gen-box-skill
description: Generate one or many complete material-specific product asset sets for DIY carton/cardboard, paper, corrugated board, mica/acrylic, plastic sheet, packaging, box, desktop organizer, storage, shelf, tray, display stand, craft template, or laser/CNC cut-plan products. Use when Codex must turn a product name, product request, reference infographic, material choice such as carton or mica, or a prompt such as "gen 10 products related to this theme" into buildable material-specific architectures under folders like product/carton/ or product/mica/, with separate image files such as 3d.png, kichthuoc.png, banvekythuat.png, latcat.png, huongdan.png, gioithieu.png, plus analytics.md, blueprint.md, cnc.md, and detail.md.
---

# Gen Box Skill

## Objective

Create a complete product image package from a user request, not a single combined infographic. Split each product/material variant into six standalone images and four Markdown files. Codex is responsible for analyzing the product, choosing a practical material-specific architecture, and separating outputs by material. All six images inside one material folder must depict the same locked product variant, from `gioithieu.png` through `huongdan.png`.

Single-product output contract:

```text
<product-folder>/
  <material-folder>/
    analytics.md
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

Example:

```text
ke-may-tinh/
  carton/
    analytics.md
    blueprint.md
    cnc.md
    gioithieu.png
    3d.png
    kichthuoc.png
    banvekythuat.png
    latcat.png
    huongdan.png
    detail.md
  mica/
    analytics.md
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
    <material-folder>/
      analytics.md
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

Use the exact filenames above unless the user provides a different naming scheme. Derive product and theme folder names by normalizing to lowercase ASCII, replacing spaces with hyphens, and removing unsafe path characters. Derive material folders from normalized material names such as `carton`, `mica`, `acrylic`, `paper`, or `plywood`. If the user explicitly provides an output folder or material folder name, use it exactly.

## Input Modes

### Single Product

Use when the user names one product, for example "ke tu de ban carton" or "hop dung my pham bang bia cung".

Required behavior:
- Infer the best material-specific product architecture from the name, material, and use case.
- Choose practical dimensions if the user did not provide them.
- Create one product folder containing one subfolder per requested material, such as `carton/` or `mica/`.
- Create `analytics.md`, `blueprint.md`, `cnc.md`, the six required images, and `detail.md` inside each material subfolder.

### Theme Or Batch Products

Use when the user asks for multiple products related to a theme, for example "gen 10 san pham lien quan den goc hoc tap" or "tao 10 mau hop qua bang carton".

Required behavior:
- Generate the requested count; default to 10 products when the user says "gen 10" or gives no count for a batch request.
- Pick products that are distinct, useful, and realistic to fabricate from the requested material(s).
- Prefer varied architectures, not ten superficial style variants of the same box.
- Create `<theme-folder>/product-index.md` summarizing all products.
- Create one subfolder per product and one nested subfolder per material variant, each with `analytics.md`, `blueprint.md`, `cnc.md`, the six required images, and `detail.md`, unless the user explicitly asks only for ideas.

## Material Variant Modes

Use a separate analysis flow for every requested material. A material variant is a separate build design, not a texture/style change.

- If the user specifies one material, create only `<product-folder>/<material-folder>/...`.
- If the user specifies two or more materials, create one complete output set per material, for example `<product-folder>/carton/...` and `<product-folder>/mica/...`.
- If the user does not specify material, default to `carton` for Vietnamese DIY/craft requests unless the product use case clearly needs a rigid sheet material.
- Do not reuse `blueprint.md`, `cnc.md`, `latcat.png`, `banvekythuat.png`, or `huongdan.png` across materials unless the structure truly remains valid for both materials.
- Do not reuse `analytics.md` across materials. The analysis must explain the selected material's own mechanical and manufacturing constraints.
- Do not make a mica variant by recoloring the carton variant. Redesign the joints, cut plan, thickness, tolerances, and assembly method for mica.
- Keep product purpose and external use case comparable across material variants, but allow architecture, part count, joinery, dimensions, tolerances, and assembly order to differ when material properties require it.

Material defaults:

| Material folder | Material behavior | Typical thickness | Typical joinery |
|---|---|---:|---|
| `carton` | Soft/foldable sheet; good for folds, glue flaps, tabs, laminated reinforcement | 2-3 mm | score/fold lines, glue flaps, wide tabs, slots with extra clearance |
| `mica` | Rigid acrylic sheet; not foldable; brittle at sharp inside corners | 2-5 mm | laser-cut panels, slot-tab/finger joints, acrylic glue, screws/standoffs, rounded inside corners |
| `paper` | Thin foldable sheet; light-duty | 0.3-1.5 mm | fold lines, glue flaps, shallow tabs |
| `plywood` | Rigid wood sheet; strong but not foldable | 3-6 mm | finger joints, dogbone slots, screws, press-fit tabs |

When making `mica`/acrylic variants:
- Avoid fold/score construction as a primary structural mechanism.
- Use separate flat panels connected by finger joints, slots, tabs, acrylic solvent glue, screws, or standoffs.
- Add inside corner radii or dogbone relief where needed for CNC/router fit.
- Account for kerf and brittle cracking around narrow tabs; use wider tabs and rounded slots.
- Use transparent/clear, frosted, black, or colored acrylic visual language in image prompts.

When making `carton` variants:
- Prefer foldable one-piece or few-piece layouts, glue flaps, score lines, laminated layers, and larger soft tabs.
- Add reinforcement ribs or doubled panels where load-bearing.
- Avoid thin fragile tabs and tight clearances.

## Workflow

1. Parse the user's product request.
   - Identify product name, material, use case, dimensions, compartments, visible text language, style, aspect ratio, and required outputs.
   - Detect whether the request is a single product or a batch/theme request.
   - Detect requested material variant(s). Treat each material as a separate design branch.
   - Treat any attached sample infographic as layout/style reference, not as something to crop, unless the user explicitly asks for cropping.
   - Default language for visible image text to Vietnamese with correct diacritics when the request is in Vietnamese.

2. Design the buildable architecture before generating images.
   - Run this step separately for each requested material variant.
   - Define the structural system based on material behavior: one-piece foldable body, multi-part interlocking panels, drawer sleeve, tray insert, slot-and-tab frame, glue-flap box, rigid acrylic panel set, finger-joint assembly, screw/standoff frame, or reinforced laminated panels.
   - Define material thickness and assembly tolerances. Default to 2-3 mm corrugated cardboard for sturdy carton desk/storage products, 1-1.5 mm kraft/cardstock for small paper products, or 3 mm acrylic/mica for rigid display/storage products unless the user specifies otherwise.
   - Size slots to material thickness plus clearance, usually thickness + 0.2-0.5 mm.
   - Include tabs, slots, fold lines, glue flaps, locks, sleeves, back stops, screw holes, standoffs, dogbone reliefs, solvent-glue edges, and reinforcement where needed for that material.
   - Avoid impossible construction: floating shelves, closed compartments with no assembly path, drawers with no clearance, load-bearing walls without support, tiny tabs that will tear, or parts that require bending through solid panels.
   - Distinguish support parts from decorative/stiffening parts. Any load-bearing rib, leg, or vertical divider must carry force to the table/base through a bottom edge, foot plate, bottom rail, side wall, or other documented support; do not allow a support to hang from the top panel with no lower bearing path.
   - For any keyboard tray or drawer, model a real nested construction: an outer sleeve/frame plus an inner tray/box with bottom panel, side walls, front lip/pull notch, rear stop, sliding clearance, and rails/runners or guide surfaces. Do not call a loose keyboard under a shelf a drawer.
   - Lock a canonical blueprint before image generation: overall silhouette, number of legs/walls, number of drawers/shelves/compartments, part labels, visible slots, visible tabs, reinforcement count, dimensions, and assembly order.

3. Write `analytics.md` before `blueprint.md`.
   - Treat `analytics.md` as the material-specific reasoning file for the selected material.
   - Analyze material behavior, constraints, manufacturing method, joinery options, load path, failure risks, assembly strategy, and why the chosen architecture fits the material.
   - Use `analytics.md` to decide whether the material variant should use folds, glue flaps, laminated ribs, rigid panels, finger joints, solvent glue, screws, standoffs, dogbones, or other joinery.
   - For multi-material requests, write one independent `analytics.md` per material folder. Do not copy the carton analysis into mica with only material names changed.

4. Write `blueprint.md` before any image generation.
   - Treat `blueprint.md` as the source of truth for the product.
   - Derive `blueprint.md` from `analytics.md`.
   - Record every product decision that affects the images: exact dimensions, material thickness, silhouette, parts, support count, compartment count, tabs, slots, fold lines, assembly order, visible product details, and non-negotiable consistency anchors.
   - Do not generate images until `blueprint.md` is complete.
   - If the user did not give exact dimensions, choose plausible dimensions and mark them as assumed.

5. Write `cnc.md` from `blueprint.md` before image generation.
   - Treat `cnc.md` as the production handoff for a CNC/laser cutting shop.
   - Include material, thickness, sheet size assumptions, unit system, kerf/tolerance, part list, cut/fold/score/engrave operations, tab-slot dimensions, quantities, quality checks, assembly notes, and open assumptions.
   - Keep `cnc.md` text precise enough for a shop to redraw vectors/CAD files without guessing the product architecture.
   - Do not let `cnc.md` contradict `blueprint.md`; update `blueprint.md` first if a structural correction is needed.

6. Run physical design review before image generation.
   - Treat this as a hard stop, not a style check. The product must be physically buildable before any image prompt is accepted.
   - Trace the load path from every top/shelf/tray surface to ribs/legs/walls, then to feet/base/rails/table. Reject floating supports, hanging load-bearing ribs, unsupported spans, or parts that only look plausible in a render.
   - Verify every contact point: each leg/rib/divider has a bottom bearing edge or a documented foot/base/rail connection, and each shelf/tray has side support or runner support.
   - Verify every moving feature: drawers and keyboard trays must include outer sleeve/frame, inner tray/box, bottom panel, side walls, front lip or pull notch, side clearance, runners/guide surfaces, and rear stop.
   - Verify assembly access: parts can be inserted in the stated order without passing through solid panels, blocking tabs, or requiring hidden impossible bends.
   - Verify material limits: minimum tab widths, slot clearances, inside radii/dogbones, fold lines, glue areas, screw holes, and edge distances match the chosen material.
   - Record the physical design review in `detail.md`. Do not generate `3d.png` until this review passes.

7. Write `detail.md` before or alongside image generation.
   - Summarize the product and reference `blueprint.md`.
   - Reference `analytics.md` for material rationale.
   - Reference `cnc.md` for production handoff details.
   - Include benefits, output filenames, image prompts, validation matrix, and validation notes.
   - Do not duplicate long structural details when they already live in `blueprint.md` or `cnc.md`; keep `detail.md` focused on execution and audit.

8. Run validation round 1 before generating images.
   - Compare the six image prompts against `analytics.md`, `blueprint.md`, and `cnc.md`.
   - Every prompt must repeat the same product anchors: dimensions, silhouette, part count, support count, compartment count, tab/slot placement, and assembly logic.
   - Do not allow vague prompt phrases such as "small product thumbnail" unless they also restate the exact canonical product geometry.
   - Do not proceed if `gioithieu.png`, `3d.png`, `kichthuoc.png`, `banvekythuat.png`, `latcat.png`, and `huongdan.png` describe different product details.
   - For multi-material requests, validate each material folder independently; do not let a `carton` prompt borrow fold lines/glue flaps from `mica`, or a `mica` prompt borrow carton score/fold construction.
   - Do not proceed if the prompt describes a "3D look" that is not fully backed by `blueprint.md` and `cnc.md`.

9. Generate six separate images with image generation.
   - Each image must stand alone and avoid combining multiple sections into one poster.
   - All six final PNG files must be generated by the image generation tool. Do not create final required images by drawing them with local code, SVG, HTML/CSS, canvas, Pillow, or other deterministic rendering unless the user explicitly requests that exception.
   - Local scripts may copy, rename, crop, resize, compress, or inspect generated outputs, but must not invent, draw, or correct structural content in the final required images.
   - Keep a consistent product design, color, material grain, compartment count, and dimensions across all six images.
   - Use clean ecommerce/infographic composition: white or very light background, crisp shadows, readable typography, no unrelated props.
   - Prefer generating `3d.png` first as the visual anchor. Use that render as the reference for the product thumbnail in `gioithieu.png` and the final product view in `huongdan.png` when the tool supports image references. If no reference flow is available, repeat the canonical blueprint verbatim in those prompts.
   - Generate `banvekythuat.png` from `cnc.md`, not from the marketing/intro prompts.

10. Run the post-3D design review before generating the remaining images.
   - After `3d.png` is generated, visually compare it against `analytics.md` and `blueprint.md`.
   - Review pass 1: verify the 3D image follows the material analysis: material behavior, joinery type, support logic, load path, and assembly method.
   - Review pass 2: verify the 3D image follows the blueprint: silhouette, part count, dimensions, compartments, supports, tabs/slots, fold/score lines, screws/standoffs, reinforcements, and forbidden variations.
   - Review pass 3: verify the 3D image is not a fake render. Every visible support, tray, rail, drawer wall, bottom panel, stop, foot, and brace must exist in `blueprint.md` and `cnc.md`.
   - If `3d.png` reveals a better or necessary structural correction, update `analytics.md` first, then `blueprint.md`, then regenerate `3d.png`.
   - Do not create `gioithieu.png`, `kichthuoc.png`, `banvekythuat.png`, `latcat.png`, or `huongdan.png` until all post-3D review passes are complete.

11. Run the post-CNC technical review after `cnc.md` and `banvekythuat.png` exist.
   - Compare `cnc.md` against `analytics.md` and `blueprint.md`.
   - Compare `banvekythuat.png` against `cnc.md`.
   - Verify all part IDs, quantities, dimensions, material thickness, slot/tab pairs, kerf/tolerance, fold/score/cut operations, and assembly references match.
   - Verify a CNC shop can cut/redraw from `cnc.md` and `banvekythuat.png` without guessing.
   - If a mismatch exists, update `analytics.md` only if material reasoning changes, then update `blueprint.md`, then `cnc.md`, then regenerate `banvekythuat.png`.
   - Do not generate or accept `latcat.png` or `huongdan.png` until this technical review passes.

12. Save outputs in the product folder.
   - Use PNG for all images.
   - Do not overwrite an existing product folder without checking whether the new request is an intentional revision.
   - If a generated image is unsatisfactory, regenerate only that file and update `detail.md`.

13. Run validation round 2 after generating images.
   - Confirm all six PNG files exist.
   - Confirm filenames match the output contract.
   - Confirm `analytics.md` supports the material-specific architecture used in `blueprint.md`.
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

14. Run manufacturing consistency review before marking the package complete.
   - Trace every visible structural element in `3d.png` back to a part in `blueprint.md`, `cnc.md`, `banvekythuat.png`, and `latcat.png`.
   - Verify every part needed for assembly has complete cut dimensions, quantity, material thickness, operation type, slots/tabs, and tolerances.
   - Verify every slot has a matching tab and every tab has a matching slot, with compatible dimensions and clearance.
   - Verify fold/score lines are present for every folded part and the fold direction/sequence is clear enough to assemble.
   - Verify `huongdan.png` assembles only the parts present in `latcat.png`/`cnc.md` and reaches the same final product shown in `3d.png`.
   - Do not mark validation as passed if the CNC shop would need to guess any structural dimension, part count, slot/tab location, fold line, or assembly order.
   - For multi-material requests, confirm each material variant can be fabricated with that material's manufacturing logic and can assemble into its own `3d.png`.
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

## `analytics.md` Template

Write this file first inside each material folder. It is the material-specific reasoning and decision record.

```markdown
# <Product Name> <Material> Analysis

## Request Summary
- Product:
- Material folder:
- Requested material:
- Use case:
- Target user:

## Material Properties
- Material behavior:
- Typical thickness:
- Flexibility:
- Strength/stiffness:
- Brittleness/tear risk:
- Surface/edge behavior:
- Suitable manufacturing methods:

## Design Implications
- Recommended structural approach:
- Joinery options:
- Reinforcement strategy:
- Load path strategy:
- Minimum feature size:
- Clearance/tolerance approach:
- What this material should avoid:

## Architecture Decision
- Selected architecture:
- Why this architecture fits this material:
- Alternatives rejected:
- Expected assembly method:

## Physical Feasibility Review
- Load path:
- Lower bearing/support points:
- Drawer/tray/shelf reality check:
- Assembly access and sequence feasibility:
- Material limit checks:
- Required redesign before images:
- Review result:

## Risk Review
- Fabrication risks:
- Assembly risks:
- Load/use risks:
- Mitigations:

## Handoff To Blueprint
- Material:
- Thickness:
- Joinery:
- Required parts:
- Key dimensions to lock:
- Validation focus:
```

## Buildability Rules

- Prefer simple planar parts that can be cut from flat sheets.
- Every vertical panel needs a connection method: fold spine, slots, tabs, glue flap, or interlocking notch.
- Every load-bearing vertical rib, leg, divider, or post needs a documented lower bearing path: it must touch the table/base directly or lock into a bottom foot, bottom panel, bottom rail, side wall, or nested tray wall. Reject hanging ribs that only attach to the top unless they are explicitly labeled non-load-bearing stiffeners.
- Every drawer needs an outer sleeve, inner tray/box, side clearance, bottom panel, side walls, pull notch or front lip, runner/guide surfaces, and stop or back panel.
- Every keyboard drawer/tray must be a nested box-in-sleeve assembly. If the product only has an open bay for placing a keyboard, label it as an open bay and do not draw rails, drawer fronts, or tray handles.
- Every shelf needs side supports or tabbed walls; wide shelves need reinforcement folds or double layers.
- Every foldable one-piece design must show connected panels in `latcat.png`; every multi-part design must label separate parts.
- Keep fold lines dashed and cut lines solid in `latcat.png`.
- Use mirrored tabs and matching slots where panels interlock.
- Prefer rounded or notched pull openings that are wide enough to cut by hand.
- State assumptions clearly when real fabrication would require a prototype.

## Physical Design Rules

Do not trust a plausible-looking 3D render. Treat `analytics.md`, `blueprint.md`, and `cnc.md` as the real product; images are only visualizations of those files.

- Load path must be explicit: top load -> support panel/rib/leg -> foot/base/bottom rail/table. If one link is missing, redesign before image generation.
- A part that carries load cannot exist only as a visual divider. It needs a flat bearing edge, foot tab, base plate, rail slot, side wall connection, or bottom panel connection.
- A tray/drawer must be a real assembly, not a visual gap: outer frame/sleeve, inner box/tray, bottom, two side walls, front lip/pull, rear stop, clearance, and guide rails/surfaces.
- A shelf or riser wider than 350 mm needs either side supports plus center supports that reach the base/table, or a documented reinforced structure appropriate for the material.
- A bottom rail can brace parts but cannot replace a missing bearing surface unless it is dimensioned as a real load-bearing rail and connected to feet/walls.
- Prefer a continuous connector/shelf panel when it improves both structure and function, for example a panel spanning side wall C to side wall D under vertical ribs. This can replace isolated small feet if it is dimensioned, tabbed into side/back walls, supports the ribs, and creates a real cubby/shelf.
- An assembly step is invalid if a tab must pass through a closed panel, a drawer cannot be inserted after stops are installed, or a tool cannot reach a screw/glue joint.
- A material-specific design is invalid if it asks the material to do something unrealistic: mica folding like carton, carton press-fit with tiny brittle tabs, paper carrying heavy loads without lamination, or plywood using square inside router corners without relief.
- If the design uses optional hardware, state whether the product is still stable without it. Optional hardware cannot be the only load-bearing path unless the blueprint says it is required.

## CNC Production Rules

- Treat `blueprint.md` as the design source, `cnc.md` as the production source, and `banvekythuat.png`/`latcat.png` as visual production references.
- Every structural part must have: part ID, name, quantity, flat size, finished size if different, material thickness, cut/fold/score operations, and connection notes.
- Every slot and tab must have: joint name, slot width, slot length, tab width, tab depth, clearance, quantity, and matching part IDs.
- Every panel that folds into a box or support must show fold lines, glue/flap/lock areas, and final folded dimensions.
- Every repeated part must state whether it is identical, mirrored, or unique.
- Dimensions must be in millimeters unless the user requests another unit.
- If exact CAD/CNC vectors are not produced, `cnc.md` must clearly state that the shop should redraw vectors from the listed dimensions and prototype-test fit.
- A package is not complete for production if any visible part in `3d.png` is missing from `cnc.md`, `banvekythuat.png`, or `latcat.png`.
- A package is not complete if the load path is unclear: top/shelf loads must trace through supports to feet/base/table, and drawer/tray loads must trace through tray walls/bottom to runners/rails and then to the outer frame.

## Consistency Rules

- Treat `blueprint.md` as the source of truth for all images.
- Treat `cnc.md` as the source of truth for manufacturing dimensions after it has been derived from `blueprint.md`.
- `gioithieu.png` may simplify the scene, but its product thumbnail must still match the same silhouette, supports, compartments, and visible tab/slot layout as `3d.png`.
- `gioithieu.png` must not market a feature that is absent from the structure. If it says "ngăn kéo" or "khay trượt", the blueprint and CNC files must include an actual nested tray/drawer module.
- `3d.png` must match the dimensions and part structure in `kichthuoc.png`.
- `banvekythuat.png` must match `cnc.md` exactly for part IDs, quantities, dimensions, material thickness, slot width, tab dimensions, fold/score lines, and tolerance notes.
- `latcat.png` must contain every structural part visible in `3d.png` and `kichthuoc.png`; it must not invent a different construction.
- `huongdan.png` must assemble the exact parts shown in `latcat.png` into the exact product shown in `3d.png`.
- Do not accept a set when one image shows a different number of shelves, drawers, legs, ribs, compartments, tabs, side walls, or support panels.
- Do not accept a set when the CNC files imply a product that would assemble differently from `3d.png`.
- If one image is visually better but structurally inconsistent, regenerate it. Do not adjust `detail.md` after the fact to justify a mismatch unless the user asks to redesign the whole product.

## Review Gates

Use these gates as hard stops. If a gate fails, fix upstream files first and regenerate affected outputs.

### Gate 0: Physical Design Review

Run after `analytics.md`, `blueprint.md`, and `cnc.md` exist, before generating `3d.png`.

- Compare the design against real fabrication logic, not image aesthetics.
- Pass only if every support, rib, foot, base, rail, tray wall, drawer wall, stop, tab, slot, fold, screw, and glue edge has a documented purpose and matching part.
- Pass only if every load-bearing surface has a continuous load path to the table/base.
- Pass only if every drawer or keyboard tray is a true nested assembly with outer sleeve/frame, inner tray/box, clearance, runners/guide surfaces, and stops.
- Pass only if the assembly order is physically possible with the stated material and tools.
- Reject any "3D-only" detail that is not present in `blueprint.md` and `cnc.md`.
- If failed: update `analytics.md` if material reasoning changes, then update `blueprint.md`, then `cnc.md`, then rewrite image prompts.

### Gate A: Post-3D Material Review

Run after generating `3d.png`.

- Compare `3d.png` with `analytics.md`.
- Pass only if the visible material, joinery, stiffness strategy, reinforcement, assembly method, and load path match the material analysis.
- Reject if any visible support rib/leg/divider appears to float or hang without a bottom bearing path, unless the blueprint explicitly classifies it as a non-load-bearing stiffener.
- For carton, reject if the design behaves like rigid acrylic without folds/reinforcement logic.
- For mica/acrylic, reject if the design relies on folding/score lines as a main joint.
- If failed: update `analytics.md`, update `blueprint.md`, regenerate `3d.png`.

### Gate B: Post-3D Blueprint Review

Run after Gate A passes.

- Compare `3d.png` with `blueprint.md`.
- Pass only if silhouette, dimensions, part count, support count, compartment count, slot/tab/screw/standoff placement, and forbidden variations all match.
- Pass only if drawers, keyboard trays, shelves, ribs, feet, runners, and stops shown in the image all exist in `blueprint.md`.
- If failed: update `blueprint.md` if the spec is wrong, otherwise regenerate `3d.png`.

### Gate C: Post-CNC Technical Review

Run after `cnc.md` and `banvekythuat.png` are created.

- Compare `cnc.md` with `analytics.md` and `blueprint.md`.
- Compare `banvekythuat.png` with `cnc.md`.
- Pass only if part IDs, quantities, dimensions, material thickness, slot/tab pairs, cut/fold/score/engrave operations, kerf/tolerance, and assembly references all match.
- Pass only if all load-bearing ribs/legs have matching bottom feet/rails/base panels in `cnc.md`, and any drawer/tray has both outer sleeve parts and inner tray/box parts with clearance.
- Pass only if a CNC shop can redraw/cut without guessing structural dimensions.
- If failed: update upstream files in this order: `analytics.md` if material reasoning changes, then `blueprint.md`, then `cnc.md`, then regenerate `banvekythuat.png`.

## Six Required Images

### 1. `gioithieu.png`

Purpose: product title and main selling points.

Content:
- Product name as the main heading.
- Three to five concise benefits.
- Simple check icons or clean bullet markers.
- Photoreal/product-render thumbnail or hero image using the selected real material. Do not use a schematic-only drawing as the main product image unless the user explicitly asks for diagram style.

Prompt guidance:
- Ask for a clean product introduction card, not a full infographic poster.
- Use `3d.png` or a generated photoreal product render as the product visual when possible; keep the intro image visually realistic while the text/layout remains clean.
- Keep large, readable text and generous spacing.
- Avoid dimensions, cut plans, and assembly steps in this image.

### 2. `3d.png`

Purpose: realistic material/product render.

Content:
- Main product in three-quarter front view.
- Open compartments, drawers, slots, tabs, folds, or connectors visible when relevant.
- Optional scale props such as pens, scissors, ruler, notebooks, or stationery for desk organizers.

Prompt guidance:
- Make this the hero render with real material appearance: lighting, shadows, thickness, edge color, transparency/texture, and believable object scale.
- Do not replace the product render with a line diagram, schematic, or technical drawing unless the user explicitly asks for that style.
- Use the selected material from `analytics.md` and `blueprint.md`: kraft/corrugated edges for carton, transparent/frosted polished edges for mica/acrylic, or the correct surface/edge behavior for other materials.
- Keep the structure physically real: every visible tray, drawer, runner, stop, rib, foot, brace, wall, slot, screw, and tab must already exist in `blueprint.md` and `cnc.md`.
- Avoid adding text unless the user specifically wants labels.

### 3. `kichthuoc.png`

Purpose: technical dimension drawing.

Content:
- Front, side, top, or exploded technical views as needed.
- Dimension arrows and labels.
- Width, depth, height, compartment sizes, drawer sizes, and slot spacing.

Prompt guidance:
- Generate this with image generation as a technical-drawing style image; do not replace it with a code-drawn diagram unless explicitly requested.
- Use black technical line art on white background with minimal material-appropriate fills.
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
- Generate this with image generation as a production technical drawing; do not replace it with a code-drawn diagram unless explicitly requested.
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
- Generate this with image generation as a flat CNC/craft layout; do not replace it with a code-drawn diagram unless explicitly requested.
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
- Generate this with image generation as an assembly guide; do not replace it with a code-drawn diagram unless explicitly requested.
- Use numbered panels with equal spacing.
- Keep text short enough to render reliably.
- Match the parts and fold directions from `latcat.png`.
- Build the prompt from `blueprint.md`, `latcat.png`, and `3d.png`; do not write the assembly prompt from memory.
- Each panel must name the exact part IDs it uses from the current `blueprint.md`; do not reuse example part IDs that are not present in the product.
- The final panel must visually match `3d.png`, including the same support count, rib/divider count, tray/drawer count, runners, stops, base/connector panels, and compartments.
- Prefer short captions with part IDs to reduce text errors, for example "1. Cắt part", "2. Lắp G vào C-D+B", "3. Gắn E1-E3 lên G", "4. Lắp tray". Adapt the captions to the actual material and blueprint. Inspect the output and regenerate on any typo.
- Reject and regenerate `huongdan.png` if a panel changes the product architecture, invents extra parts, omits required supports/ribs, uses a different final product, or contains a materially wrong verb/label.

## Assembly Image Gate

Before accepting `huongdan.png`, inspect it against this gate:

- Panel 1 shows the same flat parts as `latcat.png`/`cnc.md` at the necessary level, including all required supports, feet/base rails, drawer/tray parts, runners, stops, and braces.
- Each later panel uses only operations that are valid for the selected material: fold/score for carton or paper, slot-tab/screw/glue for rigid sheet materials such as mica, no material-inappropriate verbs.
- If the product has a drawer or keyboard tray, the guide must show the outer sleeve/frame and inner tray/box as separate assemblies, then show insertion with clearance and stop.
- If the product has ribs or dividers, the guide must show how they contact or lock into the bottom/feet/base/rails unless they are explicitly non-load-bearing.
- The final panel must show the same final product as `3d.png` and `blueprint.md`, including the same support count, drawer/tray count, rails, stops, feet/base, and compartments.
- Captions are short, readable, and semantically correct. Regenerate for wrong words such as "Gân" when the intended word is "Gắn".
- Reject and regenerate `huongdan.png` if it hides the hard part of the assembly, skips the drawer/tray box, omits lower supports, or turns the product into a decorative 3D object that could not be assembled from the cut plan.

## `blueprint.md` Template

Write this file after `analytics.md`. Use it as the locked master spec for every image prompt.

```markdown
# <Product Name> Blueprint

## Product Identity
- Product:
- Output folder:
- Material folder:
- Analysis file:
- Intended use:
- Language for visible text:

## Material
- Material:
- Thickness:
- Finish/color:
- Material behavior:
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
- Material-specific design rationale:
- Supports / legs:
- Compartments / shelves / drawers:
- Reinforcement:
- Load path:
- Lower bearing points / feet / base rails:
- Drawer/tray module if any:
- Assembly feasibility notes:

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
- Material folder:
- Source analysis:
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
- Joinery method:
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
- Verify load path:
- Verify lower bearing points:
- Verify drawer/tray sleeve, rails, stops, and clearance if present:
- Verify assembly access:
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
- Analysis file: `analytics.md`
- Blueprint file: `blueprint.md`
- CNC handoff file: `cnc.md`
- Language:
- Material:
- Style:

## Product Details
- Use case:
- Main features:
- Blueprint summary:
- Material-specific architecture:
- Key assumptions:

## Output Files
- analytics.md:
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
| Material variant | | | | | | | | |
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
- [ ] `analytics.md` exists before `blueprint.md`.
- [ ] `blueprint.md` exists before image generation.
- [ ] `blueprint.md` is derived from `analytics.md` and does not contradict it.
- [ ] `cnc.md` exists before image generation and matches `analytics.md` and `blueprint.md`.
- [ ] Physical design review passed before image generation: load path, lower supports, drawer/tray reality, assembly access, and material limits are documented.
- [ ] Validation round 1 passed: all prompts match `analytics.md`, `blueprint.md`, and `cnc.md` before generation.
- [ ] `3d.png` generated first as visual anchor.
- [ ] Post-3D review pass 1 passed: `3d.png` matches `analytics.md` material reasoning.
- [ ] Post-3D review pass 2 passed: `3d.png` matches `blueprint.md` geometry/parts.
- [ ] Post-3D review pass 3 passed: `3d.png` contains no undocumented 3D-only structural details.
- [ ] Post-CNC technical review passed: `cnc.md` and `banvekythuat.png` match analytics/blueprint and each other.
- [ ] Six PNG files exist.
- [ ] Product design is consistent across all images.
- [ ] Material-specific architecture is appropriate for the selected material.
- [ ] If multiple material variants exist, each variant has its own folder and independent analytics/blueprint/CNC/image set.
- [ ] Dimensions are consistent across images and this file.
- [ ] `banvekythuat.png`, `latcat.png`, and `cnc.md` agree on part IDs, quantities, dimensions, slot widths, and material thickness.
- [ ] Cut plan, tabs, slots, folds, and assembly steps are physically buildable.
- [ ] Load-bearing ribs/legs/dividers have lower bearing points or documented non-load-bearing purpose.
- [ ] Drawers/keyboard trays, if present, include outer sleeve, inner tray, bottom, side walls, runners/guides, clearance, pull/front lip, and rear stop.
- [ ] Every structural part has complete dimensions and a matching place in the assembly.
- [ ] Every tab/slot pair has matching dimensions and clearance.
- [ ] A CNC shop can redraw/cut from `cnc.md` and `banvekythuat.png` without guessing structural dimensions.
- [ ] Parts cut from the CNC handoff can assemble into the same final product shown in `3d.png`.
- [ ] Visible text is readable and spelled correctly.
- [ ] Each image is standalone, not a combined poster.
- [ ] Validation round 2 passed: all generated images match `blueprint.md` after visual inspection.

## Review Log
| Stage | Files reviewed | Result | Notes / corrections |
|---|---|---|---|
| Physical design review | analytics.md + blueprint.md + cnc.md | | |
| Post-3D pass 1 | analytics.md + 3d.png | | |
| Post-3D pass 2 | blueprint.md + 3d.png | | |
| Post-3D pass 3 | blueprint.md + cnc.md + 3d.png | | |
| Post-CNC technical | analytics.md + blueprint.md + cnc.md + banvekythuat.png | | |
```

## Prompt Rules

- Generate bitmap images with the available image generation/editing tool when the user asks to create the assets.
- For this skill's required six PNG outputs, the final images must be image generation outputs by default. Local drawing code is not an acceptable substitute for final deliverables unless the user explicitly asks for deterministic/vector/code-rendered images.
- Prefer exact, concrete product details over generic descriptions.
- Build every image prompt from `blueprint.md`; do not rely on memory or improvised product descriptions.
- Repeat stable visual anchors in every prompt: material, color, silhouette, support count, number of compartments, dimensions, visible slots/tabs, reinforcement count, and product angle.
- For `3d.png` and the product visual inside `gioithieu.png`, use image generation to create a realistic material/product render. Technical diagrams are appropriate for `kichthuoc.png`, `banvekythuat.png`, `latcat.png`, and often `huongdan.png`, but not as the main product photo unless requested.
- Do not ask the image model to invent structure. If a part, support, foot, rail, tray, drawer wall, stop, fastener, or brace appears in an image prompt, it must already exist in `blueprint.md` and `cnc.md`.
- Describe real mechanics in prompts: "outer sleeve and inner tray with side runners and rear stop", not vague phrases like "keyboard drawer style"; "center ribs reach bottom feet", not "floating internal ribs".
- For product thumbnails in introduction images, still specify the full canonical structure. Do not let the thumbnail become a different product.
- For Vietnamese requests, visible text in images must be Vietnamese with correct accents; keep captions short to reduce text rendering errors.
- Avoid brand names, watermarks, QR codes, barcodes, random logos, fake UI, and unreadable microtext unless requested.
- Avoid turning the six outputs into one large poster. The sample image style can be reused, but the final deliverable must be six separate images.

## Revision Rules

- If the user changes the product structure, update `detail.md` first, then regenerate every image affected by the structural change.
- If the user changes only text, style, color, aspect ratio, or language, regenerate only the affected images.
- If an image has bad text, simplify that image's visible text and keep fuller wording in `detail.md`.
