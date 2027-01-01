# GRIP V6.0 — 3D Arm Wrestling & Biomechanics Simulator

Trò chơi và mô phỏng vật tay 3D chạy trực tiếp trên trình duyệt dạng **single-file HTML** (Three.js r160 nhúng sẵn, WebGL2 `ACESFilmicToneMapping` + CPU `software(T)` fallback, không cần cài đặt hay bundler).

## Chạy nhanh
- Mở trực tiếp `index.html` (hoặc `GRIP_V6.0.html`) trên bất kỳ trình duyệt hiện đại nào.
- Hoặc bật **GitHub Pages** cho nhánh `main` để chơi trực tiếp từ `index.html`.

## Cấu trúc tệp
- `index.html` — Bản chạy chính cho trình duyệt / GitHub Pages (đồng bộ với `GRIP_V6.0.html`).
- `GRIP_V6.0.html` — Bản standalone đánh phiên bản V6.0.
- `docs/arm_wrestling_anatomy_spec.md` — Tài liệu đặc tả giải phẫu xương cánh tay, cẳng tay (Xương trụ / Xương quay), 8 xương cổ tay, bàn tay và cơ sinh học vật tay chuẩn luật WAF.

## Nâng cấp nổi bật trong GRIP V6.0
### 1. Giải phẫu 3D 3 tầng (`B`) & Nhãn 3D (`6`)
- Chuyển mượt giữa **Da thật → X-Ray bán trong suốt → Mổ xẻ Xương 3D**.
- Tách biệt **Xương trụ (Ulna)** cố định gắn mỏm khuỷu **Olecranon** và **Xương quay (Radius)** xoay vắt chéo chữ X trong Pronation (Toproll), kèm **Màng gian cốt (Interosseous Membrane)**, **8 xương cổ tay (Carpals)**, đai vai (Clavicle/Scapula) và 6 nhóm cơ chủ vận (bao gồm **Cơ sấp tròn Pronator Teres** và **Cơ cánh tay quay Brachioradialis**).
- Hệ thống 7 nhãn SVG 3D bám tọa độ thế giới, né vùng tay nắm trung tâm và tự căn lề khi đổi kích thước màn hình.

### 2. Cơ sinh học & Luật an toàn WAF
- **Forearm Pump** (mỏi/phồng cẳng tay cục bộ), phạt mất cổ tay & cơ chế **Flop-Press bypass** (`E + I`).
- **Đòn bẩy chiều cao tay nắm**, **Radar đệm khuỷu 17.8×17.8 cm**, luật **tuột tay / quấn đai** và phạt cố tình nhả tay ở vùng thua.
- Cảnh báo & lỗi an toàn xương: **Break-Arm** (xoắn xương cánh tay Humerus phát sáng đỏ cảnh báo) và **Humerus Decline**.
- 8 hồ sơ CPU, 9 bài học Đấu tập (Academy), 8 bài mẫu 3D (thêm *Xương Quay vs Trụ X-Ray* & *An toàn Xương · Break-Arm*) và chế độ **Xem lại ½×** kèm thanh tiến độ.

### 3. Đồ họa, Ánh sáng, Camera & Hiệu năng
- Vật liệu da PBR matte-satin (`MeshPhysicalMaterial` + bump/roughness map + GLSL subsurface rim & stress flush trên WebGL2), phấn magiê định vị tại lòng bàn tay/rìa ngón cái, nối vai–ngực liền mạch trên áo ba lỗ.
- Ánh sáng studio 3 điểm + table bounce, `PCFSoftShadowMap`, bóng tiếp xúc khuỷu–đệm động theo độ nhấc khuỷu.
- Camera mượt độc lập tốc độ khung hình (`1 - exp(-k*dt)`), tương thích desktop và mobile dọc/ngang, kèm micro-recoil nhẹ theo lực xoắn.
- Gộp lưới tĩnh đấu trường & khán giả giúp giảm draw calls WebGL2 từ **244 → 103 (−57.8%)**; hỗ trợ chọn 3 mức **Chất lượng hình ảnh** (`Soft` / `Balanced` / `High`) trong hộp thoại Thiết lập (`G`).

## Phím điều khiển cơ bản
| Phím | Chức năng |
|---|---|
| `Space` | Bắt đầu hiệp / Bùng lực |
| `Q` / `W` / `E` / `S` | Toproll / Hook / Press / Siết tay |
| `A D R F J K Z X U I L O` | Điều chỉnh chi tiết lực kéo, ép ngang, nâng tay, cuộn, xoay sấp/ngửa, siết từng nhóm ngón, chặt cạnh, xả cổ tay, giữ khuỷu, thủ thấp |
| `B` / `6` / `Y` | Đổi chế độ Da → X-Ray → Xương 3D / Bật tắt Nhãn 3D / Bật tắt Trục lực |
| `C` / `0` | Đổi góc máy quay / Đổi góc chính diện ↔ từ trên (ở Cận tay) |
| `T` / `P` / `V` / `G` / `H` | Đấu tập / Dừng / Tốc độ ½× / Cài đặt / Hướng dẫn |