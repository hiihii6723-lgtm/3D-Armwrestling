# Tài Liệu Đặc Tả Giải Phẫu Xương, Cơ Sinh Học & Rigging Trong Vật Tay (Arm Wrestling)

> **Mục đích tài liệu:** Cung cấp đặc tả kỹ thuật chuẩn xác về cấu trúc giải phẫu xương (cánh tay, cẳng tay, cổ tay, bàn tay), cơ chế đòn bẩy sinh học, luật thi đấu chuẩn WAF gắn với tọa độ xương, và kiến trúc Rigging / Physics / Data Schema để AI coding agent (Codex) thiết kế và lập trình game **Arm Wrestling** chân thực, ổn định và có chiều sâu chiến thuật.
>
> **Quy ước ngôn ngữ:** Tài liệu viết bằng tiếng Việt kèm thuật ngữ giải phẫu và định danh lập trình (Bone ID, Joint DOF, State, Interface) bằng tiếng Anh chuẩn quốc tế để dễ ánh xạ trực tiếp vào mã nguồn (TypeScript / Three.js / Unity C# / Godot GDScript).

---

## Mục Lục

1. [Tổng Quan Chuỗi Động Học Trong Vật Tay](#1-tổng-quan-chuỗi-động-học-trong-vật-tay)
2. [Giải Phẫu Chi Tiết Từng Phân Đoạn Xương & Khớp](#2-giải-phẫu-chi-tiết-từng-phân-đoạn-xương--khớp)
3. [Hệ Thống Bậc Tự Do (DOF) & Giới Hạn Góc Khớp (ROM)](#3-hệ-thống-bậc-tự-do-dof--giới-hạn-góc-khớp-rom)
4. [Cơ Sinh Học, Đòn Bẩy & Véc-tơ Lực Trong Vật Tay](#4-cơ-sinh-học-đòn-bẩy--véc-tơ-lực-trong-vật-tay)
5. [Ánh Xạ Giải Phẫu Sang Các Kỹ Thuật Vật Tay Thực Chiến](#5-ánh-xạ-giải-phẫu-sang-các-kỹ-thuật-vật-tay-thực-chiến)
6. [Quy Chuẩn Bàn Vật Tay WAF & Luật Kiểm Tra Theo Xương](#6-quy-chuẩn-bàn-vật-tay-waf--luật-kiểm-tra-theo-xương)
7. [Kiến Trúc Rigging, IK & Mô Phỏng Vật Lý Cho Codex](#7-kiến-trúc-rigging-ik--mô-phỏng-vật-lý-cho-codex)
8. [Data Schema Chuẩn (TypeScript / JSON)](#8-data-schema-chuẩn-typescript--json)
9. [Tỷ Lệ Xương & Cân Bằng Archetype Nhân Vật](#9-tỷ-lệ-xương--cân-bằng-archetype-nhân-vật)
10. [Vòng Đời Trận Đấu, Mapping Điều Khiển & Checklist Kiểm Thử Cho Codex](#10-vòng-đời-trận-đấu-mapping-điều-khiển--checklist-kiểm-thử-cho-codex)

---

## 1. Tổng Quan Chuỗi Động Học Trong Vật Tay

Vật tay **không phải** là bài toán một thanh cứng xoay quanh một trục đơn giản. Về mặt cơ học, hai vận động viên (VĐV) tạo thành một **chuỗi động học vòng kín (Closed Kinematic Chain)** gồm hai cánh tay đối xứng khóa chặt tại vùng bàn tay (**Grip Anchor**) và tì trên hai điểm tựa có giới hạn di chuyển là hai đệm khuỷu (**Elbow Pads**).

```mermaid
flowchart LR
    Torso["Thân & Đai Vai (Scapula / Clavicle)"] --> Shoulder["Khớp Vai (Glenohumeral - 3 DOF)"]
    Shoulder --> Humerus["Xương Cánh Tay (Humerus)"]
    Humerus --> Elbow["Khớp Khuỷu (Humeroulnar - 1 DOF Hinge)"]
    Elbow -.->|"Tì lên đệm khuỷu (Olecranon)"| ElbowPad["Đệm Khuỷu (Elbow Pad Constraint)"]
    Elbow --> Ulna["Xương Trụ (Ulna - Cố định trục)"]
    Elbow --> Radius["Xương Quay (Radius - Xoay Pronation/Supination - 1 DOF)"]
    Ulna --> Wrist["Khớp Cổ Tay (Radiocarpal - 2 DOF)"]
    Radius --> Wrist
    Wrist --> Palm["Xương Bàn Tay (Metacarpals I-V)"]
    Palm --> Fingers["Ngón Cái & 4 Ngón (Phalanges)"]
    Fingers <--> Grip["Khóa Bàn Tay (Grip Contact / Strap Constraint)"]
```

### Nguyên tắc vàng về chuỗi truyền lực
- **Lực sinh ra từ thân & vai**, truyền qua **Xương cánh tay (Humerus)**, lấy **Mỏm khuỷu (Olecranon)** trên đệm làm điểm tựa xoay/trượt, truyền dọc qua **Xương quay (Radius) & Xương trụ (Ulna)**, đi qua **nút cổ chai quan trọng nhất là Khớp cổ tay (Wrist)**, và kết thúc ở **điểm đòn bẩy tại Ngón cái & Các ngón tay đối thủ**.
- Nếu **một mắt xích bị gãy cấu trúc** (ví dụ: cổ tay bị bẻ ngửa, góc khuỷu bị mở quá rộng, hoặc ngón tay bung mất ma sát), hiệu suất truyền lực của toàn bộ các nhóm cơ phía sau (lưng, vai, bắp tay) sẽ sụt giảm mạnh.

---

## 2. Giải Phẫu Chi Tiết Từng Phân Đoạn Xương & Khớp

### 2.1. Đai vai & Xương cánh tay (Shoulder Girdle & Humerus)

| Cấu trúc giải phẫu | Tên tiếng Anh | Vai trò cơ học trong vật tay | Yêu cầu mô phỏng trong Game |
| :--- | :--- | :--- | :--- |
| **Xương bả vai & Xương đòn** | `Scapula` & `Clavicle` | Cố định ổ chảo vai; đưa vai tiến sát về phía tay (*Shoulder Commitment*) để khóa khung cơ thể. | Có thể gộp thành `Shoulder_Root` có dịch chuyển tịnh tiến nhẹ `(dx, dy, dz)` theo tư thế nghiêng người. |
| **Khớp ổ chảo - cánh tay** | `Glenohumeral Joint` | Khớp chỏm cầu (3 DOF). **Xoay trong (Internal Rotation)** tạo lực ép ngang (*Side Pressure*); **Khép vai (Adduction)** giữ tay sát thân. | Cần ràng buộc góc xoay ngoài để phát hiện tư thế nguy hiểm (*Break-Arm Position*). |
| **Thân xương cánh tay** | `Humeral Shaft` | Thanh truyền mô-men từ vai xuống khuỷu. Chịu **ứng suất xoắn (Torsional Stress)** cực lớn khi lực ép ngang lệch trục vai. | Tính chỉ số `humeralTorqueRisk` và kiểm tra lỗi **Humerus Decline** (xương cánh tay chúi xuống dưới mặt ngang khi đang thua). |
| **Mỏm lồi cầu trong & ngoài** | `Medial` / `Lateral Epicondyle` | Điểm bám của nhóm cơ gập cổ tay/ngón tay & cơ sấp tròn (mặt trong), cơ duỗi cổ tay (mặt ngoài). | Điểm tham chiếu hình học cho hiệu ứng căng cơ/mỏi cẳng tay trên visual model. |

### 2.2. Khuỷu tay & Cẳng tay (Elbow, Ulna & Radius)

Đây là phần **dễ bị lập trình sai nhất** khi làm game vật tay nếu gộp cẳng tay thành 1 khối cứng xoay quanh khớp khuỷu.

1. **Xương trụ (`Ulna` — phía ngón út / Medial side):**
   - Đầu trên có **Mỏm khuỷu (`Olecranon Process`)**: Đây là vùng xương tiếp xúc trực tiếp với **Elbow Pad**. Trong luật vật tay, mỏm khuỷu có thể **trượt (slide)** hoặc **xoay (pivot)** trong phạm vi đệm 17.8 × 17.8 cm nhưng không được trượt ra ngoài viền đệm hoặc nhấc hẳn lên khỏi đệm.
   - Khớp giữa `Humerus` và `Ulna` (`Humeroulnar Joint`) là **khớp bản lề thuần túy 1 trục (1-DOF Hinge)** chỉ cho phép **Gập/Duỗi khuỷu (Flexion/Extension)**. Xương trụ **không tự xoay quanh trục dọc**.

2. **Xương quay (`Radius` — phía ngón cái / Lateral side):**
   - Đầu trên xoay tự do quanh trục dọc tại khớp quay-trụ trên (`Proximal Radioulnar Joint`).
   - Đầu dưới loe rộng, đỡ trực tiếp phần lớn khớp cổ tay.
   - **Cơ chế Xoay sấp / Xoay ngửa (`Pronation` / `Supination`):**
     - Khi **Supination (Xoay ngửa — lòng bàn tay hướng lên/về mặt mình):** `Radius` và `Ulna` nằm **song song**.
     - Khi **Pronation (Xoay sấp — ngón cái xoay xuống/về phía mình):** Đầu dưới của `Radius` xoay vòng và **vắt chéo qua mặt trước của `Ulna`**, kéo theo toàn bộ khối cổ tay và bàn tay xoay cùng.
   - **Màng gian cốt (`Interosseous Membrane`):** Tấm mô sợi chéo nối `Radius` và `Ulna`, truyền lực đẩy nén dọc trục từ bàn tay xuống xương trụ và đệm khuỷu (cực kỳ quan trọng trong kỹ thuật **Press**).

> **Lưu ý tối quan trọng cho Codex khi Rigging 3D:**
> Không được đặt trục xoay `Pronation/Supination` tại `Elbow_Pivot` hoặc `Wrist_Joint`. Nếu xoay tại khuỷu, phần bắp tay/khuỷu sẽ vặn sai giải phẫu; nếu xoay tại cổ tay, lưới 3D cổ tay sẽ bị bóp xoắn kiểu "vỏ kẹo" (*candy-wrapper artifact*). Hãy phân bổ góc xoay `Forearm_Twist` tuyến tính dọc cẳng tay (0% tại khuỷu → 50% tại giữa cẳng tay → 100% tại cổ tay).

### 2.3. Cổ tay (Wrist / 8 Xương Cổ Tay — Carpal Bones)

Về giải phẫu, cổ tay gồm **8 xương nhỏ** xếp thành 2 hàng:
- **Hàng gần (`Proximal Row`, từ ngón cái sang ngón út):** Xương Thuyền (`Scaphoid`), Xương Nguyệt (`Lunate`), Xương Tháp (`Triquetrum`), Xương Đậu (`Pisiform`).
- **Hàng xa (`Distal Row`, từ ngón cái sang ngón út):** Xương Thang (`Trapezium`), Xương Thê (`Trapezoid`), Xương Cả (`Capitate`), Xương Móc (`Hamate`).

#### Đơn giản hóa cho Game Engine (Game-Ready Carpal Abstraction)
Không cần mô phỏng riêng rẽ 8 xương nhỏ. Toàn bộ khối cổ tay được rút gọn thành **1 khớp bầu dục 2 bậc tự do (`Wrist_Joint`, đặt tại tâm xương Cả `Capitate`)**:

1. **Trục 1 — Gập / Duỗi cổ tay (`Wrist Flexion / Extension`):**
   - **Gập vào trong (`Flexion` — gọi là *Cupping*):** Đưa lòng bàn tay cụp về phía mặt trước cẳng tay. Đây là khóa cấu trúc giúp lực từ cánh tay truyền nguyên vẹn sang tay đối thủ.
   - **Duỗi/Ngửa ra sau (`Extension` — gọi là *Cracked Wrist* hoặc *Bent Back*):** Khi bị đối thủ ép ngửa cổ tay, người chơi mất khả năng khóa bàn tay và giảm mạnh hiệu suất kéo/ép.
2. **Trục 2 — Nghiêng quay / Nghiêng trụ (`Radial / Ulnar Deviation`):**
   - **Nghiêng về phía ngón cái (`Radial Deviation` — gọi là *Rising*):** Nâng đỉnh khớp ngón trỏ và ngón cái lên cao hơn mặt phẳng cẳng tay. Tạo lợi thế chiều cao đòn bẩy (cốt lõi của *Toproll*).
   - **Nghiêng về phía ngón út (`Ulnar Deviation` — gọi là *Chopping*):** Chặt mép bàn tay phía ngón út xuống để kéo/ghim tay đối thủ xuống đệm (dùng nhiều trong *Hook* và *Low-hand Toproll*).
3. **Trục xoay dọc (`Axial Twist`):** Bằng **0°** tại khớp cổ tay (mọi độ xoay sấp/ngửa của bàn tay đều thừa hưởng 100% từ `Forearm_Radius` / `Forearm_Twist`).

### 2.4. Bàn tay & Ngón tay (Hand: Metacarpals & Phalanges)

Bàn tay gồm **5 xương bàn tay (`Metacarpals I–V`)** và **14 đốt ngón tay (`Phalanges`)**:

| Bộ phận | Cấu trúc xương | Khớp chính | Chức năng chiến thuật trong Vật tay |
| :--- | :--- | :--- | :--- |
| **Khung lòng bàn tay** | `Metacarpal II, III` (cứng), `IV, V` (gập nhẹ 15–25°) | `CMC` (xương cổ tay - bàn tay) | Tạo mặt phẳng áp lực (*Palm Contact*) và độ khum lòng bàn tay (*Palmar Arch*) bọc lấy bàn tay đối thủ. |
| **Ngón cái (`Thumb`)** | `Metacarpal I` + 2 đốt (`Proximal`, `Distal`) | `CMC` (khớp yên - xoay đối chiếu), `MCP`, `IP` | **Cột trụ đòn bẩy quan trọng nhất.** Vùng đệm ngón cái (*Thumb Pad*) và đốt giữa là mục tiêu tấn công của *Pronation*. Theo luật WAF Setup, khớp `IP` ngón cái (*Thumb Knuckle*) phải luôn để lộ, không được giấu kín. |
| **Ngón trỏ & Ngón giữa** | `Index` (`MC II` + 3 đốt), `Middle` (`MC III` + 3 đốt) | `MCP`, `PIP`, `DIP` | **Kiểm soát chiều cao (*High Containment*).** Ngón trỏ bọc phía trên gốc ngón cái đối thủ để ngăn đối thủ leo tay (*Climbing*) hoặc *Posting Toproll*. |
| **Ngón áp út & Ngón út** | `Ring` (`MC IV` + 3 đốt), `Pinky` (`MC V` + 3 đốt) | `MCP`, `PIP`, `DIP` | **Khóa móc sâu (*Deep Hook Lock*).** Găm chặt vào phần cổ tay đối thủ để hỗ trợ *Cupping*, *Supination* và *Chopping*. |

---

## 3. Hệ Thống Bậc Tự Do (DOF) & Giới Hạn Góc Khớp (ROM)

Tất cả góc dưới đây định nghĩa cho **tay phải (Right Arm)** ở tư thế ngồi/đứng đối diện bàn vật tay (tư thế trung lập `0°` = tư thế Setup chuẩn sẵn sàng trên bàn: khuỷu tì đệm, cẳng tay dựng gần thẳng đứng, lòng bàn tay hai đấu thủ áp đối diện nhau theo trục `X`, ngón cái hướng lên trên).

| Bone / Joint ID | Tên giải phẫu | DOF | Trục cục bộ gợi ý | Min (`deg`) | Neutral / Setup (`deg`) | Max (`deg`) | Ghi chú cơ học & Gameplay |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `Shoulder_Root` | Đai vai (`Scapula/Clavicle`) | 3T | Translation `(X, Y, Z)` | `-12 cm` | `(0, 0, 0)` | `+18 cm` | Cho phép kéo người lùi sau (*Back Pressure*) hoặc đổ vai tới trước (*Press*). |
| `Shoulder_Joint` | Khớp vai (`Glenohumeral`) | 3R | Pitch / Yaw / Roll | IntRot `-75°` | IntRot `-20°` | ExtRot `+45°` | Vượt quá ExtRot `+30°` khi đang chịu tải Side Pressure → kích hoạt **Break-Arm Risk**. |
| `Elbow_Hinge` | Khớp khuỷu (`Humeroulnar`) | 1R | Flexion `X` | `45°` (gập chặt) | `85°` (setup) | `165°` (duỗi gần thẳng) | `0°` = gập chạm vai, `180°` = duỗi thẳng hoàn toàn. Vùng khỏe nhất: `65°–95°`. Không cho phép vượt `172°` (khóa an toàn gân khuỷu). |
| `Forearm_Twist` | Khớp quay-trụ (`Radioulnar`) | 1R | Twist `Y` (dọc cẳng tay) | `-80°` (Supination) | `0°` (Neutral - ngón cái hướng lên/về mặt) | `+80°` (Pronation) | `+` = xoay ngón cái về phía mình/xuống (*Pronation* - Toproll); `-` = xoay ngửa lòng bàn tay (*Supination* - Hook). |
| `Wrist_Cup` | Cổ tay — Gập/Duỗi | 1R | Flexion `Z` | `-60°` (Cracked / Extension) | `0°` (Straight) | `+55°` (Deep Cup / Flexion) | `+` giữ khóa lực truyền; `-` làm mất hệ số truyền lực (trừ thế *Flop-Wrist Press*). |
| `Wrist_Dev` | Cổ tay — Nghiêng Quay/Trụ | 1R | Deviation `X` | `-35°` (Chopping / Ulnar) | `+5°` (Hơi nâng) | `+25°` (Rising / Radial) | Biên độ giải phẫu tự nhiên: nghiêng trụ (Ulnar) rộng hơn nghiêng quay (Radial). |
| `Thumb_CMC_MCP` | Khớp ngón cái | 2R | Opposition + Flex | `0°` (Mở) | `45°` (Ôm khớp) | `85°` (Siết chặt) | Giữ áp lực tiếp xúc tại *Grip Anchor*. |
| `Finger_1..4_Curl` | 4 ngón (Index → Pinky) | 1R/ngón | Procedural Curl (`MCP+PIP+DIP`) | `0°` (Bung hoàn toàn - Slip) | `65°` (Grip chuẩn) | `110°` (Siết tối đa) | Có thể tách làm 2 nhóm điều khiển: `HighFingers (Index+Middle)` và `LowFingers (Ring+Pinky)`. |

---

## 4. Cơ Sinh Học, Đòn Bẩy & Véc-tơ Lực Trong Vật Tay

### 4.1. Hệ Tọa Độ Chuẩn Trên Bàn (World Coordinate Frame)

Để Codex thống nhất toán học vật lý (tương thích 100% hệ tọa độ chuẩn của **Three.js / WebGL / Godot / OpenGL**), quy ước hệ tọa độ bàn tay phải (Right-Handed: `+X × +Y = +Z`, gốc `(0, 0, 0)` tại **tâm mặt bàn**):
- **`+Y` (Up):** Thẳng đứng hướng lên trời. Mặt bàn tại `Y = 0` (sàn nhà ở `Y = -1.016 m` với bàn đứng hoặc `-0.711 m` với bàn ngồi).
- **`+X` (Width / Side-to-Side):** Chiều rộng mặt bàn nối giữa 2 tay nắm phụ (`HandPeg`), từ trái (`-0.457 m`) sang phải (`+0.457 m`) theo góc nhìn của Đấu thủ A.
- **`+Z` (Depth / Front-to-Back):** Chiều sâu giữa 2 đấu thủ (`-0.330 m` đến `+0.330 m`).
  - **Đấu thủ A (Player)** đứng ở phía **`Z = +0.330 m`** nhìn vào **`-Z`**: bên trái của A là `-X`, bên phải của A là `+X`.
  - **Đấu thủ B (Opponent)** đứng ở phía **`Z = -0.330 m`** nhìn về **`+Z`**: bên phải của B là `-X`, bên trái của B là `+X`.
  - Với trận đấu **Tay phải (Right Arm)**: Đấu thủ A kéo/ép tay B về phía Pin Pad bên trái của A (**`-X`**); Đấu thủ B ép tay A về phía Pin Pad bên trái của B (**`+X`**). Với trận **Tay trái (Left Arm)**, chỉ cần đối xứng qua mặt phẳng `X = 0` (`x -> -x`).

### 4.2. Chín Lực Cốt Lõi (9 Core Biomechanical Force Vectors)

Đây là tập lực đầy đủ mà Codex nên mô phỏng làm biến đầu vào (input hoặc AI policy) và thành phần giải hệ vật lý:

| # | Tên lực (Biomechanical Vector) | Nhóm cơ chủ vận chính | Khớp/Xương tác động trực tiếp | Tác dụng chiến thuật |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **Back Pressure** (Kéo về mình) | Nhị đầu (*Biceps*), Cánh tay (*Brachialis*), Cánh tay quay (*Brachioradialis*), Xô (*Latissimus*) | Giữ chặt `Elbow_Hinge`, kéo trục `Z` về phía mình | Mở góc khuỷu đối thủ, tách tay đối thủ khỏi vai của họ, phá sức mạnh Side Pressure của đối thủ. |
| 2 | **Side Pressure** (Ép ngang) | Dưới vai (*Subscapularis*), Ngực lớn (*Pectoralis Major*), Xoay trong vai | Xoay trong `Shoulder_Joint`, đẩy theo trục `X` hướng về Pin Pad | Lực trực tiếp đưa tay đối thủ xuống Pin Pad; rủi ro chấn thương cao nếu cổ tay mất khóa hoặc vai bị mở. |
| 3 | **Pronation** (Xoay sấp) | Cơ sấp tròn (*Pronator Teres*), Cơ sấp vuông (*Pronator Quadratus*), Cánh tay quay | Xoay dương `+` trên `Forearm_Twist` (`Radius` vắt qua `Ulna`) | Đòn tấn công số 1 vào cổ tay và ngón tay đối thủ: bẻ ngửa cổ tay (`Wrist_Cup` đối thủ giảm về âm) và bung ngón tay. |
| 4 | **Supination** (Xoay ngửa) | Cơ ngửa (*Supinator*), Cơ nhị đầu (*Biceps Brachii*) | Xoay âm `-` trên `Forearm_Twist` | Kháng *Pronation* của đối thủ, xoay lòng bàn tay vào trong để lôi trận đấu vào thế **Hook**. |
| 5 | **Cupping** (Gập cổ tay) | Nhóm cơ gập cổ tay quay & trụ (`FCR`, `FCU`) | Gập dương `+` trên `Wrist_Cup` | Bảo vệ khóa tay của mình, cắt đứt khả năng xoay sấp của đối thủ, kéo bàn tay đối thủ về phía ngực. |
| 6 | **Rising** (Nâng cổ tay phía ngón cái) | Cơ duỗi cổ tay quay dài/ngắn (`ECRL/B`), Cánh tay quay | Nghiêng dương `+` trên `Wrist_Dev` (*Radial Deviation*) | Nâng vị trí tiếp xúc lên đỉnh bàn tay đối thủ → tăng chiều dài cánh tay đòn (*lever arm*) có lợi cho mình, giảm đòn bẩy đối thủ. |
| 7 | **Chopping** (Chặt phía ngón út) | Cơ gập/duỗi cổ tay trụ (`FCU`, `ECU`) | Nghiêng âm `-` trên `Wrist_Dev` (*Ulnar Deviation*) | Ép tay đối thủ chúc xuống trong giai đoạn kết thúc (*Pinning*) hoặc đánh *Low-hand Toproll*. |
| 8 | **Finger Containment** (Kẹp ngón tay) | Cơ gập nông/sâu các ngón (`FDS`, `FDP`) | Giữ góc `Finger_1..4_Curl` & lực ma sát tại `Grip` | Ngăn bàn tay đối thủ xoay trượt thoát ra (*Slip*). Nếu thua *Pronation* + *Back Pressure*, ngón tay bị bung. |
| 9 | **Triceps Press** (Đẩy vai & tay sau) | Cơ tam đầu (*Triceps Brachii*) + trọng lượng thân trên | Đẩy dọc trục `Forearm` hướng xuống `-Y` và ngang `X` | Chỉ kích hoạt hiệu quả khi `Shoulder_Root` đã đưa sát/vượt vào sau bàn tay (tạo đường thẳng vai → cổ tay → Pin Pad). |

### 4.3. Phương Trình Đòn Bẩy & Hiệu Suất Truyền Lực (Torque & Leverage Model)

Trong game, sức mạnh đầu ra hiệu dụng (*Effective Pinning Torque*) tại khớp cổ tay / điểm khóa tay không chỉ bằng chỉ số sức mạnh thô, mà nhân với các **hệ số hình học xương**:

$$\tau_{\text{eff}} = \left( F_{\text{base}} \cdot \eta_{\text{elbow}}(\theta_{\text{elbow}}) \cdot \eta_{\text{wrist}}(\theta_{\text{cup}}, \text{isPressing}) \cdot \eta_{\text{height}}(\Delta h_{\text{grip}}) \cdot \eta_{\text{stamina}} \right) \times L_{\text{lever}}$$

Các hàm hệ số khuyến nghị cho Codex:

1. **Hiệu suất góc khuỷu $\eta_{\text{elbow}}(\theta_{\text{elbow}})$:**
   - Khi $65^\circ \le \theta_{\text{elbow}} \le 95^\circ$: $\eta_{\text{elbow}} = 1.0$ (vùng tối ưu sinh học).
   - Khi khuỷu bị kéo mở rộng ($\theta_{\text{elbow}} > 95^\circ$): giảm mượt theo đường cong sigmoid/quadratic xuống khoảng `0.45` tại `145°`.
   - Ngoại lệ **Passive Bone/Tendon Lock** (vùng `145°–165°` cho *King's Move*): Lực chủ động giảm, nhưng sinh thêm lực kháng thụ động `passiveLockResistance` (càng lớn nếu `Pronation` còn nguyên).

2. **Hiệu suất khóa cổ tay $\eta_{\text{wrist}}(\theta_{\text{cup}}, \text{isPressing})$:**
   - Nếu **Cupped** ($\theta_{\text{cup}} \in [+10^\circ, +45^\circ]$): $\eta_{\text{wrist}} \in [1.05, 1.25]$ (càng cup chắc, lực truyền qua cổ tay càng ít thất thoát).
   - Nếu **Neutral** ($\theta_{\text{cup}} \approx 0^\circ$): $\eta_{\text{wrist}} = 1.0$.
   - Nếu **Cracked / Bent Back** ($\theta_{\text{cup}} < -15^\circ$):
     - Ở trạng thái kéo/ép thông thường: $\eta_{\text{wrist}}$ sụt mạnh xuống `0.35 – 0.65` (tùy mức độ ngửa cổ tay).
     - Ở trạng thái **Flop-Wrist Press** (`isPressing = true`, tức vai đã chồm vào sau cổ tay sao cho góc giữa trục vai-khuỷu và hướng ép xuống Pin Pad nhỏ hơn `25°`): lực nén truyền **thẳng qua xương quay/xương trụ** bỏ qua gân gập cổ tay → khôi phục $\eta_{\text{wrist}} \approx 0.90 - 1.10$ cho lực `Triceps Press`!

3. **Hệ số đòn bẩy chiều cao tay $\eta_{\text{height}}(\Delta h_{\text{grip}})$:**
   - Gọi $\Delta h_{\text{grip}} = Y_{\text{knuckle, self}} - Y_{\text{knuckle, opp}}$ (chênh lệch độ cao khớp bàn-ngón nhờ xương cẳng tay dài hơn + lực `Rising`).
   - Người nắm được điểm cao hơn ($\Delta h_{\text{grip}} > 0$) tác dụng lực vào **đầu xa của bàn tay đối thủ** (cánh tay đòn dài hơn 15–30%) trong khi đối thủ chỉ tác dụng được gần cổ tay mình (cánh tay đòn ngắn hơn):
     $$\eta_{\text{height}} = \text{clamp}\left(1.0 + 0.015 \cdot \Delta h_{\text{grip, cm}},\; 0.75,\; 1.30\right)$$

4. **Giải tranh chấp trực tiếp giữa 2 đối thủ (Opposing Sub-Battles):**
   Trong mỗi physics step `dt`, hệ thống giải đồng thời **4 cuộc chiến vi mô** trước khi cập nhật góc nghiêng chính của trận đấu:
   - **Cuộc chiến Cổ tay (Wrist Battle):** `Pronation_A + BackPressure_A * 0.4` vs `Cupping_B + Supination_B * 0.6 + FingerContainment_B * 0.3` → cập nhật `wristCupAngle` của cả hai.
   - **Cuộc chiến Chiều cao (Height Battle):** `Rising_A + ForearmLengthAdvantage` vs `Rising_B + Chopping_B * 0.5` → cập nhật `wristDevAngle` và `gripHeightBias`.
   - **Cuộc chiến Góc khuỷu & Tâm bàn (Center/Pull Battle):** `BackPressure_A` vs `BackPressure_B` → kéo dịch `GripAnchor.Z`, đồng thời mở hoặc đóng `elbowAngle` của từng bên.
   - **Cuộc chiến Bám tay / Trượt (Grip Slip Battle):** Nếu `Pronation + BackPressure` kéo tách vượt ngưỡng `min(FingerContainment_A, FingerContainment_B) * frictionCoeff` (khi chưa buộc dây đai `isStrapped == false`), tăng `slipMeter`. Khi `slipMeter >= 1.0` → xảy ra **Slip**!

---

## 5. Ánh Xạ Giải Phẫu Sang Các Kỹ Thuật Vật Tay Thực Chiến

Codex có thể dùng bảng sau để thiết kế **Combat Triangle (Hệ thống khắc chế)**, hoạt ảnh gợi ý, và AI chiến thuật:

```mermaid
flowchart TD
    Toproll["Toproll (Pronation + Rising + Back Pressure)"] -->|"Bẻ ngửa cổ tay & mở góc khuỷu"| Hook["Hook (Cupping + Supination + Side Pressure)"]
    Hook -->|"Khóa chặt cổ tay, không cho chồm vai"| Press["Shoulder Press (Triceps + Shoulder Commitment)"]
    Press -->|"Bỏ qua cổ tay, ép thẳng bằng vai & tay sau"| Toproll
```

| Kỹ thuật | Cấu hình xương & khớp đặc trưng | Vector lực chủ đạo | Khắc chế & Điểm yếu giải phẫu |
| :--- | :--- | :--- | :--- |
| **Posting Toproll** (Toproll cao) | `Wrist_Dev > +15°` (Rising), `Forearm_Twist > +35°` (Pronation), `Elbow_Hinge` giữ chặt `75°–90°`, trượt khuỷu về mép sau đệm. | `Back Pressure` + `Rising` + `Pronation` | Phá cực mạnh `Hook` nếu cổ tay đối thủ yếu. Yếu trước đối thủ khóa được ngón trỏ (High Finger Containment) hoặc chuyển nhanh sang **Press**. |
| **Low-Hand Toproll** | `Wrist_Dev < -10°` (Chopping), `Forearm_Twist > +40°` (Pronation sâu), ngón áp út/út kéo đè ngón cái đối thủ. | `Pronation` + `Chopping` + `Back Pressure` | Chuyên trị đối thủ đánh `Posting Toproll` (triệt tiêu khả năng Rising). Dễ bị kéo vào `Hook` nếu đối thủ Cup nhanh. |
| **Deep Hook** (Móc sâu) | `Wrist_Cup > +25°` (Cupping sâu), `Forearm_Twist < -35°` (Supination), `Elbow_Hinge` khép chặt `< 80°`, vai kéo gần tay. | `Cupping` + `Supination` + `Side Pressure` | Đưa trận đấu về đấu sức cơ bắp thuần (Biceps + Vai). Khắc chế tốt `Press` và `Toproll` có độ bám ngón yếu. |
| **Flop-Wrist / Shoulder Press** | `Shoulder_Root` đẩy mạnh về trước/trong sát đường thẳng `Wrist -> PinPad`; `Wrist_Cup` có thể âm (`-30° đến -50°`) nhưng xương cẳng tay thẳng hàng vai. | `Triceps Press` + `Side Pressure` + trọng lượng vai | Vũ khí lật kèo khi đã bị mất cổ tay trước `Toproll`. Điểm yếu: cần thời gian di chuyển vai; nếu bị kéo thẳng góc khuỷu (`Back Pressure` cực mạnh) trước khi vào vai sẽ thua rất nhanh. |
| **King's Move / Open Toproll** | `Elbow_Hinge` mở `135°–160°`, `Forearm_Twist` tối đa (`+60° đến +75°`), hạ thấp `Shoulder_Root` (nhưng phải giữ xương cánh tay không chúi xuống dưới mặt ngang!). | `Pronation` tối đa + `Back Pressure` thụ động | Câu kéo stamina cực khó chịu với đối thủ đánh `Side Pressure` thuần. Yếu trước `Shoulder Press` (vì khuỷu đối thủ đã mở, dễ bị đè dọc trục) và rủi ro dính **Humerus Decline Foul**. |

---

## 6. Quy Chuẩn Bàn Vật Tay WAF & Luật Kiểm Tra Theo Xương

Codex nên dựng kích thước vật lý đúng chuẩn **WAF (World Armwrestling Federation)** (đơn vị mét `m`) để tỷ lệ xương cánh tay người thật (Humerus ~0.30–0.36 m, Forearm ~0.25–0.31 m) khớp tự nhiên lên bàn:

### 6.1. Thông số hình học bàn chuẩn WAF (Official WAF Specs)
- **Mặt bàn (`TableTop`):** Rộng `0.914 m` (36" — theo trục `X`, nối 2 tay nắm phụ) × Sâu `0.660 m` (26" — theo trục `Z`, giữa 2 đấu thủ). Chiều cao mặt bàn: `1.016 m` (40" đứng) hoặc `0.711 m` (28" ngồi). Có vạch kẻ tâm nối giữa 2 tay nắm phụ dọc theo `Z = 0`.
- **Đệm khuỷu (`ElbowPad`):** Hình vuông `0.178 m × 0.178 m` (7" × 7"), cao `0.051 m` (2") so với mặt bàn (`TopY = 0.051 m`).
  - **Vị trí đặc thù cực quan trọng (Offset chống thẳng trục):** Đặt cách mép bàn phía mỗi VĐV `0.051 m` (2"), và **lệch về phía tay thi đấu sao cho hai đệm chồng lấp (overlap) nhau đúng một nửa (`0.089 m` / 3.5") qua trục giữa `X = 0`!**
  - Tọa độ tâm cho trận **Tay phải**:
    - Đệm A: `center = (+0.0445, 0, +0.190)` m (phủ `X ∈ [-0.0445, +0.1335]`, `Z ∈ [+0.101, +0.279]`).
    - Đệm B: `center = (-0.0445, 0, -0.190)` m (phủ `X ∈ [-0.1335, +0.0445]`, `Z ∈ [-0.279, -0.101]`).
  - *(Ghi chú: Giải chuyên nghiệp EVW dùng đệm lớn hơn `0.203 × 0.203 m` (8" × 8"); có thể cấu hình tham số này theo giải đấu trong game.)*
- **Đệm chạm thua (`TouchPad / PinPad`):** Dài `0.254 m` (10") × Rộng `0.051 m` (2") × Cao `0.102 m` (4", tức **cao hơn mặt trên đệm khuỷu đúng `5.1 cm`**).
  - Đặt nghiêng chéo hướng về `HandPeg` ở phía **bên trái đệm khuỷu** (với tay phải): góc trong cách góc trong đệm khuỷu `0.127 m` (5"), góc ngoài cách mép bàn `0.013 m` (0.5") và cách tay nắm phụ `0.070 m` (2.75").
- **Tay nắm phụ (`HandPeg`):** Cao `0.152 m` (6"), đường kính `0.0254 m` (1"), gắn ở chính giữa 2 cạnh bên (`Z = 0`), cách mép trái/phải vào trong `0.0254 m` (1") tức tại `X = ±0.4316 m`. Tay không thi đấu phải luôn nắm peg.

### 6.2. Điều kiện Thắng (Pin) & Lỗi (Fouls) tính trực tiếp từ Bone Transforms

| Sự kiện / Luật | Biểu thức hình học dựa trên tọa độ Xương | Xử lý trong Game |
| :--- | :--- | :--- |
| **Pin (Chiến thắng hợp lệ)** | Bất kỳ điểm nào từ vùng `Wrist_Joint` đến các khớp ngón tay (`Metacarpals`/`Phalanges`) của đối thủ **chạm `PinPad` HOẶC có `Y <= PinPad.TopY`** trong vùng chiếu của `PinPad`. | Kết thúc hiệp ngay lập tức (Win round). |
| **Elbow Foul (Lỗi nhấc/trượt khuỷu)** | Tọa độ `Olecranon` (đầu dưới khuỷu) có `(X, Z)` nằm ngoài hộp `ElbowPad.Bounds` **HOẶC** `Olecranon.Y > ElbowPad.TopY + 0.015m` (nhấc khỏi đệm). | +1 Foul cho VĐV vi phạm (2 Fouls = thua hiệp). Nếu xảy ra **Running Foul** (tùy chế độ luật), trận vẫn tiếp diễn cho đến khi dừng hoặc Pin. |
| **Humerus Decline Foul (Lỗi hạ cánh tay — chống lạm dụng King's Move)** | Khi VĐV đang ở thế thua (`matchAngle` lệch về phía thua > `10°`) VÀ `Shoulder_Joint.Y < Elbow_Pivot.Y` (xương cánh tay `Humerus` dốc xuống dưới đường song song mặt bàn). | Cảnh báo 1 lần → nếu không nâng vai trong `0.5s` → phạt Foul ngay lập tức! |
| **Break-Arm Position (Cảnh báo gãy xương cánh tay)** | `Shoulder_Joint` xoay ngoài (`externalRotation > 30°`) + bàn tay vượt ra ngoài biên độ vai về phía thua trong khi `SidePressure` của chính VĐV đang đẩy ngược hướng vai nhìn. | Thanh cảnh báo đỏ rực phát sáng trên xương `Humerus` + rung camera + Trọng tài hô *"Look at your hand!"*; nếu giữ quá ngưỡng nguy hiểm → tự động dừng trận (Safety Foul) hoặc mất mạnh sức bền. |
| **Setup Fouls** | Trước lệnh *"Ready, Go!"*: vai vượt đường tâm bàn (`Z = 0`), cổ tay không thẳng (`|Wrist_Cup| > 5°`), hoặc khớp `IP` ngón cái bị che kín. | Trọng tài chỉnh lại hoặc tính False Start / Setup Foul. |
| **Slip & Strap Match (Tuột tay → Buộc dây đai)** | Khi hai bàn tay mất tiếp xúc hoàn toàn (`slipMeter >= 1.0`):<br>• Nếu xảy ra ở vùng trung lập → **Slip hợp lệ**, chuyển sang **Strap Mode**.<br>• Nếu người đang thua sát Pin Pad cố tình buông ngón tay (`intentionalSlip`) → **Foul**! | Trong **Strap Mode**: Hai cổ tay buộc liền bằng dây đai vải (`isStrapped = true`). Khóa `slipMeter = 0` (không thể trượt thêm), bỏ qua `Finger Containment`, truyền 100% lực `Back Pressure` và `Pronation` trực tiếp vào khớp cổ tay! |

---

## 7. Kiến Trúc Rigging, IK & Mô Phỏng Vật Lý Cho Codex

### 7.1. Cây Xương Chuẩn (Standardized Skeleton Hierarchy)

```text
ArmRig_Right (Root per Athlete)
├── Torso_Pivot
│   └── Shoulder_Root                  [3-DOF Translation: lean / commit]
│       └── Shoulder_Joint             [3-DOF Rotation: Internal/External Rot, Flex, Abd]
│           └── Humerus_Bone           [Length: 0.30 - 0.36 m]
│               └── Elbow_Pivot        [1-DOF Hinge: Flexion/Extension, anchored to Olecranon]
│                   ├── Forearm_Ulna   [Visual/Collider bone: NO axial twist]
│                   ├── Forearm_Radius [Visual/Twist bone: carries Pronation/Supination]
│                   │   └── Forearm_Twist_50  [50% Pronation/Supination for smooth skinning]
│                   └── Wrist_Mount    [100% Pronation/Supination, Length: 0.25 - 0.31 m]
│                       └── Wrist_Joint [2-DOF: Cupping (Flex/Ext) + Rising/Chopping (Dev)]
│                           └── Hand_Palm [Metacarpals I-V core + GripAnchor socket]
│                               ├── Thumb_01 (CMC) -> Thumb_02 (MCP) -> Thumb_03 (IP)
│                               ├── Index_01 (MCP) -> Index_02 (PIP) -> Index_03 (DIP)
│                               ├── Middle_01 -> Middle_02 -> Middle_03
│                               ├── Ring_01 -> Ring_02 -> Ring_03
│                               └── Pinky_01 -> Pinky_02 -> Pinky_03
```

### 7.2. So Sánh Hai Phương Án Triển Khai Vật Lý Cho Codex

#### Phương án A — Reduced-Coordinate Biomechanical Solver + Analytical IK *(Khuyên dùng mạnh)*
Thay vì để Physics Engine tổng quát tự giải vòng kín hai cánh tay (rất dễ nổ khớp/jitter khi lực đối kháng lớn), hãy tách rõ **2 tầng**:
1. **Tầng 1 — Biomechanical State Solver (Fixed Timestep `60–120 Hz`):**
   - Duy trì trạng thái gọn nhẹ, xác định (deterministic):
     - `armCenterAngle` (`-90°` đến `+90°`, góc tổng thể của cặp tay so với phương thẳng đứng).
     - `gripCenterPos` (`x, y, z` trong không gian bàn, nằm trên cung quỹ đạo hợp lệ từ hai đệm khuỷu).
     - Cho mỗi VĐV: `elbowPadOffset (x, z)`, `elbowLiftY`, `shoulderOffset (x, y, z)`, `pronationAngle`, `wristCupAngle`, `wristDevAngle`, `fingerCurlHigh`, `fingerCurlLow`, `stamina`, `forearmPump`.
   - Tích phân vận tốc và góc bằng mô hình **Spring-Damper + Torque Resolution** ở Mục 4.3.
2. **Tầng 2 — Analytical 2-Bone IK + Procedural Hand Pose (Render Frame):**
   - Với mỗi VĐV: biết vị trí `Shoulder_Joint`, vị trí `Elbow_Pivot` (clamped trên `ElbowPad` + `elbowLiftY`), và vị trí `Wrist_Joint` (tính ngược từ `GripAnchor` trừ đi offset lòng bàn tay & góc `Wrist_Cup` / `Wrist_Dev`).
   - Áp dụng **Định lý Hàm số Cos (Law of Cosines / Analytical 2-Bone IK)** để xoay `Humerus_Bone` và `Elbow_Pivot` nối chính xác giữa `Shoulder` → `Elbow` → `Wrist` không có sai số trôi khớp.
   - Gán `Forearm_Twist` dọc xương quay, gán 2 góc cổ tay vào `Wrist_Joint`, và dùng procedural curl ôm khít các ngón tay vào collider bàn tay đối thủ.

**Ưu điểm:** Không bao giờ bị bug xuyên mặt bàn hay nổ khớp, độ nhạy điều khiển cực cao, dễ tinh chỉnh độ vui (game feel) và chạy mượt trên mọi nền tảng (WebGL/Three.js, 2.5D Canvas, Unity, Godot, Mobile).

#### Phương án B — Full Articulated Physics Engine (Rapier / Bullet / PhysX)
- Chỉ nên chọn nếu muốn làm game kiểu ragdoll hài hước hoặc mô phỏng sandbox.
- Bắt buộc dùng: **Featherstone / Reduced-Coordinate Articulation** (hoặc `substeps >= 8`, solver iterations `>= 16`), khớp `D6Joint` có angular motor damping cao, và **Compliant Soft Constraint** cho điểm khóa 2 bàn tay để tránh xung lực vô hạn (*impulse spike*).

### 7.3. Mẹo Thiết Kế Cho Game 2D / 2.5D (Nếu Codex làm bản Web nhẹ trước)
Nếu dựng bản MVP 2D / 2.5D góc nhìn trực diện ngang bàn (nhìn dọc trục `Z` hoặc góc 3/4):
- Vẫn giữ nguyên **Tầng 1 Biomechanical State Solver** đầy đủ 9 vector lực!
- Render cánh tay bằng các phân đoạn xương phân lớp (layered sprites hoặc SVG/Canvas procedural limbs):
  - Hiển thị trực quan **độ xoay bàn tay (`Pronation/Supination`)** bằng thay đổi góc nhìn mu bàn tay vs lòng bàn tay + vị trí ngón cái.
  - Hiển thị trực quan **góc cổ tay (`Cupping` vs `Cracked`)** bằng độ gập của khối bàn tay so với trục cẳng tay.
  - Hiển thị **vị trí vai (`Shoulder Commitment`)** di chuyển theo chiều ngang/sâu để người chơi thấy rõ lúc nào đối thủ chuẩn bị tung *Shoulder Press* hoặc phạm lỗi *Humerus Decline*.

---

## 8. Data Schema Chuẩn (TypeScript / JSON)

Codex có thể copy trực tiếp các interface sau làm `src/types/armWrestling.ts` (hoặc chuyển sang C#/GDScript tương đương):

```typescript
export type HandSide = "right" | "left";

export type ArmArchetype =
  | "toproller"
  | "hook_specialist"
  | "shoulder_presser"
  | "open_arm_defender";

/** Kích thước giải phẫu cố định của 1 vận động viên (đơn vị: mét & N·m) */
export interface ArmAnatomyProfile {
  id: string;
  name: string;
  archetype: ArmArchetype;

  // Chiều dài các đoạn xương (ảnh hưởng trực tiếp đòn bẩy & chiều cao grip)
  humerusLengthM: number;       // 0.30 - 0.36
  forearmLengthM: number;       // 0.25 - 0.31 (dài -> lợi Toproll/Rising; ngắn -> lợi Hook)
  handLengthM: number;          // 0.17 - 0.22 (dài -> bọc sâu ngón cái đối thủ)
  palmWidthM: number;           // 0.085 - 0.115
  wristThicknessFactor: number; // 0.85 - 1.25 (kháng bẻ cổ tay)

  // Chỉ số lực tối đa theo 9 vector cơ sinh học (chuẩn hóa 0..100 hoặc Newton/N·m)
  maxForces: {
    backPressure: number;
    sidePressure: number;
    pronation: number;
    supination: number;
    cupping: number;
    rising: number;
    chopping: number;
    fingerContainment: number;
    tricepsPress: number;
  };

  // Độ bền gân & thể lực
  staminaMax: number;
  forearmPumpResistance: number; // Giảm tốc độ tụt lực cẳng tay (Cupping/Fingers)
  tendonLockTolerance: number;   // Khả năng chịu tải ở góc khuỷu mở (140°-160°)
}

/** Trạng thái động học tức thời của các khớp 1 bên tay (đơn vị: độ & mét) */
export interface ArmJointState {
  // Vị trí tương đối của vai và khuỷu so với tâm đệm khuỷu
  shoulderOffsetM: { x: number; y: number; z: number };
  elbowPadOffsetM: { x: number; z: number }; // Bị giới hạn trong [-0.089, +0.089]
  elbowLiftM: number;                        // > 0.015 => Elbow Foul

  // Các góc khớp giải phẫu cốt lõi
  shoulderInternalRotDeg: number; // [-75 (IntRot), +45 (ExtRot)]
  elbowFlexionDeg: number;        // [45 (tight), 165 (open)]
  forearmTwistDeg: number;        // [-80 (Supination), +80 (Pronation)]
  wristCupDeg: number;            // [-60 (Cracked), +55 (Cupped)]
  wristDevDeg: number;            // [-35 (Chopping), +25 (Rising)]

  // Độ gập ngón tay (0 = bung hoàn toàn, 1 = siết tối đa)
  thumbLock: number;
  highFingerCurl: number; // Index + Middle
  lowFingerCurl: number;  // Ring + Pinky

  // Trạng thái sinh lý & rủi ro
  stamina: number;            // 0..1
  forearmPump: number;        // 0..1 (tăng dần khi gồng Cupping/Fingers, làm giảm lực ngón)
  humeralTorqueRisk: number;  // 0..1 (>= 0.85 kích hoạt cảnh báo Break-Arm)
}

/** Input chuẩn hóa [0..1] hoặc [-1..1] từ người chơi hoặc AI */
export interface AthleteForceInput {
  backPressure: number;      // 0..1
  sidePressure: number;      // 0..1
  pronationAxis: number;     // -1 (Supination) .. +1 (Pronation)
  wristCupAxis: number;      // -1 (Relax/Flop)  .. +1 (Max Cupping)
  wristDevAxis: number;      // -1 (Chopping)    .. +1 (Rising)
  fingerGrip: number;        // 0..1 (Containment; giảm về 0 có thể chủ động Slip)
  shoulderCommit: number;    // 0..1 (Đưa vai sát tay để kích hoạt Press)
  tricepsPress: number;      // 0..1 (Hiệu lực cao khi shoulderCommit >= 0.7)
}

/** Trạng thái vùng tiếp xúc bàn tay & toàn cục trận đấu */
export interface MatchBiomechanicsState {
  handSide: HandSide;
  phase: "setup" | "grip_fight" | "ready_go" | "active" | "strap_setup" | "ended";

  // Góc trung tâm trận đấu (-90 = A thắng/Pin phía -X, +90 = B thắng/Pin phía +X)
  centerAngleDeg: number;
  centerAngularVelDegPerSec: number;

  // Tâm khóa bàn tay trong World Space (m)
  gripAnchorPosM: { x: number; y: number; z: number };
  gripHeightBiasCm: number; // > 0 có lợi cho A (cao hơn), < 0 có lợi cho B

  // Ma sát & trạng thái dây đai
  isStrapped: boolean;
  gripFriction: number; // Mặc định ~0.65 (có phấn chalk -> 0.85, mồ hôi -> 0.45)
  slipMeter: number;    // 0..1 (>= 1.0 => Trigger Slip -> Strap Mode)

  athleteA: ArmJointState;
  athleteB: ArmJointState;
  foulsA: number;
  foulsB: number;
}

/** Hằng số kích thước bàn chuẩn WAF (đơn vị: mét, hệ tọa độ Right-Handed tâm bàn) */
export const WAF_TABLE_DIMENSIONS = {
  tableWidthX: 0.914,            // 36 in (ngang giữa 2 hand pegs)
  tableDepthZ: 0.660,            // 26 in (sâu giữa 2 đấu thủ)
  tableHeightStandingY: 1.016,   // 40 in
  tableHeightSitDownY: 0.711,    // 28 in
  elbowPadSize: 0.178,           // 7 in x 7 in (EVW: 0.203)
  elbowPadHeightY: 0.051,        // 2 in
  elbowPadEdgeInsetZ: 0.051,     // 2 in từ mép bàn mỗi VĐV
  elbowPadHalfOverlapX: 0.0445,  // Tâm lệch ±4.45 cm -> chồng lấp 8.9 cm (1/2 pad)
  elbowPadCenterARight: { x: 0.0445, y: 0.051, z: 0.190 },
  elbowPadCenterBRight: { x: -0.0445, y: 0.051, z: -0.190 },
  pinPadLength: 0.254,           // 10 in
  pinPadWidth: 0.051,            // 2 in
  pinPadHeightY: 0.102,          // 4 in (cao hơn mặt đệm khuỷu 5.1 cm)
  handPegHeightY: 0.152,         // 6 in
  handPegDiameter: 0.0254,       // 1 in
  handPegOffsetX: 0.4316,        // Nằm tại (±0.4316, 0, 0)
  elbowFoulLiftThresholdM: 0.015,
  pinTriggerAngleDeg: 78,        // Góc xấp xỉ khi cổ tay/bàn tay chạm mặt trên PinPad
} as const;
```

---

## 9. Tỷ Lệ Xương & Cân Bằng Archetype Nhân Vật

Chiều dài xương và tỷ lệ giải phẫu là cơ chế tạo chiều sâu RPG/Fighting cực kỳ tự nhiên cho game Arm Wrestling:

| Archetype | Tỷ lệ Xương (Humerus / Forearm / Hand) | Chỉ số nổi trội | Phong cách chơi & Điểm yếu |
| :--- | :--- | :--- | :--- |
| **Long-Lever Toproller** | Cẳng tay dài (`0.30 m`), bàn tay to (`0.21 m`) | `Pronation`, `Rising`, `Back Pressure` | Dễ chiếm `gripHeightBias` ngay từ Setup; phá cổ tay đối thủ nhanh. Yếu hơn khi bị kéo sát vai vào thế Hook vì cánh tay đòn dài đòi hỏi lực xoay vai lớn hơn. |
| **Compact Hook Specialist** | Cẳng tay ngắn (`0.26 m`), cổ tay dày (`1.2x`) | `Cupping`, `Supination`, `Side Pressure` | Khó bị bẻ ngửa cổ tay; khi đã khóa được góc khuỷu `< 80°`, lực ép ngang cực kỳ ổn định. Khó chịu khi gặp Toproller tay quá dài khiến ngón tay không bọc hết. |
| **Heavy Shoulder Presser** | Vai rộng, xương cánh tay khỏe (`0.34 m`) | `Triceps Press`, `Side Pressure`, `Chopping` | Có thể cố tình chấp nhận bị bẻ cổ tay (*Flop-Wrist*) để dồn vai đè thẳng xuống Pin Pad. Sợ bị đối thủ cắt góc bằng `Back Pressure` kéo thẳng khuỷu trước khi kịp đưa vai vào. |
| **Open-Arm Defender (King's Move)** | Cẳng tay dài (`0.29 m`), độ chịu gân cao | `Pronation`, `Tendon Lock`, `Stamina` | Cực lỳ ở vùng thủ góc khuỷu mở (`140°–160°`), rút cạn stamina đối thủ rồi phản công. Rủi ro cao nhất dính **Humerus Decline Foul** và yếu trước `Shoulder Press`. |

---

## 10. Vòng Đời Trận Đấu, Mapping Điều Khiển & Checklist Kiểm Thử Cho Codex

### 10.1. State Machine Vòng Đời Hiệp Đấu

```mermaid
stateDiagram-v2
    [*] --> Setup: Đặt khuỷu lên đệm, căn vai
    Setup --> GripFight: Trọng tài chỉnh ngón cái và tâm bàn
    GripFight --> ReadyGo: Hai bên đạt Setup hợp lệ
    ReadyGo --> ActiveMatch: Hiệu lệnh GO!
    ActiveMatch --> StrapSetup: Slip hợp lệ khi chưa buộc dây đai
    StrapSetup --> ReadyGo: Khóa isStrapped = true
    ActiveMatch --> FoulPause: Elbow Foul / Humerus Decline / Break-Arm Stop
    FoulPause --> Setup: Fouls < 2 - Restart hiệp
    FoulPause --> MatchEnd: Fouls == 2 - Xử thua hiệp
    ActiveMatch --> MatchEnd: Cổ tay hoặc bàn tay chạm PinPad
    MatchEnd --> [*]
```

### 10.2. Gợi ý Mapping Điều Khiển Cho Người Chơi (Đơn giản mà vẫn có đủ chiều sâu xương/khớp)
Không nên bắt người chơi bấm 9 nút rời rạc cùng lúc. Hãy ánh xạ trực quan (Gamepad hoặc Keyboard/Mouse):
- **Cần trái / `WASD` (Vector chính):**
  - Kéo lùi (`S` / Left Stick Down) → **Back Pressure** (đóng góc khuỷu, kéo về mình).
  - Đẩy ngang về phía Pin (`A` / Left Stick Left cho tay phải) → **Side Pressure**.
  - Đẩy chéo tới + ngang (`W+A`) → **Shoulder Commit + Triceps Press** (chồm vai ép xuống).
- **Cần phải / Chuột hoặc cụm `I/J/K/L` (Điều khiển Cổ tay & Xương quay — "Hand Control"):**
  - Xoay/Kéo sang trái hướng ngón cái (`J` hoặc `Q` / Right Stick Left) → **Pronation** (Toproll).
  - Xoay ngược sang phải (`L` hoặc `E` / Right Stick Right) → **Supination + Cupping** (Hook).
  - Lên (`I` / Right Stick Up) → **Rising** (Nâng cổ tay).
  - Xuống (`K` / Right Stick Down) → **Chopping** (Chặt mép ngón út).
- **Cò / Phím giữ (`Space` hoặc `Shift`):**
  - Giữ để siết **Finger Containment** (tiêu hao stamina / tăng `forearmPump`). Nhả khi bị ép gắt ở giữa bàn để chủ động **Slip** sang **Strap Mode**.

### 10.3. Visual & HUD Feedback Gắn Trực Tiếp Lên Xương (UX Quan Trọng)
- **Tô màu áp lực trên các khớp (Biomechanical Heatmap Overlay — tùy chọn bật/tắt):**
  - Cổ tay chuyển cam/đỏ khi `wristCupDeg < -20°` (báo hiệu sắp mất khóa cổ tay).
  - Xương `Humerus` nhấp nháy đỏ + cảnh báo giọng nói khi `humeralTorqueRisk > 0.8`.
- **Đồng hồ mini trực quan:**
  - Thanh **Wrist Control** (Cupped ↔ Cracked) và **Pronation/Supination Gauge**.
  - Thanh **Slip Meter** (đầy → cắt cảnh ngắn buộc dây đai đỏ/đen quanh hai cổ tay).
  - Chỉ báo vị trí **Olecranon trên Elbow Pad** (mini-pad 2D góc màn hình để người chơi biết khuỷu mình sắp trượt ra khỏi mép đệm hay chưa).

### 10.4. Acceptance Criteria (Checklist Kiểm Thử Tự Động Cho Codex)
Sau khi Codex hoàn tất engine mô phỏng, hãy chạy các test case cơ học sau để xác nhận đúng giải phẫu:
1. **Test Pronation vs Cupping:** Đấu thủ A dồn `Pronation = 1.0`, Đấu thủ B giữ `Cupping = 0.2` → `athleteB.wristCupDeg` phải bị bẻ xuống giá trị âm (`< -20°`) và lực `SidePressure` hiệu dụng của B phải giảm rõ rệt.
2. **Test Forearm Twist Isolation:** Khi `forearmTwistDeg` thay đổi từ `-70°` sang `+70°`, vị trí `Elbow_Pivot` và góc xoay trục `Humerus` phải **không bị xoắn lệch theo** (chỉ `Forearm_Radius` / `Forearm_Twist` và bàn tay xoay).
3. **Test Flop-Wrist Press:** Khi `wristCupDeg = -40°`, nếu `shoulderCommit = 0` thì lực đẩy yếu; khi `shoulderCommit = 1.0` + `tricepsPress = 1.0`, lực hướng xuống Pin Pad phải tăng mạnh trở lại.
4. **Test Elbow Pad Constraint & Foul:** Đẩy `elbowPadOffsetM` vượt quá `±0.089 m` hoặc `elbowLiftM > 0.015 m` phải kích hoạt đúng `Elbow Foul`.
5. **Test Humerus Decline:** Khi `centerAngleDeg` đang nghiêng về phía thua và `shoulderPos.y < elbowPos.y` vượt quá grace time `0.5s` phải kích hoạt `Humerus Decline Foul`.
6. **Test Slip to Strap Transition:** Khi `isStrapped = false` và cả hai kéo `BackPressure` lớn với `fingerGrip` thấp, `slipMeter` phải tăng tới `1.0`, chuyển sang `strap_setup` → bật `isStrapped = true`, sau đó `slipMeter` luôn khóa bằng `0`.
7. **Test Break-Arm Safety Warning:** Khi `shoulderInternalRotDeg > +30°` (xoay ngoài) trong lúc vẫn đẩy `sidePressure > 0.7`, `humeralTorqueRisk` phải vượt ngưỡng cảnh báo `0.85`.
