# Kệ Máy Tính Mica CNC Cutting Specification

## Job Summary
- Product: Kệ nâng màn hình/laptop bằng mica có khay bàn phím trượt và hộc sau
- Output folder: `ke-may-tinh/mica`
- Material folder: `mica`
- Source analysis: `analytics.md`
- Source blueprint: `blueprint.md`
- Units: millimeters (mm)
- Material: mica/acrylic sheet, clear or frosted
- Material thickness: 5 mm
- Sheet size assumption: tối thiểu 1200 x 900 mm cho 1 bộ; xưởng có thể nest lại theo khổ mica thực tế
- Quantity: 1 bộ sản phẩm
- Revision: R3 continuous rear cubby floor

## Manufacturing Assumptions
- Cutting method: laser cut acrylic hoặc CNC router acrylic
- Kerf: giả định 0.15 mm laser; xưởng cần hiệu chỉnh theo máy thực tế
- Dimensional tolerance: +/- 0.3 mm cho đường cắt ngoài; +/- 0.15 mm cho khe lắp
- Slot clearance: khe rộng 5.2 mm cho mica 5 mm; tăng lên 5.3-5.5 mm nếu fit quá chặt
- Fold/score method: không dùng fold/score cho mica
- Joinery method: slot-tab/finger-joint, acrylic solvent glue, vít M3 optional cho runners/stop
- Inside corner relief: bo góc trong R2-R3 hoặc dogbone nếu dùng CNC router
- Tray clearance: khoang trong 520 W; tray ngoài 500 W; clearance ngang 10 mm mỗi bên; dọc 5-8 mm

## Operation Legend
| Line type | Operation | Notes |
|---|---|---|
| Solid black | Through cut | Cắt xuyên mica |
| Dashed black | Reference centerline only | Không score/fold |
| Light engraving | Part label | Khắc nhẹ part ID |
| Small circle | Drill/cut hole | Lỗ M3 optional |

## Part Schedule
| Part | Name | Qty | Flat size | Material | Operation | Notes |
|---|---|---:|---|---|---|---|
| A | Mặt kệ trên | 1 | 560 W x 300 D | Mica 5 mm | Through cut, rounded slots, M3 optional | Nhận C-D, B, E1-E3 |
| B | Vách sau khung ngoài | 1 | 520 W x 145 H | Mica 5 mm | Through cut, tabs/slots | Chạm bàn, khóa C-D/G/E |
| C | Vách hông trái | 1 | 300 D x 150 H | Mica 5 mm | Through cut, slots, M3 optional | Chạm bàn, giữ R1 và G |
| D | Vách hông phải | 1 | 300 D x 150 H | Mica 5 mm | Through cut, slots, M3 optional | Chạm bàn, giữ R2 và G |
| G | Tấm sàn hộc sau nối C-D | 1 | 520 W x 100 D | Mica 5 mm | Through cut, slots | Đỡ E1-E3, tạo hộc sau |
| E1 | Vách/gân hộc sau trái | 1 | 90 D x 95 H | Mica 5 mm | Through cut, tabs | Đỡ top, cắm vào G |
| E2 | Vách/gân hộc sau giữa | 1 | 90 D x 95 H | Mica 5 mm | Through cut, tabs | Đỡ top, cắm vào G |
| E3 | Vách/gân hộc sau phải | 1 | 90 D x 95 H | Mica 5 mm | Through cut, tabs | Đỡ top, cắm vào G |
| R1 | Runner trái | 1 | 260 D x 20 H | Mica 5 mm | Through cut, M3 holes optional | Đỡ T1/T0 bên trái |
| R2 | Runner phải | 1 | 260 D x 20 H | Mica 5 mm | Through cut, M3 holes optional | Đỡ T2/T0 bên phải |
| S | Stop sau khay | 1 | 500 W x 25 H | Mica 5 mm | Through cut, M3 holes optional | Lắp sau cùng/removable |
| T0 | Đáy khay | 1 | 500 W x 235 D | Mica 5 mm | Through cut, slots | Đỡ bàn phím |
| T1 | Thành khay trái | 1 | 235 D x 45 H | Mica 5 mm | Through cut, tabs | Chạy trên R1 |
| T2 | Thành khay phải | 1 | 235 D x 45 H | Mica 5 mm | Through cut, tabs | Chạy trên R2 |
| T3 | Mặt trước khay | 1 | 500 W x 45 H | Mica 5 mm | Through cut, pull notch | Tay kéo/front lip |
| T4 | Mặt sau khay | 1 | 500 W x 35 H | Mica 5 mm | Through cut, tabs | Chặn bàn phím |
| M | Lỗ/vít optional | 12 | dia 3.2 | N/A | Hole cut/drill | Runners/stop |

