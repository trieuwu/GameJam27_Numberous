# [No.2] NGƯỠNG NĂM: KẾ HOẠCH SẢN XUẤT DEMO 2.5D / VN TRÊN GODOT 4

> **Tác giả & Bản quyền:** Copyright © 2026–2027 **trieuwu** (`anhgo5k2@gmail.com`) — **All Rights Reserved** (xem [LICENSE](../../../LICENSE)). Nghiêm cấm sao chép, phân phối lại, chuyển thể hoặc dùng để huấn luyện AI khi chưa được sự đồng ý bằng văn bản.  
> **Tài liệu liên quan:** [OVERVIEW.md](../OVERVIEW.md) (Bản tóm tắt chuẩn) • [design_bible.md](./design_bible.md) (Game Design & Narrative Bible) • [dialogue_scenes.md](./dialogue_scenes.md) (Kịch bản thoại mẫu & Flag rẽ nhánh).  
> **Mục tiêu tài liệu:** Chốt kiến trúc kỹ thuật Godot 4, định hướng Art / Color Script / Audio, định mức tài nguyên (Asset Budget) và lộ trình cắt gọn cho **Team Numberous (4 Dev + 3 Art)** triển khai nhanh bản Demo 20–30 phút chơi.

---

## 1. Kiến Trúc Trình Bày: 2.5D Đi Ngang Nhẹ + Visual Novel

| Trục thiết kế | Phương án chốt cho `no2` | Lý do tối ưu cho Team 7 Người |
| :--- | :--- | :--- |
| **Không gian di chuyển** | **Dải phố ngang 2.5D (Side-Scrolling)** — camera góc thấp, nền 3 lớp Parallax (Tiền cảnh / Trung cảnh / Hậu cảnh) + ánh sáng động Godot 4. | Chỉ cần dựng mặt cắt ngang có chiều sâu thay vì dựng toàn bộ thị xã 3D 360°; nhân vật vẫn đi lại tự do, tương tác vật thể trực tiếp trong cảnh. |
| **Tương tác nhân vật** | **Visual Novel Portrait 2D nhiều biểu cảm** (4–5 biểu cảm/nhân vật chính) + khung thoại rẽ nhánh kiểm tra chỉ số & vật phẩm. | Diễn đạt trọn vẹn sắc thái hài bựa, thả thính, ngập ngừng lẫn kinh dị đô thị mà không tốn công làm facial mocap/animation 3D nặng. |
| **Điều hướng bản đồ** | **Điện thoại "Yên Đồi Hub"** — chọn nhanh giữa 6 địa điểm, hiển thị rõ icon NPC đang xuất hiện theo khung giờ hiện tại. | Giảm thời gian đi bộ vô ích, giữ nhịp chơi linh hoạt theo đúng tinh thần Life-Sim đa tuyến. |

---

## 2. Phạm Vi Bản Demo Chuẩn (Vertical Slice: 28 – 29 – 30 Tết)

- **Thời lượng trải nghiệm:** 20–30 phút/lượt chơi (có giá trị chơi lại để mở đủ **5 Ending**).
- **Trục thời gian:** **3 ngày × 4 khung giờ = 12 Time Slots** (28 Tết Sáng → 30 Tết 00:00 Giao Thừa).
- **6 Địa điểm 2.5D:** `loc_nha_khoa`, `loc_quan_khanh`, `loc_cho_hoa`, `loc_quan_net`, `loc_dinh_yen_doi`, `loc_ham_chui_68b`.
- **2 Minigame độc lập:** *Pha Trà Chanh & Hóng Biến* (45 giây) và *Bầu Cua Cổng Chợ* (cược tiền + nút Soi theo `stat_eye`).
- **3 Cơ chế trên nền Dialogue / 2.5D:** *Đỡ Đạn Họ Hàng* (Dialogue Timer), *Soi Vía Bằng Zippo* (Hotspot ban đêm), *Phiên Kiểm Toán Giao Thừa* (Evidence Presentation).

---

## 3. Color Script 4 Khung Giờ & Thiết Kế Âm Thanh

### 3.1. Color Script Theo Thời Gian & Trạng Thái Tâm Linh
Áp dụng qua 1 shader chuyển tông thống nhất (`time_of_day_lut.gdshader`) để tái sử dụng cả 6 địa điểm qua 4 buổi:

