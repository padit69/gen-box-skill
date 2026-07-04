# Kệ Máy Tính Carton

## Summary
- Product: Kệ nâng màn hình/laptop để bàn bằng carton
- Output folder: `ke-may-tinh/carton`
- Analysis file: `analytics.md`
- Blueprint file: `blueprint.md`
- CNC handoff file: `cnc.md`
- Language: Vietnamese
- Material: Carton sóng đôi kraft nâu, dày 3 mm
- Style: Ảnh sản phẩm và infographic kỹ thuật sạch, nền trắng, tối giản

## Dimensions
- Overall: 500 mm W x 240 mm D x 120 mm H
- Keyboard bay: 420 mm W x 210 mm D x 90 mm H, đủ để luồn bàn phím thấp hoặc sổ tay
- Side support boxes: 40 mm W x 240 mm D x 120 mm H mỗi bên
- Center support ribs: 3 ribs, cao 90 mm, sâu 220 mm, đặt cách nhau khoảng 105 mm
- Top panel: 2 lớp carton ghép chồng, tổng dày khoảng 6 mm
- Material thickness: 3 mm
- Slot clearance: 3.4 mm slot width, gồm 3 mm vật liệu + 0.4 mm khe hở lắp
- Assumptions: Kích thước được chọn cho màn hình nhỏ, laptop nhẹ, sách và phụ kiện bàn làm việc. Tải thực tế cần thử mẫu; thiết kế ưu tiên đồ DIY nhẹ đến trung bình.

## Architecture
- Structural concept: Kệ dạng monitor riser với mặt kệ 2 lớp, hai chân hộp gấp ở hai bên, ba gân chịu lực trung tâm, một thanh giằng sau, khóa bằng tab-slot.
- Parts list:
  - A: Mặt kệ trên 500 x 240 mm, có 6 khe nhận gân và chân.
  - B: Lớp gia cường mặt kệ 480 x 220 mm dán/khóa dưới mặt A.
  - C-D: Hai chân hộp gấp trái/phải, mỗi chân có nắp khóa, tab dưới và khe giằng sau.
  - E1-E3: Ba gân chịu lực trung tâm dạng vách đứng, có tab trên và khe lắp vào thanh giằng.
  - F: Thanh giằng sau 420 x 80 mm, khóa vào chân hai bên và gân giữa.
  - G: Hai miếng nêm chống võng nhỏ dưới mặt kệ, tùy chọn.
- Joinery: Tab-slot 3.4 mm, fold lines dashed, cut lines solid, có glue flap tùy chọn ở chân hộp.
- Reinforcement: Mặt kệ 2 lớp, gân đứng trung tâm, thanh giằng sau chống xoắn, chân hộp hai bên chịu nén.
- Buildability notes: Các gân và chân lắp từ dưới lên trước khi đặt mặt kệ. Không có khoang kín không thể lắp. Mọi vách đứng đều có tab hoặc fold spine. Các khe đủ rộng cho carton 3 mm.

## Product Details
- Use case: Nâng màn hình/laptop vừa tầm mắt, tạo khoảng trống bên dưới để bàn phím, sổ tay, dây cáp hoặc phụ kiện.
- Blueprint summary: Kệ monitor riser 500 x 240 x 120 mm, 2 chân hộp hai bên, 3 gân chịu lực trung tâm, 1 thanh giằng sau, mặt kệ 2 lớp, khoang bàn phím mở, không có ngăn kéo.
- Material-specific architecture: Carton dùng score/fold, tab-slot rộng 3.4 mm, mặt A/B hai lớp, chân hộp C-D, gân E1-E3 và thanh F để chống võng/chống xoắn.
- Main features:
  - Tối ưu không gian bàn làm việc.
  - Có khoang dưới để cất bàn phím.
  - Lắp ghép từ tấm carton phẳng.
  - Kết cấu gia cường bằng gân chịu lực.
  - Có thể tháo rời và tái chế.
- Parts: 1 mặt chính, 1 lớp gia cường, 2 chân hộp, 3 gân giữa, 1 thanh giằng sau, 2 nêm chống võng tùy chọn.
- Assembly:
  1. Cắt các chi tiết theo nét liền, gấp theo nét đứt.
  2. Gấp hai chân hộp C-D và khóa tab.
  3. Lắp ba gân E1-E3 vào thanh giằng F.
  4. Gắn cụm chân và gân vào khe dưới mặt kệ A.
  5. Lắp lớp gia cường B dưới mặt kệ, kiểm tra mặt kệ phẳng.