## Slot And Tab Schedule
| Joint | Slot size | Tab size | Clearance | Qty | Notes |
|---|---|---|---|---:|---|
| A to C-D | 5.2 W x 32 L | 5.0 T x 30 L x 10 D | 0.2 mm width | 4 | Hai tab mỗi side wall |
| A to B | 5.2 W x 34 L | 5.0 T x 32 L x 10 D | 0.2 mm width | 4 | Rear wall into top |
| A to E1-E3 | 5.2 W x 28 L | 5.0 T x 26 L x 9 D | 0.2 mm width | 6 | Hai tab mỗi rear divider |
| B to C-D | 5.2 W x 35 L | 5.0 T x 33 L x 10 D | 0.2 mm width | 4 | Rear frame corners |
| B to G | 5.2 W x 34 L | 5.0 T x 32 L x 9 D | 0.2 mm width | 4 | G rear edge locks into B |
| B to E1-E3 | 5.2 W x 30 L | 5.0 T x 28 L x 9 D | 0.2 mm width | 3 | Rear divider alignment |
| G to C-D | 5.2 W x 32 L | 5.0 T x 30 L x 9 D | 0.2 mm width | 4 | G side tabs into C-D |
| E1-E3 to G | 5.2 W x 35 L | 5.0 T x 32 L x 9 D | 0.2 mm width | 6 | E bottom tabs into G |
| R1-R2 to C-D | 5.2 W x 28 L or M3 | 5.0 T x 26 L x 8 D | 0.2 mm width | 4 | Glue/vít recommended |
| T0 to T1-T2 | 5.2 W x 28 L | 5.0 T x 26 L x 8 D | 0.2 mm width | 6 | Tray side walls |
| T0 to T3-T4 | 5.2 W x 32 L | 5.0 T x 30 L x 8 D | 0.2 mm width | 6 | Tray front/rear |
| Optional M3 holes | dia 3.2 | M3 screw | 0.2 mm hole clearance | 12 | Runners/stop removable |

## Coordinate System
- Use the top-left corner of each flat part's bounding box as `(0,0)`.
- X increases to the right; Y increases downward.
- Dimensions are millimeters.
- Slot `W` is the narrow slot width for material thickness; slot `L` is slot length.

## Key Coordinate Schedule

### Part A - Top 560 x 300
- Outline: rounded rectangle 560 W x 300 D, corner radius R8.
- Slots C-D: x=30 and x=530; y=45 and y=255; slot 32 L x 5.2 W, orientation X.
- Slots B: x=120, 220, 340, 440; y=282; slot 34 L x 5.2 W, orientation X.
- Slots E1-E3: x=160, 280, 400; y=220 and y=275; slot 28 L x 5.2 W, orientation Y.
- Optional M3 holes: x=40/520, y=40/260, dia 3.2.

### Parts C-D - Side Walls 300 x 150
- Outline: 300 D x 150 H, corner radius R6.
- Top tabs: x=55 and x=245, y=0..10, tab 30 L x 10 D.
- Rear B slots: center x=275, y=55 and y=115, slot 35 L x 5.2 W, orientation Y.
- G shelf slots: center x=210 and x=265, y=78, slot 32 L x 5.2 W.
- Runner R slots or M3 holes: R centerline at y=70; x=65 and x=235, slot 28 L x 5.2 W or M3 holes dia 3.2.
- Stop S optional holes: x=275, y=85, dia 3.2.

### Part B - Rear Wall 520 x 145
- Outline: 520 W x 145 H, corner radius R6.
- Top tabs: x=70, 190, 330, 450, y=0..10, tab 32 L x 10 D.
- G rear edge slots: x=90, 190, 330, 430; center y=88; slot 34 L x 5.2 W.
- E slots: center x=140, 260, 380; center y=55; slot 30 L x 5.2 W, orientation Y.

