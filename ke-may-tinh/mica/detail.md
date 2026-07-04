# Kệ Máy Tính Mica Detail

## Summary
- Product: Kệ nâng màn hình/laptop bằng mica có khay bàn phím trượt và hộc sau
- Output folder: `ke-may-tinh/mica`
- Material folder: `mica`
- Analysis file: `analytics.md`
- Blueprint file: `blueprint.md`
- CNC file: `cnc.md`
- Language for visible image text: Vietnamese
- Canonical material: mica/acrylic 5 mm, clear or frosted
- Canonical dimensions: 560 mm W x 300 mm D x 150 mm H
- Canonical structure: outer sleeve A/B/C/D + rear cubby floor G + E1-E3 standing on G + real sliding tray T0-T4 + runners R1-R2 + stop S

## Product Details
- Primary use: nâng màn hình/laptop nhẹ, cất bàn phím trong khay trượt thật và có hộc sau để đồ nhỏ.
- Visual style: mica trong/frosted, cạnh xanh nhẹ, ảnh sản phẩm vật liệu thật, không texture carton.
- Material-specific build: panel phẳng mica 5 mm cắt laser/CNC, slot-tab/finger-joint, keo acrylic hoặc vít M3 optional.
- Critical correction from R2: bỏ P1-P3; thêm G là tấm sàn hộc sau nối C-D, đặt dưới E1-E3 để đỡ lực và tạo hộc chứa.
- CNC handoff caveat: xưởng phải kiểm tra độ dày mica, kerf, runner friction và prototype-fit một bộ trước khi cắt hàng loạt.

## Required Output Files
| File | Purpose | Status |
|---|---|---|
| `analytics.md` | Phân tích vật liệu mica và physical design review | Done |
| `blueprint.md` | Bản thiết kế chuẩn R3 | Done |
| `cnc.md` | Thông số cắt CNC/laser cho xưởng | Done |
| `gioithieu.png` | Ảnh giới thiệu sản phẩm với hero render vật liệu thật | Done |
| `3d.png` | Ảnh render vật liệu thật của sản phẩm lắp hoàn chỉnh | Done |
| `kichthuoc.png` | Ảnh kích thước tổng thể | Done |
| `banvekythuat.png` | Ảnh bản vẽ kỹ thuật/CNC | Done |
| `latcat.png` | Ảnh mặt bằng cắt phẳng | Done |
| `huongdan.png` | Ảnh hướng dẫn lắp ráp | Done |

## Consistency Matrix
| Element | Analytics | Blueprint | CNC | Images must show |
|---|---|---|---|---|
| Material | Mica/acrylic 5 mm | Mica/acrylic 5 mm | Mica/acrylic 5 mm | Transparent/frosted rigid acrylic panels |
| Overall size | 560 x 300 x 150 mm | 560 x 300 x 150 mm | 560 x 300 x 150 mm | Same dimension labels |
| Outer sleeve | A/B/C/D/R/S | A/B/C/D/R/S | A/B/C/D/R/S | Top, side walls, rear wall, runners, stop |
| Rear cubby/support | G + E1-E3 | G + E1-E3 | G + E1-E3 | G spans C-D under E dividers |
| Tray module | T0-T4 | T0-T4 | T0-T4 | Real box tray, not loose keyboard |
| Removed parts | No P feet | No P feet | No P feet | Do not show P1-P3 |
| Joinery | Slot-tab, glue/vít | Slot 5.2 mm, no fold | Slot 5.2 mm, rounded ends | No fold/score; visible slot-tab/runners |

## Image Prompts

### `3d.png`
Create a photorealistic product render of the exact R3 acrylic/mica monitor riser, like a real catalog product photo on a white studio table. The product is made from transparent or frosted 5 mm acrylic panels with polished cyan-tinted edges and real thickness. It must show an outer sleeve made from flat panels: one top panel A, two full side walls C-D, one rear wall B. Show a real keyboard tray box partially pulled out from the front: bottom T0, side walls T1-T2, front lip T3 with pull notch, rear wall T4. Show visible side runners R1-R2 supporting the tray and a rear stop S. In the rear area, show one continuous horizontal shelf/floor panel G spanning from side wall C to side wall D under three vertical dividers E1-E3; E1-E3 stand on G and create small rear cubbies. Do not show P1/P2/P3 feet. The structure must look physically buildable, not decorative. No floating ribs, no loose keyboard under an open bay, no carton, no fold lines, no labels, no text, no extra drawers.

