<div align="center">

# TEAM NUMBEROUS — GAME JAM 2027

**Deliberate Human Craft · Godot 4 · 60-Hour Offline Game Jam (24/01 – 26/01)**

[![Team](https://img.shields.io/badge/Team-Numberous_(7_Veterans)-ff5e3a?style=for-the-badge)](./TEAM.md)
[![Engine](https://img.shields.io/badge/Engine-Godot_4-478cbf?style=for-the-badge&logo=godotengine&logoColor=white)](./docs/03_godot4_tech_and_art_pipeline.md)
[![Craft](https://img.shields.io/badge/Craft-100%25_Human--Crafted-3ee6b0?style=for-the-badge)](./docs/01_visual_styles_and_anti_ai_slop.md)
[![License](https://img.shields.io/badge/License-MIT_Code_%7C_ARR_Story_%26_Assets-f6c453?style=for-the-badge)](./LICENSE)

*Kho tài liệu nghiên cứu, kiến trúc kỹ thuật, pipeline mỹ thuật và mã nguồn phát triển mở của **Team Numberous** cho chiến dịch **Offline Game Jam 2027**.*

[Tài Liệu Nghiên Cứu](#-thư-viện-tài-liệu--nghiên-cứu) ·
[Concept Lab](#-concept-lab--phân-tích-cốt-truyện) ·
[Tech & Art Pipeline](#-kiến-trúc-kỹ-thuật--art-pipeline) ·
[Lộ Trình](#-lộ-trình-chiến-dịch-3112--0202) ·
[Đội Hình](./TEAM.md) ·
[Quy Trình Đóng Góp](./CONTRIBUTING.md)

</div>

---

## 1. Tầm Nhìn & Tuyên Ngôn (Vision & Manifesto)

**Team Numberous** gồm **7 thành viên kỳ cựu (4 Dev + 3 Art)** cùng nhau chuẩn bị bài bản trước giờ G và tác chiến trong **60 giờ Offline Game Jam (24/01 – 26/01)**.

Repository này được xây dựng theo tinh thần **Open Development** với **mục tiêu kép**:
1. **Sản phẩm đậm chất thủ công (Anti-AI Slop):** Giữa làn sóng sản phẩm sinh tự động bóng bẩy nhưng vô hồn, chúng tôi đặt cược vào *Deliberate Human Craft* — phong cách thị giác có gu rõ rệt, thiết kế cảm giác tay sắc bén (*game feel*), cốt truyện và âm thanh mang linh hồn con người.
2. **Chất lượng chuẩn Studio & CV Senior (GameDev / Tech Art / GameArt):** Không chỉ làm "xong để nộp", mọi trục từ kiến trúc mã nguồn, custom shader, Blender → `.glb` pipeline cho đến tư liệu breakdown *Hour 4 → Hour 60* đều được thiết kế ở tiêu chuẩn đưa thẳng vào portfolio Senior.

---

## 2. Đội Hình — Team Numberous (4 Dev + 3 Art)

> Chi tiết tên thành viên, GitHub/ArtStation/Portfolio và nhật ký chốt quyết định Kickoff được cập nhật tại **[TEAM.md](./TEAM.md)**.

| Trục | Vai trò | Phạm vi phụ trách chính |
| :--- | :--- | :--- |
| **Dev #1** | Core Gameplay & Game Feel | Character Controller, Core Verb, Input, Hitstop / Juice, Camera Feel |
| **Dev #2** | Architecture, Core Kit & Tools | Game Loop, `EventBus`, Data `Resource`, `SceneFlow`, Build/Export Tools |
| **Dev #3** | Tech Art & Rendering Bridge | 3D-Pixel `SubViewport`, Cel / Outline / Dither Shaders, Lighting & VFX |
| **Dev #4** | Systems, Narrative/UI & Audio | Dialogue/Narrative Systems, AI/Puzzle Logic, Diegetic UI, Audio Mixer & QA |
| **Art #1** | Art Director & Environment Lead | Color Script, Lighting Mood, Modular Environment Kit, Visual Consistency |
| **Art #2** | Hero Character & Animation Lead | Nhân vật chính, Hero Props, Silhouette, Rigging & Keyframe Animation |
| **Art #3** | Props, VFX, UI & Key Art | Interactive Props, VFX Assets, Stylized UI, Typography, Key Art & Cover |

*Vai kiêm nhiệm điều phối:* **Creative Tie-breaker** · **Scope Killer / Timekeeper** · **Narrative Lead** · **Audio Direction**.

---

## 3. Thư Viện Tài Liệu & Nghiên Cứu

| Tài liệu | Nội dung chính | Trọng tâm |
| :--- | :--- | :--- |
| [01_visual_styles_and_anti_ai_slop.md](./docs/01_visual_styles_and_anti_ai_slop.md) | Định vị **Anti-AI Slop (2025–2027)** & ma trận so sánh **6 phong cách thị giác** tối ưu cho Godot 4 (3D Low-Poly + Pixel Tex, 3D Pixel Art SubViewport, PSX Lo-Fi, Cel-Shaded/Ink, 2.5D Diorama, 2D Handcrafted). | Art + Tech Art + Lead |
| [02_game_ideas_and_theme_adapters.md](./docs/02_game_ideas_and_theme_adapters.md) | **9 Archetype Game Idea** (ưu tiên thảo luận hướng **Story-Rich / Narrative Craft** & chiều sâu systemic) + công thức **Theme Twist 60 phút đầu** và tiêu chuẩn *Screenshot Hook*. | Cả team |
| [03_godot4_tech_and_art_pipeline.md](./docs/03_godot4_tech_and_art_pipeline.md) | Kiến trúc **Godot 4** (Jolt Physics, Physics Interpolation, Stencil, Shader Baker), **3D Pixel SubViewport + Sub-Pixel Camera Snapping**, 4 shader cốt lõi, **Git Zero-Conflict `.tscn`/`.uid`**, **Blender → `.glb` Pipeline** & **Godot Jam Core Kit**. | 4 Dev + 3 Art |
| [04_master_plan_and_warmup_projects.md](./docs/04_master_plan_and_warmup_projects.md) | Lộ trình **3 tuần chuẩn bị + 2 ngày Buffer**, Brief **3 dự án Warm-up** (Dev Core Kit Toy, Art Look-Dev Diorama, 1-Day Mini-Jam 7 người), kịch bản **60h Offline Jam** & **Checklist đóng gói CV Senior**. | Cả team |
| [kickoff_deck.html](./docs/kickoff_deck.html) | Slide trình chiếu **Team Numberous Kickoff** (HTML độc lập, mở trực tiếp trên trình duyệt; phím `←` `→`, `G` xem lưới, `F` toàn màn hình). | Cả team |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | Quy ước Branching, Conventional Commits, Pull/Push/Merge, Git LFS & **5 quy tắc sắt chống conflict Godot 4**. | Cả team (Bắt buộc) |
| [TEAM.md](./TEAM.md) | Danh sách đội hình 7 người, liên kết portfolio và bảng ghi nhận 5 quyết định chốt tại buổi Kickoff. | Cả team |

---

## 4. Concept Lab & Phân Tích Cốt Truyện

Kho lưu trữ các phôi ý tưởng và phân tích chuyển thể game để team nghiên cứu trước giờ G hoặc phát triển thành dự án indie sau jam:

| Concept | Tài liệu | Tóm tắt |
| :--- | :--- | :--- |
| **No.1** | [story_no1.md](./concepts/no1/story_no1.md) · [story_analysis.md](./concepts/no1/story_analysis.md) | ***Neo-Thăng Long 2822 — Vườn Địa Đàng & Ghost Runner***: Truyện ngắn Việt-Biopunk trọn vẹn + phân tích chuyển thể thành Narrative Adventure (5 hồi, Lyra & Ghosthost, 7 cơ chế sinh ra từ lore như *Đau vs. Psychedelis*, Color Script 6 giai đoạn & 3 phương án scoping). |
| **No.2** | [concept_no2.md](./concepts/no2/concept_no2.md) · [dialogue_and_scenes_no2.md](./concepts/no2/dialogue_and_scenes_no2.md) · [demo_production_godot4.md](./concepts/no2/demo_production_godot4.md) | ***Ngưỡng Năm — Chuyện Ở Thị Xã Yên Đồi***: Game **2.5D đi ngang + Visual Novel / Life-Sim đa nhân vật** (cấu trúc *Summertime Saga* × chất thoại *Phở Anh Hai* trên nền tâm linh *Thủ Niên / Tứ Quan Hành Niên* — 6 địa điểm, 4 khung giờ, 8 nhân vật đan tuyến có Romance/Hài bựa ↔ Cú cua rợn gáy ban đêm, kèm 5 phân cảnh thoại mẫu & kế hoạch sản xuất Demo 28–30 Tết trên Godot 4). |
| **No.3** | [concept_no3.md](./concepts/no3/concept_no3.md) · [boss_combat_bible_no3.md](./concepts/no3/boss_combat_bible_no3.md) · [narrative_and_themes_no3.md](./concepts/no3/narrative_and_themes_no3.md) · [game_analysis.md](./concepts/no3/game_analysis.md) | ***AI BOSS RUSH – THE ARTIFICIAL NIGHTMARE***: Game **Boss Rush 2D Co-op hoạt hình cổ điển kiểu *Cuphead*** châm biếm 6 hệ thống AI (ChatGPT, Claude, Gemini, DeepSeek, Grok & The Collective) — kèm Combat/Animation/Co-op Bible, mạch liên kết & Death-Screen Quotes, và phân tích cắt lát sản xuất Godot 4 + so sánh `no1` vs `no2` vs `no3`. |

---

## 5. Kiến Trúc Kỹ Thuật & Art Pipeline

- **Engine & Physics:** **Godot 4** (khóa 1 phiên bản stable portable cho cả 7 máy — xem [TEAM.md](./TEAM.md)), bật **Jolt Physics** & **3D Physics Interpolation**.
- **Rendering Targets:** Ưu tiên **Forward+** (PC Windows — đầy đủ `CompositorEffect`, Stencil, Volumetric Fog, Shader Baker) hoặc **Compatibility** (nếu yêu cầu WebGL Single-Threaded).
- **Shader & Look-Dev Toolkit:**
  - `SubViewport` 3D Pixel Art (`320×180` / `480×270` / `640×360`, Nearest Filter, tắt MSAA) + **Orthographic Sub-Pixel Camera Snapping** khử *pixel swimming*.
  - Bộ 4 Shader mẫu: Cel-Shading + Bayer 4×4 Dither, PSX Vertex Snapping tùy chỉnh, Screen-Space Depth/Normal Sobel Outline, LUT Color Scripts.
- **Blender → Godot 4 Pipeline:**
  - Chỉ commit `.glb` sạch vào `project/assets/models/` (ignore `.blend`, `.psd`...).
  - Chuẩn hóa `1u = 1m`, hướng trước `+Y` Blender → `-Z` Godot, `Apply All Transforms`, Magic Suffixes (`-col`, `-colonly`, `-convcol`, `-loop`), và quy tắc **New Inherited Scene** (Dev không sửa đè file `.glb`).
- **Zero-Conflict Team Git Workflow:**
  - Tách nhỏ mọi thứ bằng **Save Branch As Scene** (tách riêng `level_logic` của Dev và `env_art` của Art), giao tiếp qua `EventBus` + Custom `Resource` (`.tres`).
  - **Git LFS** cho binary assets (`.glb`, `.png`, `.wav`, `.ogg`, `.ttf`...), luôn commit `.uid` / `.import`, tuyệt đối ignore `.godot/`.

---

## 6. Lộ Trình Chiến Dịch (31/12 – 02/02)

| Giai đoạn | Thời gian | Mục tiêu chính | Trạng thái |
| :--- | :---: | :--- | :---: |
| **Phase 0 — Bootstrap** | 30/12 – 31/12 | Tài liệu nghiên cứu, Kickoff Deck, Repo Architecture & Public-Ready Setup | ✅ Hoàn thành |
| **Week 1 — Foundation & Warm-up** | 31/12 – 05/01 | Khóa Godot 4 & Roles · Dev Core Kit + Prototype · Art 1-Corner Look-Dev Diorama · Chốt Signature Style | 🟡 Đang triển khai |
| **Week 2 — Mini-Jam Dry Run** | 06/01 – 12/01 | Diễn tập 8–12h đủ 7 người ra Playable Vertical Slice + Post-mortem pipeline | ⬜ Chờ thực hiện |
| **Week 3 — Hardening & Freeze** | 13/01 – 21/01 | Vá lỗi Dry Run, hoàn thiện Lighting/Color Presets, Audio Prep & **Freeze 20–21/01** | ⬜ Chờ thực hiện |
| **Buffer** | 22/01 – 23/01 | Nghỉ ngơi hồi sức & Pre-flight check 7 máy | ⬜ Chờ thực hiện |
| **60h Offline Game Jam** | 24/01 – 26/01 | Theme Twist → Greybox (6h) → Vertical Slice (24h) → Feature Freeze (42h) → Ship (60h) | ⬜ Chờ thực hiện |
| **Post-Jam & CV Breakdown** | 27/01 – 02/02 | Polish patch, video 60s, Tech/Art Breakdown Case Study | ⬜ Chờ thực hiện |

---

## 7. Cấu Trúc Repository & Quick Start

```text
GameJam27_Numberous/
├── concepts/          # Kho phôi cốt truyện, World Bible & phân tích chuyển thể (no1, no2, no3, ...)
├── docs/              # Bộ tài liệu nghiên cứu, định hướng Art/Tech Godot 4 & Kickoff Deck
├── .github/           # Template PR & Issue gọn nhẹ cho kho tài liệu chung của team
├── CODE_OF_CONDUCT.md # Quy chuẩn ứng xử cộng đồng
├── CONTRIBUTING.md    # Sổ tay tham khảo Git workflow & quy tắc Godot 4 cho giai đoạn code
├── LICENSE            # Dual License (MIT Code / All Rights Reserved Story & Assets)
├── SECURITY.md        # Chính sách báo cáo bảo mật & bản quyền
├── TEAM.md            # Đội hình Team Numberous & nhật ký chốt Kickoff
├── .editorconfig      # Chuẩn hóa định dạng file trên 7 máy
├── .gitattributes     # Chuẩn LF & cấu hình Git LFS
└── .gitignore         # Chặn .godot/, file nguồn nặng (.blend/.psd), build & file cục bộ
```

### Clone & Setup Nhanh
```bash
git clone https://github.com/trieuwu/GameJam27_Numberous.git
cd GameJam27_Numberous
git lfs install
git lfs pull
```
- Mở [docs/kickoff_deck.html](./docs/kickoff_deck.html) trực tiếp bằng trình duyệt để xem slide Kickoff.
- Đọc [CONTRIBUTING.md](./CONTRIBUTING.md) trước khi tạo nhánh hoặc mở Pull Request.

---

## 8. Bản Quyền (License)

Dự án áp dụng **Multi-Tier Licensing** (chi tiết xem [LICENSE](./LICENSE)):
- **Truyện ngắn gốc, kịch bản & phân tích cốt truyện (`concepts/`):** **All Rights Reserved** — Copyright © 2026–2027 **trieuwu** (`anhgo5k2@gmail.com`). Nghiêm cấm sao chép, chuyển thể, phân phối lại hoặc dùng để huấn luyện AI khi chưa có văn bản đồng ý.
- **Mỹ thuật 2D/3D, animation & âm thanh (`project/assets/`):** **All Rights Reserved** — thuộc quyền sở hữu của **Team Numberous** và các tác giả tương ứng.
- **Mã nguồn, shader, tools & tài liệu kỹ thuật (`project/` trừ `assets/`, `docs/`):** Phát hành theo **MIT License**.

---

<div align="center">
  <sub>Built with deliberate human craft by <strong>Team Numberous</strong> · Game Jam 2027</sub>
</div>
