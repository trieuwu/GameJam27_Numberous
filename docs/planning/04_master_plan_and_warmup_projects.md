# 04. Master Plan (30/12 – 26/01), Warm-up Projects & Chiến Lược CV Senior

> **Nguyên tắc sử dụng tài liệu này:** Toàn bộ phân vai, warm-up và lịch trình dưới đây đều là **Optional Choices (Menu lựa chọn)** để cả team 7 người tự thảo luận và chốt theo hướng mình muốn (bao gồm định hướng **Story-Rich**; bỏ mặc định gói gọn 5–10 phút vì không recommend trong thị trường AI Slop).

## 1. Gợi Ý Phân Quyền Đội Hình 7 Người (Optional — Tự Điều Chỉnh)

Để 7 veteran đạt sức mạnh gấp 3 lần thay vì tự cản đường nhau, phân tách rõ **Owner từng trục**:

| Vai trò | Chức năng chính | Sở hữu thư mục / module |
| :--- | :--- | :--- |
| **Dev #1 — Core Gameplay & Feel** | Character Controller, Core Verb, Input, Hitstop/Juice, Camera feel. | `scenes/entities/player/`, `core/juice/` |
| **Dev #2 — Architecture & Tools** | Game Loop/State, EventBus, Data Resources, Scene Flow, Export/Build CI, Editor Tools cho Art. | `core/`, `resources/`, `tools/` |
| **Dev #3 — Tech Art & Rendering** | **Cầu nối sống còn Dev–Art:** SubViewport 3D-Pixel, Cel/Outline/Dither Shaders, Lighting/Post-process, Procedural VFX/IK. | `shaders/`, `scenes/vfx/`, `lighting_rig` |
| **Dev #4 — Systems, Narrative/UI & Audio** | Dialogue/Narrative systems (`Dialogue Manager` / `Dialogic 2` nếu làm Story-Rich), AI/Encounter/Puzzle logic, Diegetic UI/UX, Audio implementation (Foley/Music mixer), QA & Release Candidate. | `scenes/ui/`, `scenes/narrative/`, `audio` |
| **Art #1 — Art Director & Env Lead** | Color Script, Lighting Mood, Environment Modular Kit, Composition, giữ thống nhất thị giác 3 người. | `assets/models/env/`, `scenes/levels/art/` |
| **Art #2 — Hero & Animation Lead** | Nhân vật chính, Hero Props, Silhouette, Rigging & Keyframe Animation có cá tính (smear/stepped). | `assets/models/hero/`, animations |
| **Art #3 — Props, VFX, UI & Key Art** | Interactive Props, VFX textures/meshes, Stylized UI Assets, Typography, **Key Art & Cover (CV + Itch)**. | `assets/models/props/`, `assets/textures/ui/` |

> **2 vai kiêm nhiệm bắt buộc:**
> - **Creative Tie-breaker (1 người):** Quyết định phương án cuối khi tranh luận quá 10 phút.
> - **Scope Killer / Timekeeper (1 người):** Giữ mốc giờ, mạnh tay cắt tính năng khi chậm nhịp.

---

## 2. Chiến Lược Tận Dụng Luật BTC ("Chỉ Cần Có Sản Phẩm")

Vì BTC không cấm chuẩn bị nền tảng trước, hãy chia rạch ròi:
- **Chuẩn bị hoàn chỉnh TRƯỚC 21/01 (Nền tảng trung lập với Theme):**
  - Toàn bộ **Godot Jam Core Kit** (SceneFlow, AudioRig, Juice, EventBus, DevCapture, 1-click Build).
  - Bộ **Shader & Post-Process Presets** (3D-Pixel SubViewport rig, Cel/Outline/Dither/PSX shader, 4 bộ Color Script/Lighting).
  - **Base Movement & Interaction Controllers** (1 bản 3D Kinematic/Arena Controller + 1 bản First-Person/Tabletop Raycast Interaction Controller để theme nào ra cũng chọn dùng ngay!).
  - **Thư viện Base Material / Noise / Brush / Font / SFX nền** sạch bản quyền.
