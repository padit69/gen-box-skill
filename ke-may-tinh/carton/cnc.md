# Kệ Máy Tính Carton CNC Cutting Specification

## Job Summary
- Product: Kệ nâng màn hình/laptop bằng carton
- Output folder: `ke-may-tinh/carton`
- Material folder: `carton`
- Source analysis: `analytics.md`
- Source blueprint: `blueprint.md`
- Units: millimeters (mm)
- Material: carton sóng đôi kraft nâu
- Material thickness: 3 mm
- Sheet size assumption: tối thiểu 900 x 600 mm cho 1 bộ; xưởng có thể nest lại theo khổ vật liệu thực tế
- Quantity: 1 bộ sản phẩm
- Revision: R1 demo

## Manufacturing Assumptions
- Cutting method: CNC knife cutter, laser cutter công suất thấp, hoặc plotter cutter phù hợp carton 3 mm
- Kerf: giả định 0.2 mm; xưởng cần hiệu chỉnh theo máy thực tế
- Dimensional tolerance: +/- 0.5 mm cho đường cắt ngoài; +/- 0.2 mm cho khe lắp
- Slot clearance: khe rộng 3.4 mm cho carton dày 3 mm
- Fold/score method: đường score/nét đứt không cắt xuyên, ưu tiên 35-50% độ dày vật liệu
- Joinery method: score/fold, tab-slot, glue/dán tùy chọn, lớp gia cường B
- Grain/flute direction: nếu có thể, đặt sóng carton chạy theo chiều sâu 240 mm của mặt kệ A để tăng độ cứng trước-sau

## Operation Legend
| Line type | Operation | Notes |
|---|---|---|
| Solid black | Through cut | Cắt xuyên vật liệu |
| Dashed black | Fold/score | Rạch/ép nếp gấp, không cắt rời |
| Light engraving | Part label | Khắc nhẹ A, B, C, D, E1-E3, F, G nếu cần |
| Hatched area | Glue/flap area | Vùng dán tùy chọn |

## Part Schedule
| Part | Name | Qty | Flat size | Finished size | Material | Operation | Notes |
|---|---|---:|---|---|---|---|---|
| A | Mặt kệ trên | 1 | 500 W x 240 D | 500 W x 240 D | Carton 3 mm | Through cut, slots, label | Bo nhẹ 4 góc R6; có khe nhận C-D và E1-E3 |
| B | Lớp gia cường mặt kệ | 1 | 480 W x 220 D | 480 W x 220 D | Carton 3 mm | Through cut, fold/score guide optional, label | Gắn/dán dưới A, lùi mép 10 mm mỗi bên |
| C | Chân hộp trái | 1 | 280 W x 200 H blank | 40 W x 240 D x 120 H | Carton 3 mm | Through cut, fold/score, slots, flaps, label | Gồm mặt chính 240 x 120, flaps 20-40 mm, tab khóa, mép dán tùy chọn |
| D | Chân hộp phải | 1 | 280 W x 200 H blank | 40 W x 240 D x 120 H | Carton 3 mm | Through cut, fold/score, slots, flaps, label | Đối xứng C |
| E1 | Gân chịu lực trái | 1 | 90 W x 220 H | 90 W x 220 D visual rib | Carton 3 mm | Through cut, slots, tabs, label | Tab trên vào A, khe nhận F |
| E2 | Gân chịu lực giữa | 1 | 90 W x 220 H | 90 W x 220 D visual rib | Carton 3 mm | Through cut, slots, tabs, label | Giống E1, đặt giữa |
| E3 | Gân chịu lực phải | 1 | 90 W x 220 H | 90 W x 220 D visual rib | Carton 3 mm | Through cut, slots, tabs, label | Giống E1, đặt phải |
| F | Thanh giằng sau | 1 | 420 W x 80 H | 420 W x 80 H | Carton 3 mm | Through cut, slots, side tabs, label | Luồn qua C-D và E1-E3 |
| G | Nêm chống võng tùy chọn | 2 | 100 W x 40 H | 100 W x 40 H | Carton 3 mm | Through cut, notch, label | Gắn dưới A/B nếu cần tăng độ cứng |

## Slot And Tab Schedule
| Joint | Slot size | Tab size | Clearance | Qty | Notes |
|---|---|---|---|---:|---|
| A to C-D top tabs | 3.4 W x 28 L | 3.0 T x 26 L x 10 D | 0.4 mm width | 4 | Hai khe mỗi bên, khóa chân hộp vào A |
| A to E1-E3 top tabs | 3.4 W x 32 L | 3.0 T x 30 L x 10 D | 0.4 mm width | 6 | Hai tab mỗi gân, chia đều theo chiều rộng |
| F to E1-E3 | 3.4 W x 45 L | 3.0 T x 43 L x 12 D | 0.4 mm width | 3 | F luồn qua khe đứng của ba gân |
| F to C-D | 3.4 W x 45 L | 3.0 T x 43 L x 12 D | 0.4 mm width | 2 | F khóa vào chân hộp hai bên |
| C-D box lock tabs | 3.4 W x 24 L | 3.0 T x 22 L x 10 D | 0.4 mm width | 4 | Khóa chân hộp sau khi gấp |
| G optional notch | 3.4 W x 18 L | 3.0 T x 16 L x 8 D | 0.4 mm width | 2 | Chỉ dùng khi cần nêm chống võng |

