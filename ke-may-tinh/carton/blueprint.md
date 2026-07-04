# Kệ Máy Tính Carton Blueprint

## Product Identity
- Product: Kệ nâng màn hình/laptop để bàn bằng carton
- Output folder: `ke-may-tinh/carton`
- Material folder: `carton`
- Analysis file: `analytics.md`
- Intended use: Nâng màn hình/laptop nhẹ và tạo khoang cất bàn phím bên dưới
- Language for visible text: Vietnamese
- CNC handoff file: `cnc.md`

## Material
- Material: Carton sóng đôi kraft nâu
- Thickness: 3 mm
- Finish/color: Nâu kraft tự nhiên, thấy vân giấy và sóng carton ở cạnh cắt
- Material behavior: Tấm mềm có thể score/gấp; cần gân và lớp gia cường để chống võng
- Slot clearance: 3.4 mm, gồm 3 mm vật liệu + 0.4 mm khe hở lắp
- Cut method assumptions: Cắt tay bằng dao rọc giấy hoặc laser/CNC nhẹ; gấp theo đường bế/nét đứt

## Canonical Geometry
- Overall dimensions: 500 mm W x 240 mm D x 120 mm H
- Overall silhouette: Kệ monitor riser ngang dài, mặt kệ phẳng, hai chân hộp ở trái/phải, khoang bàn phím mở phía trước, các gân chịu lực đứng bên trong
- Front view: Mặt kệ rộng 500 mm, hai chân hộp ngoài cùng, khoảng trống bàn phím 420 mm, ba gân đứng chia đều bên trong, có cạnh sóng carton lộ ở mặt kệ
- Side view: Sâu 240 mm, cao 120 mm, chân hộp dạng hộp chữ nhật, có khe tab-slot dọc trên thành bên
- Top view: Mặt kệ chữ nhật bo nhẹ góc, có các khe tab-slot gần hai bên và các khe nhận gân bên dưới
- Required visible features: 2 chân hộp, 3 gân chịu lực trung tâm, 1 thanh giằng sau, mặt kệ 2 lớp, tab-slot chữ nhật, khoang bàn phím bên dưới
- Forbidden variations: Không thêm ngăn kéo, không thêm nhiều tầng, không đổi sang dạng hộp kín, không đổi số chân/gân, không thay mặt kệ thành khay có viền cao, không đổi thành kệ nhiều ô.

## Structure
- Structural concept: Monitor riser bằng carton lắp ghép tab-slot, mặt kệ hai lớp, chân hộp chịu nén, gân đứng và thanh giằng sau chống võng/chống xoắn
- Material-specific design rationale: Thiết kế tận dụng score/fold, chân hộp và gân đứng vì carton chịu nén tốt theo vách nhưng dễ võng khi span dài.
- Supports / legs: 2 chân hộp trái/phải, mỗi chân 40 mm W x 240 mm D x 120 mm H sau khi gấp
- Compartments / shelves / drawers: 1 khoang bàn phím mở dưới mặt kệ, không có ngăn kéo
- Reinforcement: 3 gân đứng trung tâm, 1 thanh giằng sau, 1 lớp gia cường mặt kệ B
- Load path: Tải từ màn hình/laptop truyền xuống mặt kệ 2 lớp, qua gân đứng và chân hộp xuống mặt bàn

## Parts List
| Part | Name | Qty | Size | Function | Connections |
|---|---|---:|---|---|---|
| A | Mặt kệ trên | 1 | 500 x 240 mm | Bề mặt đặt màn hình/laptop | Nhận tab từ chân C-D và gân E1-E3 |
| B | Lớp gia cường mặt kệ | 1 | 480 x 220 mm | Tăng độ cứng mặt kệ | Dán/khóa dưới mặt A |
| C | Chân hộp trái | 1 | 40 x 240 x 120 mm sau khi gấp | Chịu lực bên trái | Tab vào A, nhận thanh giằng F |
| D | Chân hộp phải | 1 | 40 x 240 x 120 mm sau khi gấp | Chịu lực bên phải | Tab vào A, nhận thanh giằng F |
| E1-E3 | Gân chịu lực giữa | 3 | 220 x 90 mm mỗi gân | Chống võng mặt kệ | Tab vào A, khe nhận F |
| F | Thanh giằng sau | 1 | 420 x 80 mm | Khóa cụm chân và gân | Luồn qua C-D và E1-E3 |
| G | Nêm chống võng tùy chọn | 2 | 100 x 40 mm | Gia cường phụ | Gắn dưới mặt kệ nếu cần |

## Joinery And Cut Plan Rules
- Cut lines: Nét liền màu đen
- Fold lines: Nét đứt màu đen
- Tabs: Tab chữ nhật hoặc bo góc, đủ rộng để không rách carton
- Slots: Khe rộng 3.4 mm, dài theo tab tương ứng
- Glue flaps: Tùy chọn ở chân hộp C-D và lớp gia cường B
- Locks/stops: Tab đáy chân hộp và các khe trên A khóa cụm gân/chân

## Assembly Order
1. Cắt các chi tiết A, B, C, D, E1-E3, F, G theo nét liền.
2. Gấp chân hộp C-D theo nét đứt và khóa tab.
3. Lắp E1-E3 vào thanh giằng F.
4. Gắn cụm chân C-D và gân E1-E3 vào khe dưới mặt kệ A.
5. Lắp hoặc dán lớp gia cường B dưới mặt kệ A, kiểm tra mặt kệ phẳng.

## Image Consistency Anchors
- Every image must show the same 500 x 240 x 120 mm monitor riser with 2 side box legs, 3 center ribs, 1 open keyboard bay, 1 rear brace, and visible tab-slot construction.
- `gioithieu.png` must show a thumbnail of this exact riser: two side box legs, open keyboard bay, three center ribs, flat top shelf, no drawers.
- `3d.png` must show the assembled riser with monitor/laptop light load and keyboard underneath.
- `kichthuoc.png` must show 500 mm W, 240 mm D, 120 mm H, 420 mm keyboard bay, 3.4 mm slots, carton 3 mm.
- `banvekythuat.png` must show CNC-ready technical information: all part IDs, quantities, key dimensions, material 3 mm, slot width 3.4 mm, kerf/tolerance notes, and fold/cut operation legend matching `cnc.md`.
- `latcat.png` must show parts A, B, C, D, E1-E3, F, G with cut/fold/tab/slot rules above.
- `huongdan.png` must assemble those same parts into the same final riser.

## Manufacturing Consistency Requirement
- Every visible structural element in `3d.png` must trace to a part in `cnc.md`, `banvekythuat.png`, and `latcat.png`.
- Every part in `cnc.md` must have complete size, quantity, material thickness, and connection notes.
- Every slot must have a matching tab with compatible clearance.
- CNC-cut parts from `cnc.md` and `banvekythuat.png` must assemble into the same product shown in `3d.png`.
- Do not pass validation if a cutting shop would need to guess any structural dimension, part count, slot/tab location, or fold line.
