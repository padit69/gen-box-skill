# Kệ Máy Tính Carton Analysis

## Request Summary
- Product: Kệ nâng màn hình/laptop để bàn
- Material folder: `carton`
- Requested material: Carton sóng đôi kraft
- Use case: Nâng màn hình/laptop nhẹ và tạo khoang cất bàn phím bên dưới
- Target user: Người dùng DIY, xưởng cắt carton/CNC knife/laser nhẹ

## Material Properties
- Material behavior: Tấm mềm tương đối, có thể gấp/score, dễ bị võng nếu span dài không gia cường.
- Typical thickness: 3 mm cho sản phẩm để bàn chịu lực nhẹ-trung bình.
- Flexibility: Có thể gấp theo đường score, nhưng không chịu uốn liên tục ở tab nhỏ.
- Strength/stiffness: Chịu nén tốt theo cạnh sóng và khi dùng hộp/gân; mặt phẳng dài cần lớp đôi hoặc gân.
- Brittleness/tear risk: Tab hẹp dễ rách; khe quá chặt làm bung sóng carton.
- Surface/edge behavior: Cạnh cắt lộ sóng, cần tránh khe sát mép.
- Suitable manufacturing methods: CNC knife, laser công suất thấp, plotter cutter, score line, glue flap.

## Design Implications
- Recommended structural approach: Mặt kệ 2 lớp + hai chân hộp + ba gân chịu lực + thanh giằng sau.
- Joinery options: Score/fold, tab-slot rộng, glue flap tùy chọn, lớp dán gia cường.
- Reinforcement strategy: B làm lớp gia cường dưới A; E1-E3 chống võng; F chống xoắn và khóa chân/gân.
- Load path strategy: Tải truyền từ mặt A/B xuống E1-E3 và hai chân hộp C-D, rồi xuống mặt bàn.
- Minimum feature size: Tab nên rộng >= 20 mm; khe cách mép >= 10 mm; web giữa khe >= 6 mm.
- Clearance/tolerance approach: Carton 3 mm dùng khe 3.4 mm, clearance 0.4 mm để lắp không xé vật liệu.
- What this material should avoid: Không dùng tab quá nhỏ, không để mặt kệ span dài không gân, không dùng khe sát mép, không dùng thiết kế yêu cầu gập qua panel cứng.

## Architecture Decision
- Selected architecture: Monitor riser dạng mặt phẳng 2 lớp, 2 chân hộp, 3 gân giữa, 1 thanh giằng sau, tab-slot và glue tùy chọn.
- Why this architecture fits this material: Carton tận dụng tốt hình hộp và gân đứng để tăng độ cứng; score/fold giúp giảm số part; tab-slot dễ lắp DIY.
- Alternatives rejected:
  - Dạng 2 tấm chân đơn giản: dễ võng mặt kệ.
  - Dạng ngăn kéo: tăng ma sát, khó chính xác với carton 3 mm.
  - Dạng acrylic panel rigid: không phù hợp vì carton cần fold/gia cường mềm.
- Expected assembly method: Cắt/score, gấp C-D, lắp E1-E3 vào F, gắn cụm dưới A, dán/gắn B dưới A.

## Risk Review
- Fabrication risks: Kerf máy làm khe lỏng/chặt; score quá sâu làm đứt vật liệu.
- Assembly risks: Lắp cưỡng bức có thể rách khe; B nếu dán lệch có thể cấn tab.
- Load/use risks: Mặt kệ có thể võng nếu đặt màn hình nặng; carton nhạy ẩm.
- Mitigations: Khe 3.4 mm, mặt A/B hai lớp, 3 gân giữa, tùy chọn G, prototype-load test trước sản xuất.

## Handoff To Blueprint
- Material: Carton sóng đôi kraft nâu
- Thickness: 3 mm
- Joinery: Score/fold, tab-slot, glue/dán tùy chọn, gân chịu lực
- Required parts: A, B, C, D, E1, E2, E3, F, G tùy chọn
- Key dimensions to lock: 500 x 240 x 120 mm overall; khe 3.4 mm; khoang bàn phím 420 mm; chân hộp 40 x 240 x 120 mm; B 480 x 220 mm
- Validation focus: Không được mất gân giữa, không dùng B như kệ thứ hai, tất cả khe/tab phải khớp, CNC cut phải lắp ra đúng sản phẩm 3D.
