# AGENTS.md — Quy trình & Phân vai phát triển `3D-Armwrestling`

Tài liệu này quy định quy trình Git, tiêu chuẩn kiểm thử và phân vai giữa **Antigravity** và **`github.dev`** cho dự án **GRIP V6.0 — 3D Arm Wrestling & Biomechanics Simulator**.

---

## 1. Quy tắc Git bắt buộc (cho mọi task)
1. **Luôn đồng bộ `main` trước khi làm:**
   ```bash
   git fetch origin
   git checkout main
   git pull --ff-only origin main
   ```
2. **Luôn tạo nhánh riêng** — tuyệt đối **không** commit hoặc push trực tiếp lên `main`:
   - Tính năng mới: `feat/<mo-ta-ngan>`
   - Sửa lỗi: `fix/<mo-ta-ngan>`
   - Hình ảnh / shader / ánh sáng: `visual/<mo-ta-ngan>`
   - Tài liệu / CI / hạ tầng: `chore/<mo-ta-ngan>`
3. **Kiểm tra trước khi commit:**
   - Kiểm tra cú pháp toàn bộ `.json`, `.js` và mọi khối inline `<script>` trong `GRIP_V6.0.html` (giống pipeline `.github/workflows/ci.yml`).
   - Đảm bảo không làm vỡ kiến trúc single-file HTML, Three.js r160 nhúng sẵn, WebGL2 + `software(T)` fallback, hoặc va chạm `Grip522` (BVH/SAT).
4. **Commit rõ ràng, push nhánh và mở Pull Request về `main` sau mỗi task:**
   - Commit message theo chuẩn Conventional Commits (`feat:`, `fix:`, `perf:`, `docs:`, `chore:`).
   - Push nhánh lên `origin`: `git push -u origin <branch>`.
   - Mở Pull Request về `main` kèm tóm tắt thay đổi, kết quả kiểm tra (cú pháp / FPS / draw calls / WebGL2 & fallback) và danh sách file đã sửa.
   - Chỉ merge vào `main` sau khi CI pass và người dùng duyệt; khi merge vào `main`, `.github/workflows/pages.yml` sẽ tự động deploy lên GitHub Pages.

---

## 2. Phân vai: Antigravity vs `github.dev`

| Hạng mục | **Antigravity** (Agent phát triển chính trong VM) | **`github.dev`** (Chỉnh nhanh & Review trên trình duyệt) |
|---|---|---|
| **Phạm vi chính** | Chỉnh sửa kỹ thuật sâu trên `GRIP_V6.0.html` (Three.js, `skinArm`, `dissection`, GLSL shader, lighting/shadows, camera, cơ sinh học WAF, tối ưu draw calls/memory), tạo tài liệu & workflow CI/Pages. | Sửa nhanh văn bản/README/docs, review diff trong Pull Request, chỉnh cấu hình nhỏ (`.yml`, `index.html`, copywriting HUD), duyệt và merge PR. |
| **Kiểm thử & Benchmark** | Chạy Node `vm.Script`, test vật lý/va chạm 8 hồ sơ CPU, đo FPS / draw calls / JS Heap, chụp ảnh đối chiếu WebGL2 & `software(T)` fallback, kiểm tra mobile viewport. | Dựa vào kết quả tự động từ `.github/workflows/ci.yml` trên PR và bản preview GitHub Pages sau khi merge. |
| **Quản lý file lớn** | Xử lý an toàn file single-file `GRIP_V6.0.html` (~3.4 MB, 7 khối `<script>` inline) bằng edit cục bộ theo dòng, không rewrite toàn file. | Tránh sửa trực tiếp phần nhúng Three.js / Base64 morph data trong `GRIP_V6.0.html` để tránh lag editor hoặc hỏng dữ liệu nhị phân. |
| **Quy tắc nhánh** | Pull `main` → tạo nhánh riêng → test → commit → push → mở PR và gửi link PR. | Review PR, góp ý từng dòng, xác nhận CI xanh rồi merge về `main`. |

---

## 3. Ràng buộc kiến trúc dự án
- **Single source of truth:** `GRIP_V6.0.html` là tệp game chính tự chứa (embedded Three.js r160, WOFF2 fonts, Base64 `Grip522` mesh, CSS và 7 khối `<script>` inline). Không thêm bundler, CDN hay npm runtime dependency.
- **Tương thích kép:** Mọi thay đổi hình học phải dùng indexed `BufferGeometry`; vật liệu đổi màu động cần `userData.dynamicColor = true` để tương thích cả WebGL2 lẫn CPU `software(T)` fallback.
- **Không cấp phát mỗi frame:** Tái sử dụng `Vector3`, `Quaternion`, geometry, material và texture ngoài vòng lặp `draw()`.