- **Làm mới 100% TRONG 60 GIỜ JAM (24/01 – 26/01):**
  - Ý tưởng, cốt truyện, Core Twist, thiết kế màn chơi, nhân vật, môi trường, âm thanh foley đặc thù — đảm bảo sản phẩm bám sát đề bài BTC và giữ trọn vẹn lửa sáng tạo của Game Jam!

---

## 3. Lộ Trình 3 Tuần Chuẩn Bị (30/12 – 21/01) + Buffer (22–23/01)

### TUẦN 1 (31/12 – 05/01): Khóa Nền Tảng & 2 Dự Án Warm-up Tách Nhánh

#### Mốc 1.1 — Buổi Kickoff Team (31/12 hoặc 01/01 — 2 tiếng)
- Chốt 1 phiên bản Godot 4 duy nhất (nén bộ cài portable dùng chung) + Git Repo + Git LFS.
- Chốt phân vai 7 người + Tie-breaker + Scope Killer + Audio Direction.
- Đọc nhanh [File 01](./01_visual_styles_and_anti_ai_slop.md) và chọn **2 ứng viên Visual Style** để Team Art test thử.

#### Mốc 1.2 — Warm-up Project Dev: *"Jam Core Kit + Kinetic Greybox Toy"* (01/01 – 05/01)
- **Mục tiêu:** 4 Dev làm quen nhịp độ code chung trên Godot 4, khóa kiến trúc không xung đột `.tscn`/`.uid`, hoàn thiện Core Kit.
- **Deliverable:**
  1. Repo **Godot Jam Core Kit** sạch, chạy ổn, xuất được build Windows (và WebGL nếu cần) trong < 3 phút.
  2. **1 bản chơi thử Greybox (làm tập trung 4–6 tiếng cuối tuần 03–04/01):** Chỉ 1 đấu trường xám + 1 nhân vật hình trụ + 1 mechanic sướng tay (vd: nhảy đập hất văng 100 khối hộp bằng Jolt Physics + hitstop + camera trauma + SFX pitch random).
- **Tiêu chí đạt (Acceptance Criteria):**
  - 4 Dev làm trên 4 nhánh khác nhau và merge về `main` với **0 lỗi hỏng scene**.
  - Bấm phím `F9` chụp được screenshot tự động, bấm nút xuất build chạy tốt trên máy khác.

#### Mốc 1.3 — Warm-up Project Art: *"1-Corner Look-Dev Diorama"* (01/01 – 05/01)
- **Mục tiêu:** 3 Artist + Dev #3 (Tech Art) sản xuất **sản phẩm demo chạy LIVE trong Godot 4**, kiểm tra toàn bộ pipeline **Blender → `.glb` → Inherited Scene → Shader/Lighting**.
- **Đề bài demo (không phụ thuộc theme jam):** Dựng 1 góc tiểu cảnh nhỏ cỡ **1 khung hình gameplay** (vd: *1 trạm chờ xe buýt giữa rừng đêm*, hoặc *1 góc xưởng sửa đồ cũ trên đảo nổi*).
- **Deliverable bắt buộc chạy trong Godot 4:**
  - 1 Hero Character (low-poly có `Idle-loop` + 1 action anim).
  - 1 cụm Environment (sàn, tường/địa hình, 3–5 Props dùng trim-sheet / pixel texture).
  - 1 VFX nhỏ (khói/lửa/bụi) + 1 mẫu UI widget / font test.
  - **Render thử 2 Look-Dev Preset trên cùng 1 cảnh đó:**
    - *Look A:* **3D-Pixel / Low-Poly Arcade** (kiểu *Megabonk / A Short Hike*).
    - *Look B:* **Stylized Cel-Ink / Tactile Lo-Fi** (kiểu *Sable / Mouthwashing*).
- **Tiêu chí đạt:**
  - Art sửa mesh trong Blender, export đè `.glb` → Godot tự cập nhật mượt không lỗi scale/rotation/collider.
  - Đo được tốc độ thực tế: *1 Hero mất mấy giờ? 1 Prop mất mấy phút?*
  - **Tối 05/01:** Cả team xem 2 bản Demo chạy thật 60fps → **Chốt cứng 1 Signature Visual Style**!

---

### TUẦN 2 (06/01 – 12/01): Diễn Tập Thực Chiến — 1-Day Mini-Jam (7 Người)