### `gioithieu.png`
Create a Vietnamese intro card using a photorealistic product render as the hero product image. Title: "KỆ MÁY TÍNH MICA". Bullets: "Khay bàn phím trượt thật", "Tấm G nối C-D chịu lực", "Có hộc sau chia ngăn", "Mica 5mm lắp slot-tab". The product image must match R3: outer sleeve, tray box partially pulled out, G shelf spanning C-D under E1-E3, runners R1-R2, stop S, no P feet. Do not use a schematic drawing as the main product image.

### `kichthuoc.png`
Create a technical dimension sheet in Vietnamese for the exact R3 product. Labels: overall 560 mm W, 300 mm D, 150 mm H; tray 500 mm W x 235 mm D x 45 mm H; bay 520 mm W; G 520 x 100 mm; mica 5 mm; slot 5.2 mm. Show front, side, and top views with outer sleeve, real tray, runners, rear stop, and G shelf under E1-E3.

### `banvekythuat.png`
Create a CNC-ready technical drawing board in Vietnamese for the exact R3 product. Include part table: A, B, C-D, G, E1-E3, R1-R2, S, T0-T4. Include material mica 5mm, slot 5.2mm, tolerance +/-0.3mm, kerf 0.15mm, runner clearance 10mm each side, no fold/score. Show tray box and outer sleeve separately. Do not include P1-P3.

### `latcat.png`
Create a flat CNC cut layout for 5 mm mica. Include every part: A top 560x300, B rear wall 520x145, C-D side walls 300x150, G rear cubby floor 520x100, E1-E3 ribs 90x95, R1-R2 runners 260x20, S stop 500x25, T0 tray bottom 500x235, T1-T2 tray sides 235x45, T3 front 500x45 with pull notch, T4 rear 500x35. Solid cut lines, rounded slots, no fold lines, no P parts.

### `huongdan.png`
Create a Vietnamese 6-step assembly guide for the exact R3 product. Steps: "1. Cắt part", "2. Lắp G vào C-D+B", "3. Gắn E1-E3 lên G", "4. Lắp sleeve + R1-R2", "5. Lắp tray T0-T4", "6. Trượt tray + gắn S". Final must match `3d.png`: outer sleeve, real tray box, runners, stop, G shelf under E1-E3. Do not show P feet.

## Validation Checklist
- [x] `analytics.md` exists before `blueprint.md`.
- [x] `blueprint.md` exists before image generation.
- [x] `blueprint.md` is derived from `analytics.md` and does not contradict it.
- [x] `cnc.md` exists before image generation and matches `analytics.md` and `blueprint.md`.
- [x] Physical design review passed before image generation: load path, lower supports, tray reality, G shelf, assembly access, and material limits are documented.
- [x] `3d.png` matches `analytics.md`: mica/acrylic rigid panels, G under E1-E3, no P feet, no fold/score, no floating supports.
- [x] `3d.png` matches `blueprint.md`: outer sleeve, real tray T0-T4, runners R1-R2, stop S, G shelf.
- [x] `3d.png` contains no undocumented 3D-only structural details.
- [x] `gioithieu.png` introduces the same product as `3d.png`.
- [x] `kichthuoc.png` labels the same locked dimensions and same part structure.
- [x] `banvekythuat.png` matches `cnc.md`: part counts, sizes, slot width, material, runner/stop/tray/G details.
- [x] `latcat.png` contains every CNC part needed to assemble the same product, with no P parts.
- [x] `huongdan.png` assembly steps are for rigid mica panels and build the real R3 tray-in-sleeve product.
- [x] Final manufacturing review passes: every visible structural element has a documented CNC part and matching connection.

## Review Log
| Stage | Files reviewed | Result | Notes / corrections |
|---|---|---|---|
| Physical design review | analytics.md + blueprint.md + cnc.md | PASS | R3 replaces P feet with G shelf spanning C-D under E1-E3; tray box, runners, rear stop, assembly sequence documented. |
| Post-3D pass 1 | analytics.md + 3d.png | PASS | Render uses rigid mica panels, real thickness, slot-tab logic, real tray box, and G support shelf under E1-E3. |
| Post-3D pass 2 | blueprint.md + 3d.png | PASS | 3D image follows R3: A/B/C/D sleeve, G rear shelf, E1-E3 dividers, T0-T4 tray, R1-R2 runners, S stop, no P feet. |
| Post-3D pass 3 | blueprint.md + cnc.md + 3d.png | PASS | Visible supports, tray, runners, stop, rear cubby floor, and dividers all map to documented CNC parts. |
| Post-CNC technical | analytics.md + blueprint.md + cnc.md + banvekythuat.png | PASS | Technical drawing and CNC handoff use the same R3 part set, dimensions, mica 5 mm, slot 5.2 mm, and no P1-P3 parts. |