## Coordinate System
- Use the top-left corner of each flat part's bounding box as `(0,0)`.
- X increases to the right; Y increases downward.
- Dimensions are millimeters.
- Slot `W` is the narrow slot width for material thickness; slot `L` is slot length.
- Orientation `X` means the long side of the slot runs left-right; orientation `Y` means the long side runs top-bottom.

## Part A Coordinate Schedule
- Outline: rounded rectangle 500 W x 240 D, corner radius R6.
- Material: carton 3 mm.

| Feature | Center X | Center Y | Size | Orientation | Operation | Mate |
|---|---:|---:|---|---|---|---|
| A-SC1 | 25 | 35 | 28 L x 3.4 W | X | Through slot | C top tab |
| A-SC2 | 25 | 205 | 28 L x 3.4 W | X | Through slot | C top tab |
| A-SD1 | 475 | 35 | 28 L x 3.4 W | X | Through slot | D top tab |
| A-SD2 | 475 | 205 | 28 L x 3.4 W | X | Through slot | D top tab |
| A-SE1F | 170 | 65 | 32 L x 3.4 W | Y | Through slot | E1 front top tab |
| A-SE1R | 170 | 175 | 32 L x 3.4 W | Y | Through slot | E1 rear top tab |
| A-SE2F | 250 | 65 | 32 L x 3.4 W | Y | Through slot | E2 front top tab |
| A-SE2R | 250 | 175 | 32 L x 3.4 W | Y | Through slot | E2 rear top tab |
| A-SE3F | 330 | 65 | 32 L x 3.4 W | Y | Through slot | E3 front top tab |
| A-SE3R | 330 | 175 | 32 L x 3.4 W | Y | Through slot | E3 rear top tab |

## Part B Coordinate Schedule
- Outline: rounded rectangle 480 W x 220 D, corner radius R6.
- Place B centered under A with 10 mm inset from A on all sides.
- B may be glued under A after dry-fitting; cut clearance slots if tabs protrude below A.

| Feature | Center X | Center Y | Size | Orientation | Operation | Mate |
|---|---:|---:|---|---|---|---|
| B-CLEAR-C1 | 15 | 25 | 30 L x 4.0 W | X | Clearance cut | C tab clearance |
| B-CLEAR-C2 | 15 | 195 | 30 L x 4.0 W | X | Clearance cut | C tab clearance |
| B-CLEAR-D1 | 465 | 25 | 30 L x 4.0 W | X | Clearance cut | D tab clearance |
| B-CLEAR-D2 | 465 | 195 | 30 L x 4.0 W | X | Clearance cut | D tab clearance |
| B-CLEAR-E1F | 160 | 55 | 34 L x 4.0 W | Y | Clearance cut | E1 tab clearance |
| B-CLEAR-E1R | 160 | 165 | 34 L x 4.0 W | Y | Clearance cut | E1 tab clearance |
| B-CLEAR-E2F | 240 | 55 | 34 L x 4.0 W | Y | Clearance cut | E2 tab clearance |
| B-CLEAR-E2R | 240 | 165 | 34 L x 4.0 W | Y | Clearance cut | E2 tab clearance |
| B-CLEAR-E3F | 320 | 55 | 34 L x 4.0 W | Y | Clearance cut | E3 tab clearance |
| B-CLEAR-E3R | 320 | 165 | 34 L x 4.0 W | Y | Clearance cut | E3 tab clearance |

## Parts C-D Coordinate Schedule
- C and D are mirrored folded box-leg blanks.
- Finished leg: 40 W x 240 D x 120 H.
- Flat blank bounding box: 280 W x 200 H.
- Main visible side panel: 240 W x 120 H, placed from `(20,40)` to `(260,160)`.
- Top/bottom lock flaps: 40 mm depth; side glue/lock flaps: 20 mm width.

| Feature | X/Y position | Size | Operation | Notes |
|---|---|---|---|---|
| Outer blank | `(0,0)` to `(280,200)` | 280 x 200 | Through cut | Include rounded stress-relief corners R3 on tabs |
| Main side panel | `(20,40)` to `(260,160)` | 240 x 120 | Keep | Visible side face |
| Fold line top | y=40, x=20..260 | 240 long | Score | Top flap fold |
| Fold line bottom | y=160, x=20..260 | 240 long | Score | Bottom flap fold |
| Fold line left flap | x=20, y=40..160 | 120 long | Score | Side flap fold |
| Fold line right flap | x=260, y=40..160 | 120 long | Score | Side flap fold |
| Vertical side slots | x=82 and x=198, y=100 | 45 L x 3.4 W | Through slot, Y | Mate with F/end locking tabs |
| Top A tabs | x=70 and x=210, y=20 | 26 L x 10 D | Through cut tab | Mate with A-SC/A-SD slots |
| Box lock slots | x=70 and x=210, y=180 | 24 L x 3.4 W | Through slot | Mate with lock tabs |

