# Kệ Máy Tính Mica Blueprint

## Product Identity
- Product: Kệ nâng màn hình/laptop bằng mica có khay bàn phím trượt và hộc sau
- Output folder: `ke-may-tinh/mica`
- Material folder: `mica`
- Analysis file: `analytics.md`
- Intended use: Nâng màn hình/laptop nhẹ, cất bàn phím trong khay trượt thật và tạo hộc sau để đồ nhỏ
- Language for visible text: Vietnamese

## Material
- Material: Mica/acrylic trong hoặc frosted
- Thickness: 5 mm
- Finish/color: Trong suốt hơi xanh cạnh cắt hoặc frosted trắng mờ; mép đánh bóng/laser polished
- Material behavior: Tấm cứng, không gấp, cần panel rời, khe bo góc và slot-tab/finger-joint; dễ nứt tại góc trong nếu không relief.
- Slot clearance: 5.2 mm slot width cho mica 5 mm khi laser chính xác; tăng lên 5.3-5.5 mm nếu CNC router hoặc sheet dày sai số.
- Cut method assumptions: Laser cut hoặc CNC router acrylic, bo góc trong R2-R3, vít M3 optional.

## Canonical Geometry
- Overall dimensions: 560 mm W x 300 mm D x 150 mm H
- Outer frame/sleeve: A top panel, C-D side walls, B rear wall, G rear cubby floor/connector, R1-R2 side runners, S rear stop.
- Sliding tray dimensions: 500 mm W x 235 mm D x 45 mm H; tray sits inside a 520 mm W bay with side clearance.
- Rear cubby/support: G is a 520 mm W x 100 mm D panel spanning C to D under E1-E3; E1-E3 tab into G to form divided rear cubbies.
- Front view: Top A rộng 560 mm; side walls C-D cao 150 mm; tray front T3 rộng 500 mm có pull notch; E1-E3 đứng trên G phía sau tray.
- Side view: Sâu 300 mm; tray trượt ở nửa dưới; runner R nằm bên trong side wall; G là shelf/floor sau phía trên tray; rear wall B khóa sau.
- Top view: A là hình chữ nhật bo góc; tray T0 nằm dưới và có thể kéo ra phía trước; G và E1-E3 nằm ở vùng sau làm hộc.
- Required visible features: Outer sleeve, real sliding tray box, side runners, rear stop, rear cubby floor G, three dividers/support ribs E1-E3 standing on G, no fold/score, no floating supports.
- Forbidden variations: Không dùng P1-P3 trong R3; không gọi khoang trống là ngăn kéo; không dùng gân treo không có G; không thêm ngăn kéo khác; không đổi sang carton/folded structure.

## Structure
- Structural concept: Kệ monitor riser bằng panel mica rời; khung ngoài chịu lực, khay bàn phím là hộp trượt lồng vào sleeve, hộc sau dùng G+E1-E3.
- Material-specific design rationale: Mica không gấp được nên body, tray và hộc sau đều là panel phẳng; G liên tục nối C-D giúp tối ưu hơn các chân P rời.
- Supports / legs: C-D là side walls chạm bàn; B rear wall chạm bàn; G khóa vào C-D/B; E1-E3 là dividers/support ribs cắm vào G và A/B.
- Compartments / shelves / drawers: 1 khay bàn phím trượt thật gồm T0-T4; 1 hộc sau/shelf G chia bởi E1-E3.
- Reinforcement: B rear wall, G rear cubby floor/connector, E1-E3 dividers, R1-R2 side runners, S rear stop.
- Load path: A -> C-D/B/table and A -> E1-E3 -> G -> C-D/B -> table; tray T0 -> T1-T2 -> R1-R2 -> C-D/table.
- Lower bearing points / feet / base rails: C-D and B have full bottom edges on table; E1-E3 lower bearing path is G, not P feet; G slots into C-D/B.
- Drawer/tray module if any: Required. T0-T4 form a nested tray box with side clearance, front pull notch, rear wall, and rear stop S.
- Assembly feasibility notes: Install S after tray insertion or make S removable with M3 screws; otherwise stop can block tray installation.