### Part G - Rear Cubby Floor 520 x 100
- Outline: 520 W x 100 D, corner radius R6.
- Side tabs to C-D: x=0..10 and x=510..520, y=25 and y=75.
- Rear tabs to B: x=90, 190, 330, 430; y=90..100, tab 32 L x 10 D.
- E bottom slots: center x=140, 260, 380; y=45 and y=75; slot 35 L x 5.2 W.

### Parts E1-E3 - Rear Dividers 90 x 95
- Outline: 90 D x 95 H, corner radius R4.
- Top tabs: x=25 and x=65, y=0..9, tab 26 L x 9 D.
- Rear tab/slot to B: center x=72, y=42, slot/tab 28 L x 5.2 W.
- Bottom tabs to G: x=25 and x=65, y=86..95, tab 32 L x 9 D.

### Parts R1-R2 - Runners 260 x 20
- Outline: 260 D x 20 H, corner radius R3.
- Optional M3 holes: x=35 and x=225, y=10, dia 3.2.
- If tabbed instead of screwed, add two 26 x 8 tabs matching C-D runner slots.

### Part S - Rear Stop 500 x 25
- Outline: 500 W x 25 H, corner radius R3.
- Optional M3 holes: x=35 and x=465, y=12.5, dia 3.2.

### Tray Parts T0-T4
- T0 bottom: 500 W x 235 D, corner radius R6; side slots at x=18 and x=482, y=55/120/190; front/rear slots at y=20 and y=215.
- T1-T2 side walls: 235 D x 45 H; bottom tabs at x=45/120/195; front/rear tabs at x=0..8 and x=227..235.
- T3 front: 500 W x 45 H; pull notch centered x=250, top semicircle 70 W x 18 D; bottom tabs into T0.
- T4 rear: 500 W x 35 H; bottom tabs into T0.

## Cut Layout Notes
- Nesting: A and T0 are largest parts; place first. Keep G, B and long strips R/S/T3/T4 parallel to sheet edge.
- Minimum web between cuts: >= 6 mm.
- Edge margin: >= 10 mm from sheet edge.
- Mirrored parts: D mirrors C; T2 mirrors T1; E1-E3 identical.
- Removed parts: R3 does not use P1-P3 feet.
- Optional parts: M3 holes optional but recommended for R1-R2 and removable S.
- Labeling: engrave part IDs on hidden corners.

## Assembly Reference
1. Cut all parts A, B, C-D, G, E1-E3, R1-R2, S, T0-T4; deburr and polish edges.
2. Install G into C-D and B to create the rear cubby floor/connector.
3. Insert E1-E3 into G and B, then connect to top A.
4. Assemble C-D/B/G/E into A, checking C-D/B bottom edges touch the table.
5. Install R1-R2 on inner C-D; verify parallel runner height.
6. Assemble tray T0-T4 into a shallow box; insert tray from the front; install S after insertion or leave S removable with screws.

## Quality Check
- Verify part count: A x1, B x1, C-D x2, G x1, E x3, R x2, S x1, T0-T4 x1 each, M3 optional.
- Verify no P1-P3 feet are used in R3.
- Verify slot width: 5.2 mm nominal for mica 5 mm laser-cut.
- Verify rounded slot ends: all slot ends R2-R3.
- Verify no fold/score operations are used as structural joints.
- Verify load path: A -> C-D/B/table and A -> E -> G -> C-D/B/table; tray -> T1-T2 -> R1-R2 -> C-D/table.
- Verify G support: G spans C to D, locks into B, and receives E1-E3 bottom tabs.
- Verify tray sleeve/runner/stop: R1-R2 parallel, S removable or installed after tray insertion, tray clearance 10 mm each side.
- Verify slot/tab pairs: every tab/slot has a matching mate and compatible clearance.
- Verify assembly access: tray can be inserted before S is fixed.
- Verify final product matches `3d.png`: outer sleeve, sliding tray box, rear G cubby floor with E dividers, runners, stop, no floating supports.
- Prototype/load test notes: test one sample with actual acrylic thickness and keyboard load before batch cutting.

## Shop Notes
- Open assumptions: Use 5 mm mica; adjust slot width if sheet is 4.8 or 5.2 mm.
- Questions for production: confirm clear/frosted finish, laser kerf, edge polishing, glue vs screw fixation, runner friction target.
- This Markdown file is a production handoff specification, not a final DXF/SVG. The shop should redraw CNC vectors from these dimensions and prototype-test one sample before batch cutting.