- **Chuẩn bị (06/01 – 09/01):**
  - Chốt 2 Base Controller trong Core Kit (1 bản 3D Action/Movement + 1 bản First-Person/Tabletop Interaction).
  - Art hoàn thiện bộ **Material / Texture / Trim-sheet / Brush Template** theo Style đã chọn tối 05/01.
- **Sự kiện chính — *"Mini-Jam Dry Run"* (10/01 hoặc 11/01 — 8 đến 12 tiếng tập trung):**
  - Bốc ngẫu nhiên 1 theme jam cũ (vd: *"Roots"*, *"Duality"*, *"Make Me Laugh"*, *"Signal"*).
  - Chạy đúng quy trình nén của buổi Jam thật:
    - **Giờ 0 – 1:** Áp công thức Theme Twist → Chốt 1-Page GDD + Asset Budget.
    - **Giờ 1 – 8:** Dev dựng Core Loop bằng greybox song song Art sản xuất theo Style Guide. Tích hợp liên tục mỗi 2 tiếng.
    - **Giờ 8 – 10:** Ghép Lighting, VFX, Audio, Title Screen đơn giản, xuất build chạy thật!
  - **Deliverable:** 1 bản **Playable Vertical-Slice Demo (1–2 phút chơi)** có Art thật, Shader thật, Audio thật.
- **Họp Post-mortem (1 tiếng ngay sau khi xong — 11/01 hoặc 12/01):**
  - Điểm nghẽn lớn nhất giữa Dev và Art nằm ở đâu?
  - File nào bị merge conflict? Vì sao?
  - Thời gian thực tế bị đội bao nhiêu % so với ước lượng?
  - Dev #2 cần viết thêm script/import preset gì trong Tuần 3 để tăng tốc gấp đôi?

---

### TUẦN 3 (13/01 – 21/01): Vá Lỗi Pipeline, Vũ Khí Hóa Tech/Art & Freeze

- **13/01 – 19/01 (Hardening Sprint):**
  - **Dev Team:**
    - Vá sạch mọi lỗi lộ ra ở Mini-Jam Tuần 2.
    - Nâng cấp **1–2 Signature Tech Flex** (vd: Stencil/Outline polish, MultiMesh spawner, IK foot placement, FFT audio-reactive shader, procedural spring physics).
    - Tối ưu hóa kịch bản Import `.glb` tự động (Import Presets trong Godot).
  - **Art Team:**
    - Chốt **Mini Art Bible (1–2 trang)**:
      - **4 bộ Color Script + Lighting Presets** dựng sẵn trong Godot (`Warm`, `Mystery`, `Tense`, `Vibrant`) để theme nào rơi xuống cũng đổi mood trong 10 phút.
      - **2–3 cặp Typography** sạch bản quyền.
      - Bộ **Base Masks / Noise / Paper Grain / Halftone** dùng chung.
    - Đánh bóng lại bản Demo Tuần 2 thành **Quality Benchmark** (*"Game jam thật tối thiểu phải đạt chất lượng này"*).
  - **Audio Prep:** Chuẩn bị kho SFX nền sạch bản quyền + thử nghiệm nhanh quy trình thu Foley bằng điện thoại/mic + xử lý nhanh (Audacity / Reaper / SFXR).
- **20/01 – 21/01 (FREEZE & PRE-FLIGHT):**
  - **Đóng băng toàn bộ** Core Kit, Shader, Art Bible, Engine version. Không cài thêm plugin mới!
  - Chạy **Pre-flight Check** trên cả 7 máy: mở được repo, kéo/đẩy Git mượt, xuất build thành công, kiểm tra ổ điện, bảng vẽ, chuột, tai nghe, 4G/LAN dự phòng.
- **22/01 – 23/01 (BUFFER NGHỈ NGƠI BẮT BUỘC):**
  - Ngừng làm việc kỹ thuật. Ngủ đủ 8 tiếng/ngày để bước vào 24/01 với trạng thái tinh thần sắc bén nhất.

---

## 4. Kịch Bản Tác Chiến 60 Tiếng Offline Jam (24/01 – 26/01)