| Khung giờ / Trạng thái | Bảng màu chủ đạo (HEX) | Cảm xúc thị giác |
| :--- | :--- | :--- |
| **Sáng (08:00)** | `#F3E8D2` (Nắng sớm nhạt) • `#7FB069` (Xanh lá) • `#E07A5F` (Đỏ đào/biển hiệu) | Trong trẻo, nhộn nhịp đời thường thị xã cận Tết. |
| **Chiều (14:00)** | `#F4A261` (Nắng xiên cam) • `#E76F51` (Quất/đèn lồng) • `#457B9D` (Bóng râm xanh) | Ấm áp, sinh động ở Chợ Hoa & Quán Trà Chanh. |
| **Tối (19:00)** | `#1D2D44` (Trời tối xanh) • `#FDE68A` (Đèn tuýp / dây nháy) • `#FB923C` (Ánh đèn quán) | Gần gũi, ấm cúng (bàn nhậu sân nhà, quán net). |
| **Khuya — Ranh Giới Tâm Linh (23:00+)** | `#0B0F14` (Đêm đặc) • `#38BDF8` (Ánh màn hình / sương lạnh) • **`#DC2626` / `#F8FAFC` / `#EAB308`** (Sắc Tứ Quan) | Cắt gắt độ bão hòa, tương phản mạnh, lạnh sống lưng. |

### 3.2. Audio Direction
- **Ban ngày:** Ambience đời thực miền Bắc (loa phường rè rè, tiếng xe máy lướt qua, tiếng lách cách cốc thủy tinh, tiếng cười nói chợ hoa) + nhạc nền Lo-fi / Acoustic pha chất dân gian nhẹ.
- **Thủ thuật chuyển tông rợn gáy:** Khi kích hoạt sự kiện *Lag Vía* hoặc Quan Trừ Tịch xuất hiện (Cảnh 4), **cắt đột ngột toàn bộ lớp Ambience & BGM về `0 dB`**, chỉ giữ lại tiếng đèn cao áp rè rè, nhịp tim trầm và tiếng phách/trống chầu văn chậm.
- **Cú phá bầu không khí:** Âm thanh đời thường gắt (tiếng phanh xe Wave kít cháy lốp, tiếng bật lửa Zippo *"tách"*, tiếng pháo hoa 00:00 nổ giòn) dùng để ngắt căng thẳng đúng nhịp tấu hài hoặc vỡ òa cuối Demo.

---

## 4. Kiến Trúc Kỹ Thuật Godot 4 & Định Mức Sản Xuất (7 Thành Viên)

### 4.1. Cấu Trúc Thư Mục Project (Zero-Conflict Git)
Tuân thủ quy chuẩn `project/` tại [03_godot4_tech_and_art_pipeline.md](../../../docs/planning/03_godot4_tech_and_art_pipeline.md):

```text
project/
├── addons/
│   ├── dialogue_manager/     # Xương sống hội thoại VN, Stat/Flag check & Timer choice
│   └── phantom_camera/       # Camera 2.5D bám nhân vật, zoom cận cảnh & rung màn hình
├── core/
│   ├── GameState.gd          # Autoload: day, time_slot, money, stats(3), inventory, flags, affection
│   ├── EventBus.gd           # Tín hiệu trung gian giữa 2.5D Scene <-> Phone UI <-> Dialogue
│   ├── ScheduleDB.gd         # Nạp NPC_Schedule (.tres) để spawn NPC đúng vị trí theo khung giờ
│   └── EndingResolver.gd     # Đánh giá 5 điều kiện Ending theo bảng Flag chuẩn
├── data/
│   ├── schedules/            # Resource .tres định nghĩa lịch trình NPC (6 địa điểm x 4 buổi)
│   ├── items/                # 9 ItemData (.tres) khớp bảng vật phẩm trong concept_no2.md
│   └── dialogues/            # Tách riêng file .dialogue theo từng nhân vật/cảnh (không conflict)
├── scenes/
│   ├── locations/            # 6 scene 2.5D tách riêng env_art.tscn (Art) & logic_hotspots.tscn (Dev)
│   ├── characters/           # PlayerController25D & NPCInteractable
│   ├── minigames/            # minigame_trachanh.tscn & minigame_baucua.tscn
│   └── ui/                   # dialogue_balloon.tscn, phone_hub.tscn, evidence_court_ui.tscn
└── shaders/
    ├── time_of_day_lut.gdshader
    └── lag_via_glitch.gdshader
```

### 4.2. Định Mức Tài Nguyên (Asset Budget — 3 Artist)
| Hạng mục | Số lượng chốt cho Demo | Người phụ trách |
| :--- | :--- | :--- |
| **Background 2.5D (3 lớp Parallax)** | 6 dải phố (`loc_nha_khoa` → `loc_ham_chui_68b`) | **Art #1** (Env & Lighting) |
| **Portrait 2D nhân vật chính (4–5 biểu cảm)** | 8 nhân vật (*Khoa, Khánh, Linh, Chị Vy, Bố Hùng, Minh Châu, Anh Trực, Quan Lục Bộ/Trừ Tịch*) | **Art #2** (Character Lead) |
| **Portrait 2D nhân vật phụ (2–3 biểu cảm)** | 2 nhân vật (*Lão Tĩnh, Bé Tý + Chó Cục Đá*) | **Art #2** |
| **Sprite đứng / đi ngang 2.5D** | 1 bộ đi ngang 6-frame cho Khoa + idle 2-frame cho NPC | **Art #2** |
| **UI Điện thoại, Icon Item & Minigame** | 1 bộ UI *Yên Đồi Hub*, 9 icon vật phẩm, bộ tài sản 2 minigame | **Art #3** (Props, UI & Key Art) |
| **CG Sự kiện đinh** | 3–4 tấm (*Nhậu sân nhà, Anh Trực phanh Wave bật Zippo, Pháo hoa Giao thừa 00:00*) | **Art #3** |