## Parts E1-E3 Coordinate Schedule
- Three identical ribs.
- Outline: 90 W x 220 H.
- Use two top tabs for A and one central slot for F.

| Feature | Center/position | Size | Operation | Mate |
|---|---|---|---|---|
| Outer rib | `(0,0)` to `(90,220)` | 90 x 220 | Through cut | N/A |
| Top tab left | x=25, y=0..10 | 22 W x 10 D | Through cut | A slot |
| Top tab right | x=65, y=0..10 | 22 W x 10 D | Through cut | A slot |
| F slot | center x=45, center y=110 | 45 L x 3.4 W | Through slot, Y | F |
| Bottom relief notch left | x=20, y=208..220 | 16 W x 12 D | Through cut | Assembly relief |
| Bottom relief notch right | x=70, y=208..220 | 16 W x 12 D | Through cut | Assembly relief |

## Part F Coordinate Schedule
- Outline: 420 W x 80 H.
- Rear brace locks through C-D and E1-E3.

| Feature | Center X | Center Y | Size | Orientation | Operation | Mate |
|---|---:|---:|---|---|---|---|
| F-C | 10 | 40 | 45 L x 3.4 W | Y | Through slot | C side slot |
| F-E1 | 105 | 40 | 45 L x 3.4 W | Y | Through slot | E1 |
| F-E2 | 210 | 40 | 45 L x 3.4 W | Y | Through slot | E2 |
| F-E3 | 315 | 40 | 45 L x 3.4 W | Y | Through slot | E3 |
| F-D | 410 | 40 | 45 L x 3.4 W | Y | Through slot | D side slot |
| Side tab left | x=0..12, y=20..60 | 12 x 40 | Through cut | C lock |
| Side tab right | x=408..420, y=20..60 | 12 x 40 | Through cut | D lock |

## Part G Coordinate Schedule
- Optional wedge, qty 2.
- Outline: 100 W x 40 H trapezoid.
- Top notch mates with A/B underside if used.

| Feature | Center/position | Size | Operation | Notes |
|---|---|---|---|---|
| Outer wedge | 100 W x 40 H | trapezoid | Through cut | Top width 70, bottom width 100 |
| Top notch | center x=50, y=0..8 | 18 L x 3.4 W | Through cut | Optional lock |

## Cut Layout Notes
- Nesting: ưu tiên đặt A và B song song, C-D đối xứng, E1-E3 xếp cùng chiều, F nằm cạnh mép sheet dài.
- Minimum web between cuts: >= 6 mm giữa hai đường cắt gần nhau.
- Edge margin: >= 10 mm từ mép sheet tới đường cắt ngoài.
- Mirrored parts: D là bản đối xứng của C.
- Optional parts: G có thể bỏ nếu không cần gia cường thêm.
- Labeling: khắc nhẹ part ID ở mặt không lộ nhiều khi lắp.

## Assembly Reference
1. Cắt các part A, B, C, D, E1-E3, F, G theo nét liền.
2. Score/gấp C-D thành hai chân hộp, khóa tab đáy và tab bên.
3. Lắp E1-E3 vào F, tạo cụm gân chịu lực sau.
4. Gắn C-D và cụm E/F vào khe dưới mặt kệ A.
5. Gắn/dán B trực tiếp dưới A làm lớp gia cường; không dùng B như một kệ thứ hai.

## Quality Check
- Verify part count: A x1, B x1, C x1, D x1, E x3, F x1, G x2 optional.
- Verify slot width: 3.4 mm nominal for all carton 3 mm slots.
- Verify slot/tab pairs: mỗi tab của C-D/E/F/G phải có khe tương ứng theo bảng Slot And Tab Schedule.
- Verify fold direction: C-D phải gấp thành chân hộp 40 x 240 x 120 mm.
- Verify assembly fit: A phải nhận được 2 chân hộp và 3 gân giữa; F phải xuyên/khóa qua C-D và E1-E3.
- Verify final assembled product matches `3d.png`: một mặt kệ phẳng, hai chân hộp, ba gân trung tâm, một khoang bàn phím mở, không ngăn kéo, không kệ phụ.
- Prototype/load test notes: test với màn hình/laptop nhẹ trước; nếu võng mặt kệ, tăng lớp B hoặc dùng G.

## Shop Notes
- Open assumptions: Các vị trí khe trên A cần được CAD lại theo spacing thực tế: hai chân hộp nằm sát hai bên, ba gân chia đều trong khoang giữa.
- Questions for production: xác nhận khổ carton, hướng sóng, kerf máy, và kiểu score trước khi chạy hàng loạt.
- This Markdown file is a production handoff specification, not a final DXF/SVG. The shop should redraw CNC vectors from these dimensions and prototype-test one sample before batch cutting.