## Output Files
- analytics.md: Phân tích vật liệu carton, rủi ro cơ khí, joinery và lý do chọn kiến trúc.
- blueprint.md: File khóa cấu trúc, kích thước, part list, joinery và consistency anchors trước khi gen ảnh.
- cnc.md: Tài liệu kỹ thuật giao xưởng CNC/laser redraw vector và cắt thử.
- gioithieu.png: Ảnh giới thiệu sản phẩm với tên và lợi ích chính.
- 3d.png: Render 3D sản phẩm bằng carton trên bàn, có màn hình/laptop nhẹ để minh họa.
- kichthuoc.png: Bản vẽ kích thước kỹ thuật, front/top/side views.
- banvekythuat.png: Bản vẽ kỹ thuật sản xuất, part table, slot/tab, tolerance và thông số CNC.
- latcat.png: Bản trải phẳng/cut plan có cut line, fold line, tab, slot, part labels.
- huongdan.png: Hướng dẫn lắp ráp 5 bước bằng panel minh họa.

## Consistency Matrix
| Anchor | Blueprint | cnc.md | gioithieu.png | 3d.png | kichthuoc.png | banvekythuat.png | latcat.png | huongdan.png |
|---|---|---|---|---|---|---|---|---|
| Overall silhouette | Kệ monitor riser ngang dài | Pass | Pass | Pass | Pass | Pass | Pass | Pass |
| Main dimensions | 500 x 240 x 120 mm | Pass | N/A visual intro | Pass visual | Pass labels | Pass | Pass part plan | Pass final product |
| Supports / legs | 2 chân hộp trái/phải | Pass C-D | Pass | Pass | Pass | Pass | Pass C-D | Pass |
| Compartments / shelves / drawers | 1 khoang bàn phím mở, không ngăn kéo | Pass | Pass | Pass | Pass | Pass | Pass | Pass |
| Tabs / slots / fold lines | Tab-slot chữ nhật, carton 3 mm | Pass | Pass | Pass | Pass | Pass | Pass | Pass |
| Part labels and assembly order | A, B, C-D, E1-E3, F, G; 5 bước | Pass | N/A intro | N/A render | Pass dimensions | Pass | Pass labels | Pass |

## Image Prompts
### gioithieu.png
Use case: infographic-diagram
Asset type: replacement standalone product introduction image for file gioithieu.png
Input image role: use the existing `3d.png` monitor riser as the strict product reference for the thumbnail.
Primary request: Create a clean Vietnamese product intro card for the same exact DIY cardboard monitor riser described in `blueprint.md`.
Canonical product blueprint: kraft brown cardboard monitor riser, 500 mm wide, 240 mm deep, 120 mm high, flat two-layer top shelf, exactly two folded side box legs, exactly three central vertical support ribs, one open keyboard bay underneath, rear brace, visible rectangular tab-slot construction, corrugated cardboard edges, no drawers, no extra shelves, no extra compartments.
Subject thumbnail: show the same product geometry as `3d.png`: long flat top, two side box legs, three center ribs under the top, keyboard bay, tab slots on the top and side legs. The thumbnail may include a monitor and keyboard but must not change the riser structure.
Style/medium: professional ecommerce infographic, white background, black typography, subtle tan accents, crisp spacing.
Composition/framing: vertical 4:5 layout, heading at top, product thumbnail on lower right, four bullet benefits on the left.
Text (verbatim): "KỆ MÁY TÍNH CARTON"; bullets: "Nâng màn hình vừa tầm mắt", "Khoang để bàn phím", "Lắp ghép tab-slot", "Carton dày chịu lực".
Constraints: Vietnamese accents must be correct. Product thumbnail must match the reference and canonical blueprint. Do not add drawers. Do not add multiple tiers. Do not change support count. Do not hide the open keyboard bay. Do not create a different shelf design. No dimensions, no assembly panels, no watermark.