### 4.3. Phân Công Kỹ Thuật (4 Dev)
- **Dev #1 (Core & Minigames):** `PlayerController25D`, hệ thống Hotspot tương tác trong cảnh ngang, camera `PhantomCamera`, 2 Minigame (*Pha Trà Chanh & Hóng Biến*, *Bầu Cua Cổng Chợ*).
- **Dev #2 (Architecture & State):** `GameState` (Save/Load JSON, Time-Slot loop, Money, 3 Stats, Inventory, Affection), `ScheduleDB` đọc `.tres`, `EndingResolver` xử lý logic 5 Ending.
- **Dev #3 (Tech Art & Shaders):** Dựng khung ánh sáng 2.5D, `time_of_day_lut.gdshader`, `lag_via_glitch.gdshader` (hiệu ứng NPC đứng hình/lỗi khi gặp *Lag Vía*), ánh lửa Zippo động và VFX pháo hoa đêm 30.
- **Dev #4 (Narrative, UI & Audio):** Tích hợp `Dialogue Manager` (portrait tự đổi cảm xúc, nhánh kiểm tra Stat/Flag, Dialogue Timer *Đỡ Đạn Họ Hàng*, UI *Evidence Presentation* đêm 30), UI **Điện thoại Yên Đồi Hub**, hệ thống Audio Mixer & hiệu ứng cắt âm 0dB.

---

## 5. Phương Án Rút Gọn Cho 60h Offline Game Jam (Cut List)

Nếu triển khai `no2` trong khung thời gian **60 giờ Game Jam**, áp dụng đúng 3 bước cắt phạm vi dưới đây để bảo đảm hoàn thiện 100%:
1. **Rút trục thời gian:** Từ 3 ngày (12 khung giờ) xuống **2 ngày (29 & 30 Tết = 8 khung giờ)**; gộp 6 địa điểm còn **4 địa điểm đinh** (*Nhà Khoa, Quán Khánh, Chợ Hoa/Tiệm Vàng Mã, Dốc Đình – Hầm Chui*).
2. **Rút Minigame:** Giữ trọn **1 Minigame** (*Pha Trà Chanh & Hóng Biến*) làm nguồn kiếm tiền + gom tin đồn chính.
3. **Rút dàn nhân vật & Ending:** Tập trung **5 nhân vật đinh** (*Khánh, Thảo Linh, Bố Hùng, Anh Trực Shipper, Quan Lục Bộ/Trừ Tịch*) và chốt **3 Ending** (`END_TRUE_HOAN_AN`, `END_BAD_0_GIO`, `END_TROLL_NGU_XUYEN_TET`).

---

## 6. So Sánh Nhanh Ba Concept Của Team (`no1` vs `no2` vs `no3`)

| Tiêu chí | **`no1` — Neo-Thăng Long 2822** | **`no2` — Ngưỡng Năm: Chuyện Ở Yên Đồi** | **`no3` — AI Boss Rush** |
| :--- | :--- | :--- | :--- |
| **Thể loại** | Biopunk / Action-Survival điện ảnh, u tối, cô độc. | **2.5D + VN Life-Sim Đa Nhân Vật** (Đời thường hài bựa + Romance + Tâm linh đô thị). | 2D Boss Rush tốc độ cao kiểu *Cuphead*, co-op 2 người. |
| **Trọng tâm trải nghiệm** | Thế giới quan độc bản, boss giải đố *Sát Thánh*, cảm xúc bi tráng. | **Story-Driven & Character-Driven:** Tự do chọn lịch trình, thoại đời mặn mà, đa tuyến nhân vật đan xen, cú cua đêm khuya & 5 Ending. | Phản xạ hành động thuần túy, boss pattern sáng tạo, tính châm biếm cao. |
| **Thế mạnh sản xuất (3 Art)** | 3D Environment, Mecha, VFX quy mô lớn. | **Portrait 2D biểu cảm + 2.5D Parallax Lighting** (nhanh dựng cảnh, mạnh dấu ấn nhân vật). | 2D Hand-drawn Animation cường điệu cho các Boss. |
| **Khả năng làm Demo ngắn** | 1 lát cắt: *Vườn Địa Đàng + Boss Sát Thánh*. | 1 lát cắt trọn vẹn: *2–3 ngày cận Tết (20–30 phút chơi, 3–5 Ending)*. | 1 lát cắt: *1–2 Boss (ChatGPT / Claude)*. |
