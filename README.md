# Game Jam 2027 (24/01 – 26/01) — Bộ Tài Liệu Nghiên Cứu & Kế Hoạch Tác Chiến

> **Bối cảnh:** Offline Game Jam **2.5 ngày (~60 tiếng)** từ **24/01 đến 26/01** (Theme công bố lúc bắt đầu).  
> **Đội hình:** **7 Veteran** (**4 Dev + 3 Art**).  
> **Engine:** **Godot 4** (chốt phiên bản stable cụ thể trong buổi Kickoff).  
> **Luật BTC:** Chỉ yêu cầu **có sản phẩm chơi được** (linh hoạt tối đa trong việc chuẩn bị sẵn framework, shader, rig, pipeline trước giờ G).  
> **Mục tiêu kép:**
> 1. Tạo ra một sản phẩm **đậm chất thủ công (Anti-AI Slop)** — có gu thẩm mỹ rõ ràng, cảm giác tay sướng, có linh hồn con người.
> 2. **Đủ tầm đưa vào CV Senior GameDev & Senior GameArt** (có chiều sâu kỹ thuật, Art Direction nhất quán, và tư liệu breakdown chuẩn studio).

---

## Mục Lục Tài Liệu

| File | Nội dung chính | Đối tượng ưu tiên |
| :--- | :--- | :--- |
| [01_visual_styles_and_anti_ai_slop.md](./docs/01_visual_styles_and_anti_ai_slop.md) | Phân tích làn sóng **Anti-AI Slop (2025–2026)** & so sánh 6 phong cách thị giác tối ưu cho Godot 4 (gồm **3D Low-Poly / 3D-Pixel kiểu Megabonk**, PSX Lo-Fi, Cel-Shaded/Ink, 2.5D Diorama...). | Cả team (trọng tâm Art + Tech Art) |
| [02_game_ideas_and_theme_adapters.md](./docs/02_game_ideas_and_theme_adapters.md) | **8 Archetype Game Idea tổng thể** có chiều sâu Senior CV + bộ công thức **Theme Twist** để bẻ lái theo bất kỳ đề bài nào của BTC trong 60 phút đầu jam. | Cả team (Design + Dev + Art) |
| [03_godot4_tech_and_art_pipeline.md](./docs/03_godot4_tech_and_art_pipeline.md) | Nghiên cứu kỹ thuật **Godot 4** (4.4 → 4.8): Jolt Physics, Stencil, Compositor, **3D Pixel Art SubViewport + Camera Snapping**, Shader mẫu (Cel/Outline/Dither/PSX), **Git Workflow chống conflict `.tscn`/`.uid`**, và **Blender → `.glb` Pipeline**. | 4 Dev + Tech Art + 3 Art |
| [04_master_plan_and_warmup_projects.md](./docs/04_master_plan_and_warmup_projects.md) | Lộ trình chi tiết **30/12 → 21/01**, kịch bản **60h Offline Jam**, **Brief 3 Dự án Warm-up** (Dev Toy, Art Look-Dev Diorama, Mini-Jam 7 người) và **Checklist đóng gói CV Senior**. | Cả team (Lead / Producer / Member) |
| [kickoff_deck.html](./docs/kickoff_deck.html) | Slide trình chiếu buổi **Kickoff Team** (mở trực tiếp bằng trình duyệt). | Cả team |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | Quy định làm việc với Repo: **Branch / Commit / Pull / Push / Merge**, Git LFS & 5 quy tắc sắt chống conflict `.tscn`/`.uid` trên Godot 4. | Cả team (Bắt buộc đọc) |

## Kho Concept & Phân Tích Cốt Truyện (`concepts/`)

| Concept | Tài liệu | Nội dung chính |
| :--- | :--- | :--- |
| **No.1** | [story_analysis.md](./concepts/no1/story_analysis.md) ([bản gốc .docx](./concepts/no1/game_Story_concept_no1.docx)) | Phân tích chuyển thể cốt truyện ***Neo-Thăng Long 2822 — Vườn Địa Đàng & Ghost Runner*** (Việt-Biopunk Narrative Adventure: cấu trúc 5 hồi, tuyến nhân vật, cơ chế từ lore, định hướng Art/Color Script & phạm vi triển khai). |

## Cấu Trúc Repository

```text
GameJam27_Numberous/
├── concepts/          # Các phôi cốt truyện & phân tích chuyển thể (no1, no2, ...)
├── docs/              # Tài liệu nghiên cứu, kỹ thuật Godot 4, kế hoạch & Kickoff Deck
├── project/           # (Sẽ khởi tạo ở Tuần 1) Source project Godot 4 & Jam Core Kit
├── .github/           # Pull Request & Issue Templates
├── CONTRIBUTING.md    # Quy định Git workflow & pipeline Godot 4 cho 7 người
├── .gitattributes     # Chuẩn hóa LF & cấu hình Git LFS cho binary game assets
├── .editorconfig      # Chuẩn định dạng code (GDScript/Shader/Docs) trên cả 7 máy
└── .gitignore         # Chặn .godot/, file nguồn nặng (.blend/.psd), build & file cục bộ
```

---

## 5 Quyết Định Cần Chốt Ngay Trong Buổi Kickoff (31/12 – 02/01)

1. **Khóa phiên bản Godot 4 & Renderer:**
   - Chọn 1 bản stable duy nhất cho cả 7 máy (vd: Godot 4.6 / 4.7 / 4.8 — test ổn định trước khi chốt).
   - Chốt mục tiêu xuất bản: **PC (Windows) là bản chính (Forward+)** để tối đa đồ họa/shader, hay **WebGL (itch.io) chạy Compatibility**? *(Chi tiết xem File 03).*
2. **Chọn 1–2 ứng viên Phong cách Thị giác để Team Art làm Demo Test Tuần 1:**
   - Đề xuất test thực chiến 2 hướng đối trọng trong 1 cảnh diorama nhỏ: **3D Low-Poly / 3D-Pixel (kiểu Megabonk / A Short Hike)** vs **Stylized Cel-Shaded / PSX Atmospheric**.
3. **Chốt phân vai 7 người + 2 vai điều phối kiêm nhiệm:**
   - 1 **Creative Tie-breaker** (quyền chốt cuối khi tranh cãi > 10 phút).
   - 1 **Scope Killer / Timekeeper** (canh mốc giờ, cắt feature không thương tiếc).
   - Phân rõ ai là **Dev #3 (Tech Art / Shader Bridge)** và ai phụ trách **Audio Direction**.
4. **Chốt lịch Mini-Jam Dry Run (Tuần 2 — dự kiến 10/01 hoặc 11/01):**
   - 8–12 tiếng chạy thử toàn bộ 7 người từ ý tưởng đến bản build chơi được.
5. **Chốt danh sách "Vũ khí chuẩn bị sẵn" trước 21/01:**
   - Vì luật BTC chỉ cần có sản phẩm, team có lợi thế khổng lồ: chuẩn bị sẵn **Jam Core Kit (Godot)**, **Shader & Lighting Presets**, **Base Rig/Controller**, **Audio/Foley Toolkit** để 60 tiếng jam dồn 100% sức lực vào **ý tưởng, level design, art thủ công và polish**.
