# GRIP V6.0 — 3D Arm Wrestling & Biomechanics Simulator

Trò chơi và mô phỏng vật tay 3D chạy trực tiếp trên trình duyệt dạng **single-file HTML** (`GRIP_V6.0.html` nhúng sẵn Three.js r160, font WOFF2, CSS, hình học bàn tay Base64, WebGL2 `ACESFilmicToneMapping` + CPU `software(T)` fallback — không cần cài đặt hay bundler).

## Chạy nhanh
- Mở trực tiếp `GRIP_V6.0.html` (hoặc `index.html`, tự chuyển hướng sang `GRIP_V6.0.html`) trên trình duyệt.
- Khi merge vào `main`, workflow `.github/workflows/pages.yml` sẽ tự động deploy lên **GitHub Pages**.

## Cấu trúc dự án
- `GRIP_V6.0.html` — Toàn bộ mã nguồn game standalone V6.0 (HTML5, CSS3, SVG overlay, Three.js r160, 7 khối `<script>` inline).
- `index.html` — Trang điều hướng gọn sang `GRIP_V6.0.html` cho GitHub Pages & mở nhanh.
- `docs/arm_wrestling_anatomy_spec.md` — Đặc tả giải phẫu xương cánh tay, Xương trụ (Ulna), Xương quay (Radius), 8 xương cổ tay (Carpals), bàn tay và cơ sinh học vật tay chuẩn luật WAF.
- `AGENTS.md` — Quy tắc Git (pull `main` → nhánh riêng → commit → push → PR) và phân vai Antigravity vs `github.dev`.
- `.github/workflows/ci.yml` — Kiểm tra cú pháp JSON, JS và toàn bộ inline `<script>` trong HTML khi push / mở PR.
- `.github/workflows/pages.yml` — Tự động deploy static site lên GitHub Pages khi merge vào `main` (tự tạo redirect `index.html -> GRIP_V6.0.html` nếu thiếu `index.html`).

## Nâng cấp nổi bật trong GRIP V6.0
- **Giải phẫu 3D 3 tầng (`B`) & Nhãn 3D (`6`):** Da thật → X-Ray bán trong suốt → Mổ xẻ Xương 3D (Ulna cố định, Radius bắt chéo chữ X khi Pronation, Màng gian cốt, 8 xương cổ tay, đai vai Clavicle/Scapula, 6 nhóm cơ chủ vận kèm 7 nhãn SVG 3D né vùng tay nắm).
- **Cơ sinh học & luật an toàn WAF:** Forearm Pump, cổ tay nứt / Flop-Press bypass (`E + I`), đòn bẩy chiều cao tay nắm, Radar đệm khuỷu 17.8×17.8 cm, cảnh báo xoắn **Break-Arm** & **Humerus Decline**, 8 hồ sơ CPU, 9 bài học Academy, 8 bài mẫu 3D, Xem lại ½× kèm thanh tiến độ.
- **Đồ họa, Ánh sáng & Hiệu năng:** Da PBR matte-satin + GLSL subsurface rim, phấn magiê định vị, vai–ngực liền mạch, ánh sáng studio 3 điểm + `PCFSoftShadowMap` + bóng tiếp xúc khuỷu–đệm, camera mượt độc lập FPS cho desktop & mobile, gộp lưới tĩnh giảm draw calls WebGL2 từ **244 → 103 (−57.8%)** và 3 mức chất lượng (`Soft` / `Balanced` / `High`).