## Parts List
| Part | Name | Qty | Size | Function | Connections |
|---|---|---:|---|---|---|
| A | Mặt kệ trên | 1 | 560 x 300 mm | Bề mặt đặt màn hình/laptop | Nhận tab từ C-D, B, E1-E3 |
| B | Vách sau khung ngoài | 1 | 520 x 145 mm | Khóa khung sau và đỡ top | Tab vào A/C-D/G; chạm bàn |
| C | Vách hông trái | 1 | 300 x 150 mm | Side wall và chân trái | Tab vào A/B/G; giữ runner R1 |
| D | Vách hông phải | 1 | 300 x 150 mm | Side wall và chân phải | Tab vào A/B/G; giữ runner R2 |
| G | Tấm sàn hộc sau nối C-D | 1 | 520 x 100 mm | Đỡ E1-E3 và tạo hộc sau | Tab vào C-D/B; nhận E1-E3 |
| E1-E3 | Gân/vách chia hộc sau | 3 | 90 x 95 mm | Đỡ top và chia hộc | Tab vào A/B/G |
| R1-R2 | Ray/runner khay | 2 | 260 x 20 mm | Đỡ và dẫn hướng tray | Gắn vào C-D bằng tab/keo/vít |
| S | Stop sau khay | 1 | 500 x 25 mm | Chặn tray đi quá sâu | Gắn/removable vào C-D hoặc B |
| T0 | Đáy khay bàn phím | 1 | 500 x 235 mm | Đỡ bàn phím | Nhận T1-T4 |
| T1 | Thành khay trái | 1 | 235 x 45 mm | Dẫn hướng/giữ keyboard | Tab vào T0/T3/T4 |
| T2 | Thành khay phải | 1 | 235 x 45 mm | Dẫn hướng/giữ keyboard | Tab vào T0/T3/T4 |
| T3 | Mặt trước khay | 1 | 500 x 45 mm | Tay kéo/front lip | Tab vào T0/T1/T2; pull notch |
| T4 | Mặt sau khay | 1 | 500 x 35 mm | Chặn keyboard phía sau | Tab vào T0/T1/T2 |
| M | Lỗ/vít optional | 12 | M3 | Cố định runners/stop | Qua C-D/R/S |

## Joinery And Cut Plan Rules
- Cut lines: Nét liền màu đen.
- Fold lines: Không dùng fold/score cho mica.
- Tabs: Tab rộng 20-35 mm, sâu 8-10 mm, bo góc R2.
- Slots: Khe rộng 5.2 mm, bo đầu slot R2-R3; tăng khe nếu máy/nhựa sai số.
- Glue flaps: Không dùng glue flap; dùng cạnh keo acrylic hoặc vít M3 optional.
- Locks/stops: Slot-tab, G connector shelf, runner R1-R2, rear stop S removable, pull notch trên T3.

## Assembly Order
1. Cắt A, B, C-D, G, E1-E3, R1-R2, S, T0-T4.
2. Lắp G vào B và C-D để tạo sàn hộc sau nối từ C sang D.
3. Lắp E1-E3 vào G, sau đó khóa E vào A/B.
4. Lắp A với C-D/B/G/E thành outer sleeve; bảo đảm C-D/B chạm mặt bàn.
5. Gắn R1-R2 vào mặt trong C-D, kiểm tra song song và cao bằng nhau.
6. Lắp tray box T0-T4, trượt tray vào sleeve từ mặt trước, lắp S sau cùng hoặc bắt vít removable.

## Image Consistency Anchors
- Every image must show the same 560 x 300 x 150 mm mica monitor riser with outer sleeve, real sliding keyboard tray, side runners, rear stop, and G rear cubby shelf under E1-E3.
- `gioithieu.png` must show the actual tray-front product and rear cubby/divider support, not a loose keyboard under an open bay.
- `3d.png` must show tray partially pulled out, visible front lip T3, side runner logic, G shelf, E1-E3 standing on G, and no P feet.
- `kichthuoc.png` must show 560 W, 300 D, 150 H, tray 500 W x 235 D x 45 H, G 520 x 100, mica 5 mm, slot 5.2 mm.
- `banvekythuat.png` must show CNC-ready part table: A, B, C-D, G, E1-E3, R1-R2, S, T0-T4.
- `latcat.png` must contain every part needed for outer sleeve, G shelf and inner tray; no P1-P3 parts.
- `huongdan.png` must assemble G first, then E1-E3 on G, then sleeve, runners, tray and stop.

## Manufacturing Consistency Requirement
- Every visible structural element in `3d.png` must trace to a part in `cnc.md`, `banvekythuat.png`, and `latcat.png`.
- Every support part has a lower bearing path: C-D/B bottom edges, and E1-E3 through G to C-D/B.
- The tray is a real nested module: T0 bottom, T1-T2 sides, T3 front, T4 rear, R1-R2 runners, S stop.
- Every part in `cnc.md` must have complete size, quantity, material thickness, operation type, and connection notes.
- CNC-cut parts from `cnc.md` and `banvekythuat.png` must assemble into the same product shown in `3d.png`.
- Do not pass validation if the shop must guess any structural dimension, tray clearance, G position, runner position, stop position, or assembly order.
