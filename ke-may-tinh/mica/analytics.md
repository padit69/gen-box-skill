# Kệ Máy Tính Mica Analysis

## Request Summary
- Product: Kệ nâng màn hình/laptop để bàn có khay bàn phím trượt và hộc sau
- Material folder: `mica`
- Requested material: Mica/acrylic sheet
- Use case: Nâng màn hình/laptop nhẹ, cất bàn phím trong khay trượt thật, đồng thời có hộc sau chia ngăn để đồ nhỏ.
- Target user: Xưởng laser/CNC mica và người dùng cần sản phẩm lắp được từ panel phẳng, đúng cấu trúc vật lý.

## Material Properties
- Material behavior: Mica/acrylic là tấm cứng, không gấp, cạnh cắt trong/bóng, chịu nén tốt theo vách đứng nhưng dễ nứt tại góc trong và khe hẹp.
- Typical thickness: 5 mm cho top/khung chịu lực của kệ màn hình nhẹ; cùng độ dày dùng cho demo để CNC dễ đồng bộ.
- Flexibility: Rất thấp; không dùng score/fold.
- Strength/stiffness: Tốt hơn carton, nhưng top rộng 560 mm cần side walls, rear wall và gân sau có điểm tựa liên tục.
- Brittleness/tear risk: Cần bo slot R2-R3, tab đủ rộng, không ép press-fit quá chặt.
- Surface/edge behavior: Trong suốt hoặc frosted; cạnh laser có thể bóng, cạnh CNC cần đánh bóng.
- Suitable manufacturing methods: Laser cut acrylic, CNC router acrylic, khoan M3, keo acrylic solvent, vít/standoff optional.

## Design Implications
- Recommended structural approach: Khung ngoài dạng sleeve cứng gồm top A, side walls C-D, rear wall B, tray runners R1-R2, stop S; khay bàn phím là module hộp riêng T0-T4 lồng vào; E1-E3 là vách/gân chia hộc sau, cắm xuống tấm đáy hộc G nối từ C sang D.
- Joinery options: Slot-tab bo góc, finger joints ngắn, keo acrylic ở cạnh tiếp xúc, vít M3 optional tại side walls/runners/stop.
- Reinforcement strategy: Top A được đỡ bởi C-D, B và E1-E3; E1-E3 không treo từ top mà truyền lực xuống G; G truyền lực sang C-D/B và đồng thời tạo hộc chứa đồ sau.
- Load path strategy: Tải màn hình đi từ A xuống C-D, B, E1-E3, rồi xuống G, C-D/B và mặt bàn; tải bàn phím đi từ tray T0 xuống side tray walls T1-T2, chạy trên runners R1-R2, truyền vào C-D.
- Minimum feature size: Slot >= 5.2 mm cho mica 5 mm, tab rộng >= 20 mm, khoảng cách khe tới mép >= 10 mm, bo góc trong R2-R3.
- Clearance/tolerance approach: Slot 5.2 mm cho acrylic 5 mm; khay bàn phím rộng 500 mm trong khoang 520 mm, clearance ngang 10 mm mỗi bên; clearance trượt dọc 5-8 mm.
- What this material should avoid: Không fold/score, không gân chịu lực treo lơ lửng, không gọi khoảng trống bàn phím là ngăn kéo, không khay trượt thiếu đáy/thành/ray/stop.

## Architecture Decision
- Selected architecture: Kệ mica 560 W x 300 D x 150 H gồm outer sleeve, khay bàn phím trượt dạng hộp lồng vào, và hộc sau chia bởi E1-E3 trên tấm đáy G nối C-D.
- Why this architecture fits this material: Mica phù hợp panel rời cắt laser; tấm G liên tục cứng hơn 3 chân P rời, đỡ E1-E3 ổn định hơn, giảm số part nhỏ và tận dụng thành hộc chứa đồ.
- Alternatives rejected:
  - E1-E3 treo dưới top không có đỡ dưới: không có load path thật.
  - Ba chân P rời cho E1-E3: lắp được nhưng chưa tối ưu; nhiều part nhỏ và không tạo thành hộc chứa đồ.
  - Chỉ đặt bàn phím vào khoang trống rồi gọi là khay: thiếu tray, runner, stop và clearance.
- Expected assembly method: Cắt panel; lắp G vào C-D/B; lắp E1-E3 vào G và A/B; lắp outer sleeve; gắn R1-R2; lắp tray T0-T4; trượt tray vào sleeve và gắn stop S.

## Physical Feasibility Review
- Load path: PASS. A truyền lực xuống C-D/B và E1-E3; E1-E3 cắm xuống G; G khóa vào C-D/B; C-D/B chạm bàn.
- Lower bearing/support points: PASS. C-D và B chạm bàn; E1-E3 không chạm bàn trực tiếp nhưng có lower bearing path qua G sang C-D/B.
- Drawer/tray/shelf reality check: PASS. Có outer sleeve/frame, inner tray/box, bottom panel, side walls, front lip/pull notch, rear wall, runner surfaces và rear stop. G là tấm sàn hộc sau thật, không phải chi tiết trang trí.
- Assembly access and sequence feasibility: PASS. Tray được lắp riêng rồi trượt vào từ mặt trước; stop S lắp sau hoặc bắt vít tháo được để không chặn đường lắp.
- Material limit checks: PASS with prototype. Slot 5.2 mm, tab >= 20 mm, edge distance >= 10 mm, slot ends rounded.
- Required redesign before images: R3 thay P1-P3 bằng G; mọi ảnh phải bám đúng cấu trúc này.
- Review result: PASS for R3 demo, with shop note to prototype-fit one set and adjust slot/runner clearance to actual acrylic thickness and kerf.

## Risk Review
- Fabrication risks: Kerf làm slot quá chặt/lỏng; runner không song song; G hoặc E nứt tại slot nếu bo góc kém.
- Assembly risks: Lắp cưỡng bức làm mẻ tab; keo lem trên mica trong; stop lắp sớm làm tray không đưa vào được.
- Load/use risks: Top 560 mm có thể võng nếu đặt màn hình nặng; tray 500 mm rộng có thể võng nếu đặt vật nặng; G cần khóa chắc vào C-D/B.
- Mitigations: Dùng mica 5 mm; G nối C-D làm sàn hộc và đỡ E; B rear wall; runners R1-R2; stop S tháo/lắp sau; prototype-fit trước khi cắt loạt.

## Handoff To Blueprint
- Material: Mica/acrylic trong hoặc frosted
- Thickness: 5 mm
- Joinery: Slot-tab/finger-joint, acrylic solvent glue, vít M3 optional
- Required parts: A, B, C, D, G, E1, E2, E3, R1, R2, S, T0, T1, T2, T3, T4
- Key dimensions to lock: Overall 560 x 300 x 150 mm; tray 500 x 235 x 45 mm; clear bay 520 W; G 520 x 100 mm; runners 260 x 20 mm; slot 5.2 mm.
- Validation focus: Không có support treo; E1-E3 phải cắm xuống G; khay bàn phím phải là hộp lồng vào sleeve; mọi ảnh, CNC và hướng dẫn phải cùng part set R3.