### 3d.png
Use case: product-mockup
Asset type: standalone hero product render
Primary request: Realistic 3D render of a DIY kraft cardboard computer monitor riser, 500 mm wide, 240 mm deep, 120 mm high, with a two-layer top shelf, two folded side box supports, three visible central ribs, tab-slot details, and rear brace.
Scene/backdrop: clean white studio surface, soft shadow, minimal desk context.
Subject: cardboard monitor riser holding a slim monitor or lightweight laptop, keyboard stored underneath, subtle corrugated edges and kraft paper fibers.
Style/medium: realistic product mockup, clean ecommerce render.
Composition/framing: three-quarter front view, product centered, no text.
Constraints: consistent brown cardboard material, buildable tab-slot construction, no logo, no watermark, no impossible floating parts.

### kichthuoc.png
Use case: infographic-diagram
Asset type: standalone technical dimension drawing
Primary request: Technical dimension drawing for a DIY cardboard computer monitor riser.
Subject: front view, side view, and top view of the same cardboard monitor riser.
Style/medium: black technical line art on white background with light kraft fill, precise dimension arrows.
Text (verbatim): "500mm W", "240mm D", "120mm H", "420mm khoang bàn phím", "3.4mm khe lắp", "carton 3mm".
Constraints: readable labels, no marketing bullets, no assembly instructions, no decorative props, dimensions must match detail.md.

### banvekythuat.png
Use case: infographic-diagram
Asset type: standalone CNC production technical drawing image for file banvekythuat.png
Primary request: Create a production technical drawing board for the DIY cardboard monitor riser, based strictly on `blueprint.md` and `cnc.md`.
Subject: CNC-ready visual handoff for a kraft cardboard monitor riser with parts A, B, C, D, E1, E2, E3, F, and optional G.
Style/medium: clean engineering drawing, white background, black linework, optional light kraft fills, readable tables, precise labels.
Composition/framing: landscape technical sheet with a title block, operation legend, part table, slot/tab schedule, and compact orthographic part diagrams.
Required title block text: "KỆ MÁY TÍNH CARTON - BẢN VẼ KỸ THUẬT"; "Đơn vị: mm"; "Vật liệu: carton 3mm"; "Khe lắp: 3.4mm"; "Dung sai: +/-0.5mm"; "Rev R1".
Required part table data: A 500x240 qty1; B 480x220 qty1; C 40x240x120 folded qty1; D 40x240x120 folded qty1; E1-E3 90x220 qty3; F 420x80 qty1; G 100x40 qty2 optional.
Required slot/tab notes: slot width 3.4mm; tab material 3.0mm; clearance 0.4mm; cut line solid; fold/score line dashed.
Constraints: This is not a marketing image. No lifestyle props. No assembly panels. Do not invent extra parts. Do not change quantities. Do not change dimensions. All labels must match `cnc.md`.

### latcat.png
Use case: infographic-diagram
Asset type: standalone flat cut-and-fold plan
Primary request: Top-down printable dieline cut plan for a buildable DIY cardboard monitor riser.
Subject: flat parts labeled A top panel, B reinforcement, C-D side box supports, E1-E3 center ribs, F rear brace, G optional anti-sag wedges; solid cut lines, dashed fold lines, tab-slot locks, glue flap areas.
Style/medium: clean technical craft template on white background, tan cardboard fills, black outlines, dashed fold lines.
Composition/framing: orthographic top-down sheet layout, no perspective, no shadows.
Constraints: parts must correspond to the 3D product, include matching tabs and slots, no lifestyle props, no random tiny unreadable text.

### huongdan.png
Use case: infographic-diagram
Asset type: replacement standalone assembly instruction image for file huongdan.png
Input image roles: use `latcat.png` as the strict parts reference and use `3d.png` as the strict final-product reference.
Primary request: Create a Vietnamese assembly guide for the exact DIY cardboard monitor riser described in `blueprint.md`.
Canonical assembly: parts A, B, C, D, E1, E2, E3, F, and optional G. A is the top panel, B is only the reinforcement layer under A, C-D are the two folded side box legs, E1-E3 are exactly three center ribs, F is the rear brace. Final product has one flat top shelf, two side box legs, three center ribs, one open keyboard bay, no drawers, no extra shelves.
Style/medium: clean instruction panels, black line art with kraft cardboard fills, arrows, white background, technical DIY manual style.
Composition/framing: 5 equal panels in a clean grid. Each panel uses part IDs visibly and shows only the required operation.
Text (verbatim): "1. Cắt A-G", "2. Gấp C-D", "3. Lắp E+F", "4. Gắn A+B", "5. Hoàn thiện".
Panel requirements:
- Panel 1 shows flat parts A, B, C, D, E1-E3, F, G from `latcat.png`.
- Panel 2 folds only side box legs C and D.
- Panel 3 inserts E1-E3 into rear brace F.
- Panel 4 attaches the C-D/E/F support assembly into underside slots of top panel A and attaches B as the underside reinforcement layer.
- Panel 5 shows the same final monitor riser as `3d.png`, with no loose parts.
Constraints: Do not show B as a second shelf. Do not add drawers. Do not add extra ribs. Do not change side box legs. Do not change the final product. Text must be short and readable with correct Vietnamese accents. Regenerate if "Gắn" is misspelled as "Gân". No watermark, no QR code, no unrelated tools.