| Mốc thời gian | Giai đoạn | Mục tiêu sống còn (Definition of Done) |
| :--- | :--- | :--- |
| **Giờ 0 – 2** | **Theme Twist & GDD** | Lọc bỏ Top 5 cliché → Ghép Archetype → Chốt **1-Page GDD + Mockup Screenshot + Asset Budget**. |
| **Giờ 2 – 6** | **Greybox & Look Key** | **Mốc sinh tử Giờ 6:** Dev phải có **Greybox chơi được Core Verb**; Art có **Color Key + Silhouette Sketch**. Nếu bấm chơi chưa thấy vui → **Pivot ngay tại Giờ 6!** |
| **Giờ 6 – 24** *(Hết Ngày 1)* | **Vertical Slice First** | **Không dàn trải!** Hết Ngày 1 phải có **1 phân đoạn 60 giây đạt 100% chất lượng cuối** (Art thật + Shader/Lighting thật + Audio + Core Loop). Chụp ngay ảnh/clip mốc 24h! |
| **Giờ 24 – 42** *(Ngày 2)* | **Content & Escalation** | Mở rộng nội dung theo cấu trúc 3 hồi ngắn: *Học không chữ (1p) → Đẩy Twist (3p) → Cao trào & Ending (1–2p)*. **Giờ 42–44: FEATURE FREEZE CỨNG** (cấm tuyệt đối thêm tính năng mới!). |
| **Giờ 42 – 56** *(Sáng/Trưa Ngày 3)* | **Playtest, Juice & Capture** | Nhờ 3–5 người từ đội khác tại chỗ offline chơi thử (quan sát im lặng, không giải thích). Đẩy max Juice, âm thanh, Title Screen sống động (dùng chính cảnh game live làm nền). Quay GIF & chụp Key Art. |
| **Giờ 56 – 60** | **Lock & Ship** | Đóng bản **Release Candidate sớm trước deadline 2–3 tiếng**. Test trên 1 máy sạch khác. Hoàn thiện trang nộp bài & bài pitch nhấn mạnh yếu tố **100% Human Handcrafted**. |

---

## 5. Checklist Đóng Gói Thành Tài Sản CV Senior (Bắt Đầu Từ Trong Jam!)

### Trong lúc Jam (tốn 5 phút mỗi 6 tiếng, giá trị vô hạn cho CV)
- [ ] Bấm `F9` lưu screenshot tiến độ vào các mốc: **Giờ 6 (Greybox) → Giờ 18 → Giờ 24 (Vertical Slice) → Giờ 42 (Content Lock) → Giờ 56 (Final Polish)**.
- [ ] Quay 1 đoạn clip ngắn **15 giây** cho mỗi mốc trên → ghép thành video timelapse *"60 Hours of Human Craft (Zero AI)"* cực kỳ viral.
- [ ] Chụp **Before / After** tắt & bật Custom Shader + Lighting.

### Hậu Jam (27/01 – 02/02 — chỉ cần 1–2 buổi nhẹ nhàng)
- [ ] **Post-jam Polish Patch (tối đa 1 buổi):** Vá bug chí mạng, hoàn thiện bản WebGL/Windows sạch trên itch.io.
- [ ] **Gói CV Senior GameDev (GitHub + LinkedIn + Portfolio):**
  - 1 Video 60s show gameplay + debug overlay/tech breakdown.
  - 1 Bài Case Study ngắn gồm: Sơ đồ kiến trúc (EventBus / Resource / Inherited `.glb`), phân tích **1 Technical Flex** (vd: 3D-Pixel Subpixel Camera / Jolt Physics Horde / Stencil Mechanic), và bài học điều phối 4 Dev + 3 Art trong 60h.
- [ ] **Gói CV Senior GameArt (ArtStation + Portfolio):**
  - Key Art / Cover chuẩn studio.
  - In-engine Beauty Shots (chạy thật trong Godot 4, có chú thích rõ *Real-time in Godot 4*).
  - Breakdown Sheet: Wireframe + UV/Trim-sheet + Texture density + Shader/Lighting Before→After + Animation turntable/GIF.
  - Đoạn mô tả ngắn vai trò **Art Direction / Pipeline Lead** giữ đồng nhất 3 Artist trong 2.5 ngày.
