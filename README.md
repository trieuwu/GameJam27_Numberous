<div align="center">

# TEAM NUMBEROUS — GAME JAM 2027

**Deliberate Human Craft · Godot 4 · 60-Hour Offline Game Jam (24/01 – 26/01)**

[![Team](https://img.shields.io/badge/Team-Numberous_(7_Veterans)-ff5e3a?style=for-the-badge)](./TEAM.md)
[![Compare](https://img.shields.io/badge/So_Sánh_3_Concept-Xem_Trực_Tuyến-3ee6b0?style=for-the-badge)](https://htmlpreview.github.io/?https://github.com/trieuwu/GameJam27_Numberous/blob/main/concepts/concept_comparison.html)
[![Slide](https://img.shields.io/badge/Slide_Họp-Kickoff_Deck-5fa8ff?style=for-the-badge)](https://htmlpreview.github.io/?https://github.com/trieuwu/GameJam27_Numberous/blob/main/docs/slides/01_kickoff_deck.html)
[![License](https://img.shields.io/badge/License-MIT_Code_%7C_ARR_Story_%26_Assets-f6c453?style=for-the-badge)](./LICENSE)

*Kho ý tưởng, tài liệu nghiên cứu – lập kế hoạch, slide họp và báo cáo chiến dịch **Offline Game Jam 2027** của **Team Numberous (4 Dev + 3 Art)**.*

[Hướng Dẫn Cho Art / Non-Tech](#-hướng-dẫn-xem-github--file-html-cho-ae-art--non-tech) ·
[Bắt Đầu Nhanh](#-1-bạn-nên-đọc-gì-trước-theo-vai-trò) ·
[3 Hướng Concept](#-2-kho-3-hướng-concept-chuẩn-hóa-cho-cả-art--non-tech) ·
[Planning & Slide](#-3-thư-viện-planning-slide-họp--báo-cáo-docs) ·
[Đội Hình & Lộ Trình](#-4-đội-hình--lộ-trình-chiến-dịch) ·
[Cấu Trúc Folder](#-5-cấu-trúc-thư-mục-repo)

</div>

---

## 🎨 Hướng Dẫn Xem GitHub & File HTML (Cho AE Art & Non-Tech)

> Không cần biết code hay cài Git — chỉ cần nhớ đúng **3 ý này** là dùng repo cực mượt:

1. **Đọc tài liệu chữ (`.md`):** Bấm thẳng vào bất kỳ link nào trong trang này là đọc đẹp ngay trên GitHub. Với mỗi ý tưởng (`no1`, `no2`, `no3`), cứ mở file **`OVERVIEW.md`** trước để nắm nhanh trong 3 phút.
2. **Xem các file trực quan (`.html` — Bảng so sánh & Slide họp):**  
   *Lưu ý: Trên GitHub, bấm thẳng vào file `.html` sẽ chỉ hiện **mã code** chứ không hiện giao diện đẹp. Hãy xem bằng 1 trong 2 cách siêu dễ sau:*
   - **Cách 1 — Xem ngay 1 click trên trình duyệt (nhanh nhất, không cần tải):**
     - 🌐 **[Xem Online: Trang So Sánh 3 Concept](https://htmlpreview.github.io/?https://github.com/trieuwu/GameJam27_Numberous/blob/main/concepts/concept_comparison.html)**
     - 🌐 **[Xem Online: Slide Họp Kickoff](https://htmlpreview.github.io/?https://github.com/trieuwu/GameJam27_Numberous/blob/main/docs/slides/01_kickoff_deck.html)** *(dùng phím `←` `→` chuyển slide, `F` toàn màn hình)*
   - **Cách 2 — Tải về máy xem offline mượt 100% (không cần cài Git):**  
     Bấm nút xanh **`<> Code`** ở góc trên bên phải trang GitHub → chọn **`Download ZIP`** → giải nén → nhấp đúp mở file `concepts/concept_comparison.html` hoặc `docs/slides/01_kickoff_deck.html` bằng Chrome / Edge / Safari.
3. **Góp ý / Đề xuất ý tưởng:** Bấm tab **Issues** trên thanh menu GitHub → **New Issue** → chọn mẫu góp ý là xong.

---

## 🧭 1. Bạn Nên Đọc Gì Trước? (Theo Vai Trò)

> Không cần đọc hết cả repo ngay từ đầu — chọn đúng lối đi cho vai trò của bạn:

| Bạn là ai? | Bước 1 (2 phút) | Bước 2 (5–10 phút) | Bước 3 (Khi cần đào sâu) |
| :--- | :--- | :--- | :--- |
| **🎨 Team Art & Non-Tech** *(Ưu tiên dễ hình dung, không thuật ngữ code)* | Xem trực tiếp **[Trang So Sánh 3 Concept](https://htmlpreview.github.io/?https://github.com/trieuwu/GameJam27_Numberous/blob/main/concepts/concept_comparison.html)** *(file gốc: [concept_comparison.html](./concepts/concept_comparison.html))* | Đọc 3 bản tóm tắt chuẩn hóa 1 trang: [No.1](./concepts/no1/OVERVIEW.md) · [No.2](./concepts/no2/OVERVIEW.md) · [No.3](./concepts/no3/OVERVIEW.md) | Xem [01_visual_styles_and_anti_ai_slop.md](./docs/planning/01_visual_styles_and_anti_ai_slop.md) |
| **⚙️ Team Dev & Tech Art** *(Kiến trúc, Shader, Git)* | Mở **[concepts/concept_comparison.html](./concepts/concept_comparison.html)** (chuyển tab *Team Dev*) | Đọc [03_godot4_tech_and_art_pipeline.md](./docs/planning/03_godot4_tech_and_art_pipeline.md) & [CONTRIBUTING.md](./CONTRIBUTING.md) | Đọc file `production_godot4.md` trong thư mục `details/` từng concept |
| **🗣️ Cả Team Chuẩn Bị Họp** | Mở Slide **[Kickoff Deck (Xem Online)](https://htmlpreview.github.io/?https://github.com/trieuwu/GameJam27_Numberous/blob/main/docs/slides/01_kickoff_deck.html)** | Mở **[Trang So Sánh 3 Concept](https://htmlpreview.github.io/?https://github.com/trieuwu/GameJam27_Numberous/blob/main/concepts/concept_comparison.html)** để cả team chốt & vote | Ghi kết quả chốt vào [TEAM.md](./TEAM.md) & [docs/reports/](./docs/reports/README.md) |

---

## 🎯 2. Kho 3 Hướng Concept (Chuẩn Hóa Cho Cả Art & Non-Tech)

Cả 3 hướng ý tưởng đều được chuẩn hóa theo **cùng 1 form chuẩn** ([CONCEPT_TEMPLATE.md](./concepts/CONCEPT_TEMPLATE.md)): đọc `OVERVIEW.md` để nắm nhanh trong 3 phút, cần đào sâu truyện gốc / kịch bản / kỹ thuật mới mở thư mục `details/`.

> **🌟 Xem bản so sánh trực quan đầy đủ (Biểu đồ Radar + Bảng màu + Góc nhìn Art/Dev/Non-Tech + Bảng Vote):**  
> 👉 **[Bấm xem trực tiếp trên trình duyệt (1 click)](https://htmlpreview.github.io/?https://github.com/trieuwu/GameJam27_Numberous/blob/main/concepts/concept_comparison.html)** · *(hoặc mở offline file [concepts/concept_comparison.html](./concepts/concept_comparison.html) sau khi tải repo)*.

| Hướng | Tóm tắt nhanh (1 câu) | Tỉ lệ Chữ / Chơi | Bản chuẩn dễ đọc (Art / Non-Tech) | Tài liệu chuyên sâu (`details/`) |
| :---: | :--- | :---: | :--- | :--- |
| **No.1** | ***Neo-Thăng Long 2822*** — Phiêu lưu Việt-Biopunk điện ảnh: lính đánh thuê cơ khí chui xuống biển hoa anh túc đỏ, phải *tự gây đau* để chống ảo giác. | 50% / 50% | 👉 **[No.1 OVERVIEW](./concepts/no1/OVERVIEW.md)** | [Truyện gốc](./concepts/no1/details/story_full.md) · [Phân tích chuyển thể](./concepts/no1/details/production_analysis.md) |
| **No.2** | ***Ngưỡng Năm: Thị Xã Yên Đồi*** — 2.5D đi phố + Visual Novel Tết: ban ngày hài bựa, kiếm tiền, thả thính ↔ đêm khuya cua gắt sang tâm linh đô thị Việt. | 75% / 25% | 👉 **[No.2 OVERVIEW](./concepts/no2/OVERVIEW.md)** | [Design Bible](./concepts/no2/details/design_bible.md) · [Thoại mẫu](./concepts/no2/details/dialogue_scenes.md) · [Kế hoạch Godot 4](./concepts/no2/details/production_godot4.md) |
| **No.3** | ***AI Boss Rush — The Artificial Nightmare*** — Đấu Trùm 2D Co-op hoạt hình 1930s kiểu *Cuphead*: 2 sinh viên cầm bàn phím bắn 6 Boss AI châm biếm. | 5% / 95% | 👉 **[No.3 OVERVIEW](./concepts/no3/OVERVIEW.md)** | [15 Nguyên tắc & 6 Boss](./concepts/no3/details/concept_bible.md) · [Combat Bible](./concepts/no3/details/boss_combat_bible.md) · [Mạch & Thoại](./concepts/no3/details/narrative_themes.md) · [Godot 4 & Jam 60h](./concepts/no3/details/production_godot4.md) |

---

## 📚 3. Thư Viện Planning, Slide Họp & Báo Cáo (`docs/`)

Toàn bộ tài liệu chuẩn bị được chia gọn thành **3 ngăn rõ ràng**:

### A. Nghiên Cứu & Lập Kế Hoạch (`docs/planning/`)
| Tài liệu | Nội dung chính | Dành cho |
| :--- | :--- | :--- |
| [01_visual_styles_and_anti_ai_slop.md](./docs/planning/01_visual_styles_and_anti_ai_slop.md) | Tuyên ngôn **Anti-AI Slop** & so sánh **6 phong cách thị giác** đẹp – nhanh trên Godot 4. | Art + Tech Art + Lead |
| [02_game_ideas_and_theme_adapters.md](./docs/planning/02_game_ideas_and_theme_adapters.md) | **9 Archetype ý tưởng game** + công thức bẻ lái **Theme Twist 60 phút đầu** & *Screenshot Hook*. | Cả team |
| [03_godot4_tech_and_art_pipeline.md](./docs/planning/03_godot4_tech_and_art_pipeline.md) | Kiến trúc **Godot 4**, 3D Pixel `SubViewport`, 4 Shader cốt lõi, **Blender → `.glb`** & chống conflict Git. | 4 Dev + 3 Art |
| [04_master_plan_and_warmup_projects.md](./docs/planning/04_master_plan_and_warmup_projects.md) | Lộ trình **3 tuần Warm-up + 2 ngày Buffer**, kịch bản **60h Offline Jam** & đóng gói CV Senior. | Cả team |

### B. Slide Các Buổi Họp (`docs/slides/`)
| Slide HTML | Cách mở & Nội dung |
| :--- | :--- |
| [01_kickoff_deck.html](./docs/slides/01_kickoff_deck.html) · **[🌐 Xem Online](https://htmlpreview.github.io/?https://github.com/trieuwu/GameJam27_Numberous/blob/main/docs/slides/01_kickoff_deck.html)** | Slide trình chiếu **Team Numberous Kickoff** — phím `←` `→` chuyển slide, `G` xem lưới, `F` toàn màn hình. |

### C. Báo Cáo & Tổng Kết (`docs/reports/`)
| Tài liệu | Nội dung |
| :--- | :--- |
| [docs/reports/README.md](./docs/reports/README.md) | Quy ước đặt tên & danh mục các báo cáo HTML / Post-mortem theo từng mốc chiến dịch. |

---

## 👥 4. Đội Hình & Lộ Trình Chiến Dịch

**Team Numberous** gồm **7 thành viên kỳ cựu (4 Dev + 3 Art)** hướng tới **mục tiêu kép**: tạo ra sản phẩm **100% thủ công đậm dấu ấn con người (Anti-AI Slop)** và đạt chuẩn **Case Study CV Senior**.

> Xem phân vai chi tiết, portfolio và nhật ký 5 quyết định chốt tại **[TEAM.md](./TEAM.md)**.

| Giai đoạn | Thời gian | Mục tiêu chính | Trạng thái |
| :--- | :---: | :--- | :---: |
| **Phase 0 — Bootstrap** | 30/12 – 31/12 | Nghiên cứu, Kickoff Deck, Chuẩn hóa 3 Concept & Repo Architecture | ✅ Hoàn thành |
| **Week 1 — Foundation & Warm-up** | 31/12 – 05/01 | Chốt Godot 4, Roles & Hướng Concept · Dev Core Kit · Art Look-Dev Diorama | 🟡 Đang triển khai |
| **Week 2 — Mini-Jam Dry Run** | 06/01 – 12/01 | Diễn tập 8–12h đủ 7 người ra Playable Vertical Slice + Post-mortem | ⬜ Chờ thực hiện |
| **Week 3 — Hardening & Freeze** | 13/01 – 21/01 | Vá lỗi Dry Run, chốt Lighting/Audio Presets & **Freeze 20–21/01** | ⬜ Chờ thực hiện |
| **Buffer** | 22/01 – 23/01 | Nghỉ ngơi hồi sức & kiểm tra 7 máy | ⬜ Chờ thực hiện |
| **60h Offline Game Jam** | 24/01 – 26/01 | Theme Twist → Greybox (6h) → Vertical Slice (24h) → Feature Freeze (42h) → Ship (60h) | ⬜ Chờ thực hiện |
| **Post-Jam & CV Breakdown** | 27/01 – 02/02 | Polish patch, video 60s, Tech/Art Breakdown Report | ⬜ Chờ thực hiện |

---

## 🗂️ 5. Cấu Trúc Thư Mục Repo

```text
GameJam27_Numberous/
├── README.md                         # Trang chủ điều hướng nhanh cho Art / Non-Tech / Dev
├── TEAM.md                           # Đội hình 7 người & Nhật ký chốt quyết định Kickoff
├── CONTRIBUTING.md                   # Quy chuẩn Git & 5 quy tắc sắt chống conflict Godot 4
├── LICENSE                           # Dual License (MIT cho Code & Docs / All Rights Reserved cho Concept & Assets)
├── CODE_OF_CONDUCT.md                # Quy chuẩn ứng xử cộng đồng
├── SECURITY.md                       # Chính sách báo cáo bảo mật & bản quyền
│
├── concepts/                         # KHO 3 HƯỚNG CONCEPT — CHUẨN HÓA CHUNG 1 FORM
│   ├── concept_comparison.html       # ★ Trang HTML so sánh trực quan cả 3 hướng (mở thẳng bằng trình duyệt)
│   ├── CONCEPT_TEMPLATE.md           # Form mẫu chuẩn để thêm concept mới đồng bộ
│   ├── no1/                          # Hướng 1: Neo-Thăng Long 2822 (Việt-Biopunk)
│   │   ├── OVERVIEW.md               # ★ Bản tóm tắt chuẩn dễ đọc cho Art & Non-Tech
│   │   └── details/                  # Truyện gốc & phân tích chuyên sâu
│   ├── no2/                          # Hướng 2: Ngưỡng Năm — Thị Xã Yên Đồi (2.5D + VN Tết)
│   │   ├── OVERVIEW.md               # ★ Bản tóm tắt chuẩn dễ đọc cho Art & Non-Tech
│   │   └── details/                  # Design Bible, 5 cảnh thoại mẫu & kế hoạch Godot 4
│   └── no3/                          # Hướng 3: AI Boss Rush — The Artificial Nightmare (Cuphead Co-op)
│       ├── OVERVIEW.md               # ★ Bản tóm tắt chuẩn dễ đọc cho Art & Non-Tech
│       └── details/                  # 15 Nguyên tắc, Combat Bible, Narrative & kế hoạch Godot 4
│
└── docs/                             # TÀI LIỆU PLANNING, SLIDE HỌP & BÁO CÁO
    ├── planning/                     # 01–04: Tài liệu nghiên cứu Art, Idea, Pipeline Godot 4 & Master Plan
    ├── slides/                       # Slide HTML trình chiếu cho các buổi họp (01_kickoff_deck.html, ...)
    └── reports/                      # Báo cáo tiến độ, tổng kết Dry Run & Post-mortem (HTML/MD)
```

### Clone & Setup Nhanh
```bash
git clone https://github.com/trieuwu/GameJam27_Numberous.git
cd GameJam27_Numberous
git lfs install
git lfs pull
```
- Mở **[concepts/concept_comparison.html](./concepts/concept_comparison.html)** bằng trình duyệt để so sánh nhanh 3 Concept.
- Mở **[docs/slides/01_kickoff_deck.html](./docs/slides/01_kickoff_deck.html)** để xem slide Kickoff.

---

## ⚖️ 6. Bản Quyền (License)

Dự án áp dụng **Multi-Tier Licensing** (chi tiết tại [LICENSE](./LICENSE)):
- **Truyện ngắn gốc, kịch bản & tài liệu concept (`concepts/`):** **All Rights Reserved** — Copyright © 2026–2027 **trieuwu** (`anhgo5k2@gmail.com`). Nghiêm cấm sao chép, chuyển thể, phân phối lại hoặc dùng huấn luyện AI khi chưa có văn bản đồng ý.
- **Mỹ thuật 2D/3D, animation & âm thanh (`project/assets/`):** **All Rights Reserved** — thuộc quyền sở hữu của **Team Numberous** và các tác giả tương ứng.
- **Mã nguồn, shader, tools & tài liệu kỹ thuật/planning (`project/` trừ `assets/`, `docs/`):** Phát hành theo **MIT License**.

---

<div align="center">
  <sub>Built with deliberate human craft by <strong>Team Numberous</strong> · Game Jam 2027</sub>
</div>