### huongdan.png final regenerated prompt note
The accepted regenerated image keeps B as underside reinforcement and shows the final product only in panel 5.

## Validation Checklist
- [x] `analytics.md` exists before `blueprint.md`.
- [x] `blueprint.md` exists before image generation.
- [x] `blueprint.md` is derived from `analytics.md` and does not contradict it.
- [x] `cnc.md` exists before image generation and matches `analytics.md` and `blueprint.md`.
- [x] Validation round 1 passed: all prompts match `analytics.md`, `blueprint.md`, and `cnc.md` before generation.
- [x] `3d.png` generated first as visual anchor.
- [x] Post-3D review pass 1 passed: `3d.png` matches `analytics.md` material reasoning.
- [x] Post-3D review pass 2 passed: `3d.png` matches `blueprint.md` geometry/parts.
- [x] Post-CNC technical review passed: `cnc.md` and `banvekythuat.png` match analytics/blueprint and each other.
- [x] Six PNG files exist.
- [x] Product design is consistent across all images.
- [x] Material-specific architecture is appropriate for the selected material.
- [x] If multiple material variants exist, each variant has its own folder and independent analytics/blueprint/CNC/image set.
- [x] Dimensions are consistent across images and this file.
- [x] `banvekythuat.png`, `latcat.png`, and `cnc.md` agree on part IDs, quantities, dimensions, slot widths, and material thickness.
- [x] Cut plan, tabs, slots, folds, and assembly steps are physically buildable.
- [x] Every structural part has complete dimensions and a matching place in the assembly.
- [x] Every tab/slot pair has matching dimensions and clearance.
- [x] A CNC shop can redraw/cut from `cnc.md` and `banvekythuat.png` without guessing structural dimensions.
- [x] Parts cut from the CNC handoff can assemble into the same final product shown in `3d.png`.
- [x] Visible text is readable and spelled correctly.
- [x] Each image is standalone, not a combined poster.
- [x] Validation round 2 passed: all generated images match `blueprint.md` after visual inspection.

## Review Log
| Stage | Files reviewed | Result | Notes / corrections |
|---|---|---|---|
| Post-3D pass 1 | analytics.md + 3d.png | Pass | 3D uses carton visual/material logic: corrugated edges, tab-slot, doubled shelf, ribs, side box legs. |
| Post-3D pass 2 | blueprint.md + 3d.png | Pass | 3D matches two side legs, three ribs, one keyboard bay, no drawers, no extra shelves. |
| Post-CNC technical | analytics.md + blueprint.md + cnc.md + banvekythuat.png | Pass | CNC handoff and technical drawing show matching A/B/C-D/E1-E3/F/G parts, 3 mm material, 3.4 mm slots. |

## Validation Notes
- Generated images were copied into this product folder after built-in image generation.
- User review found the first `gioithieu.png` and `3d.png` were not strict enough on matching product details.
- Added `blueprint.md` as the locked product source of truth, regenerated `gioithieu.png` from that blueprint, then re-ran visual consistency validation.
- User review found `huongdan.png` still wrong; updated the prompt to use `latcat.png` and `3d.png` as strict references and regenerate the file.
- User requested a separate CNC-ready technical drawing and technical handoff document; added `cnc.md` and `banvekythuat.png` workflow.
- Added coordinate schedules to `cnc.md` so part sizes, slot/tab locations, and fold/score lines do not rely on shop guessing.
- The design is suitable as a concept/prototype plan for light to medium DIY use; real load capacity still needs physical testing with the chosen carton.
