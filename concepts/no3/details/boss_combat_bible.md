# [No.3] BOSS COMBAT, ANIMATION & CO-OP DESIGN BIBLE
## *AI BOSS RUSH – THE ARTIFICIAL NIGHTMARE*

> **Tác giả & Bản quyền:** Copyright © 2026–2027 **trieuwu** (`anhgo5k2@gmail.com`) — **All Rights Reserved** (xem [LICENSE](../../../LICENSE)).  
> **Tài liệu nền tảng (15 Nguyên tắc bất biến):** [OVERVIEW.md](../OVERVIEW.md) (Bản tóm tắt chuẩn) • [concept_bible.md](./concept_bible.md) • **Mạch truyện khung & Bài học:** [narrative_themes.md](./narrative_themes.md) • **Phân tích sản xuất Godot 4 & Jam 60h:** [production_godot4.md](./production_godot4.md)  
> **Lưu ý:** Toàn bộ mô tả mang tính châm biếm sáng tạo kiểu hoạt hình cổ điển (*Cuphead*), không nhằm đánh giá hay xếp hạng sản phẩm AI thực tế. Không có thoại dài dòng cắt mạch chơi — cốt truyện & bài học được gói gọn theo kiểu sách tranh mở màn + Death-Screen Quotes ở [narrative_themes.md](./narrative_themes.md)!

---

## 1. KHUNG GAMEPLAY CỐT LÕI & CO-OP SINH VIÊN (0% STORY — 100% BOSS RUSH)

### 1.1. Vòng Lặp Trải Nghiệm 10 Giây (Arcade Loop)
`Màn Hình Chọn Boss (Bảng Thông Báo Khoa)` → `Chọn Sinh Viên (1P / 2P Co-op)` → `Màn Chào Sân 2.5s ("READY? NỘP BÀI!")` → `Đánh Boss Đa Pha` → `KNOCKOUT! ("PASS MÔN!")` → `Bảng Điểm GPA (S / A+ / A / B / C / F)`.

### 1.2. Bộ Điều Khiển & Thông Số Sinh Viên (Player Baseline)
- **HP cơ bản:** `3 HP` / sinh viên *(tăng lên `4 HP` nếu trang bị vật phẩm phụ, đánh đổi `-10%` sát thương)*.
- **Di chuyển chuẩn *Cuphead*:** Chạy trái/phải (`310 px/s`), Nhảy có độ cao linh hoạt (`Jump Cut`), Ngồi cúi (`Duck` thu nhỏ hitbox `50%` & tụt khỏi bệ mỏng), **Dash ngang/trên không** (`0.18s`, cooldown chạm đất, có thể trang bị *Coffee Dash* cho `0.12s` I-frames), Khóa góc bắn 8 hướng (`Lock Aim`).
- **Bộ Vũ Khí Sinh Viên (chọn 2 món đổi nóng bằng nút `LB / Shift`):**
  1. **Bàn Phím Cơ (`Keycap Rapid`)** *(Kiểu Peashooter)*: Tốc độ bắn nhanh, tầm xa, DPS ổn định (`4.0 dmg/viên`).
  2. **Bút Wacom (`Brush Spread`)** *(Kiểu Spread)*: Bắn quạt 5 tia mực tầm ngắn, sát thương cực cao khi áp sát điểm yếu (`5 × 1.8 dmg`).
  3. **Cà Phê Đá (`Espresso Lobber`)** *(Kiểu Lobber)*: Ném viên đá theo đường cong nảy sàn, sát thương đơn lớn (`11 dmg/viên`), chuyên trị Boss bay thấp hoặc bệ phân tầng.
  4. **Ghi Chép Tay (`Sticky Note Seeker`)** *(Kiểu Chaser)*: Đạn giấy note tự bám mục tiêu sát thương thấp (`2.4 dmg/viên`), chuyên dùng để tập trung né trong các pha đạn dày như *DeepSeek* hay *The Collective*.
- **Cơ chế Parry Hồng (`#FF3EA5`) & Thanh Bài Tập (5 Lá Bài EX):**
  - Mọi vật thể màu **Hồng Neon (`#FF3EA5`)** trong game đều **Parry được** bằng cách bấm Nhảy lần 2 đúng lúc chạm (`Active Window: 0.14s`, Hitstop `0.06s` cực sướng tay).
  - Mỗi lần Parry thành công: `+1` Lá bài EX, hồi Dash giữa không trung, và kích hoạt phản đòn đặc thù của từng Boss.
  - **EX Move (tốn 1 lá):** Bắn đòn cường hóa theo vũ khí đang cầm.
  - **Super Art (tốn 5 lá — *"100% HUMAN CRAFT"*):** Toàn bộ màn hình chuyển khung vẽ chì thủ công `1.5s`, hai sinh viên tung tia sáng tay vẽ quét sạch đạn thường trên đường bắn và gây sát thương lớn (miễn nhiễm sát thương trong lúc tung chiêu).
- **Cơ chế Solo 1P & Co-op 2P (Mở rộng được tới 4P):**
  - **1P (Đúng mạch mở màn):** Cậu sinh viên đi ngủ lúc 20h sau khi gõ câu prompt *"Làm tất cả hộ tôi... MAKE NO MISTAKE"* bị AI kéo vào máy tính đòi lại Bài Tập Lớn.
  - **2P Co-op (Khuyến nghị chơi chung cực cháy):** Kéo thêm bạn cùng phòng / thành viên chung nhóm Bài Tập Lớn nhảy vào màn hình cùng gánh deadline!
  - **Co-op HP Scaling:** Khi chơi 2P, HP Boss tăng `×1.65` (không tăng `×2.0` để khuyến khích phối hợp mà không gây lê thê).
  - **Cứu Đồng Đội (Parry Revive):** Khi 1 sinh viên gục, linh hồn **"Đơn Xin Học Lại"** màu hồng bay lên trần (`110 px/s` lần 1 → `160 px/s` lần 2 → `220 px/s` lần 3). Đồng đội nhảy **Parry** vào hồn để hồi sinh ngay với `1 HP` và `1.2s` bất tử!
  - **Co-op Split Role:** Mỗi Boss đều thiết kế 1 nhiệm vụ **phân vai tự nhiên** (vd: 1 người phá chữ cái/code lõi/filter, 1 người giữ áp lực DPS hoặc Parry cứu nhịp).

### 1.3. Quy Ước Đọc Đòn (Readability & Frame Standards)
| Hạng mục | Quy chuẩn áp dụng cho toàn bộ 6 Boss |
| :--- | :--- |
| **Quy ước màu sắc** | **Hồng Neon (`#FF3EA5`)**: Luôn Parry được • **Vàng/Trắng Chói**: Sát thương không đỡ được • **Đỏ Gạch Chéo / Khung Nhấp Nháy**: Vùng nguy hiểm chuẩn bị kích hoạt • **Xanh Lục / Lõi Sáng**: Điểm yếu phá được (`Weakpoint`). |
| **Telegraph tối thiểu** | Đạn thường: `0.40s – 0.55s` • Đòn diện rộng / Đổi sàn / Laser: `0.85s – 1.25s` (bắt buộc kèm **Audio Cue riêng** + tư thế cường điệu squash-and-stretch). |
| **Mức tốc độ chuẩn** | `Chậm` (`180–240 px/s`) • `Trung bình` (`300–420 px/s`) • `Nhanh` (`480–620 px/s`) • `Tức thời` (`Laser / Sét` có vạch ngắm trước `0.8s`). |
| **Sát thương chuẩn** | Mọi đòn chạm trúng trừ `1 HP` (cung cấp `1.3s` I-frames nhấp nháy sau khi trúng đòn; riêng `N – Needle` của ChatGPT có thể chỉ làm mất 1 lá EX hoặc giảm tốc ngắn nếu muốn giữ đúng tinh thần "sát thương thấp", hoặc dùng thanh giáp phụ / `0.5 HP`). |

---

## 2. BOSS 01 – CHATGPT / OPENAI: *THE ALPHABET KING*

> **Thông số tổng:** Solo HP `1.600` (Phase 1: `750` | Phase 2: `850`) • Co-op 2P HP `2.640` • Thời lượng chuẩn: `2m30s – 3m15s`.

### 2.1. Ngoại Hình Chính Thức & Sân Đấu
- **Phase 1 (*The Alphabet Orchestra*):** Quý ông hoạt hình 1930s cao gầy mặc vest đen-trắng có cổ áo hình **khung chat**, đầu là một chiếc **bóng thoại lục giác xoáy** đội vương miện vàng làm bằng phím máy chữ, tay đeo găng trắng cầm gậy nhạc trưởng có đầu là **con trỏ nhấp nháy (`|`)**. Quanh lưng hắn quay một vòng hào quang 26 chữ cái vàng đồng.
- **Phase 2 (*The Word Factory*):** Hắn nuốt chửng gậy chỉ huy, cả người phồng to biến thành **Cỗ Máy Đánh Chữ Khổng Lồ** chiếm 1/3 bên phải màn hình: hai bàn tay găng trắng khổng lồ gõ điên cuồng lên bàn phím răng nanh, cuộn giấy trắng trên đầu phun văn bản cuồn cuộn lên trời, mắt là hai cuộn mực đỏ-đen xoay tít.
- **Sân đấu:** Văn phòng đại sảnh cổ điển kiểu thập niên 30 pha giao diện chat — sàn là thanh gõ prompt dài (`Message ChatGPT...`), nền sau là dãy kệ sách vô tận chất đầy giấy in liên tục chạy rào rào; có 3 bệ lơ lửng hình **bong bóng chat** ở tầm trung (biến đổi nhẹ ở Phase 2 khi `WALL OF TEXT` quét qua).

### 2.2. Storyboard Animation
1. **Intro (`2.5s`):** Con trỏ `|` nhấp nháy giữa không trung, gõ nhanh dòng chữ `"Hello! How can I defeat you today?"` rồi nổ *bùm* thành làn khói mực → *The Alphabet King* cúi chào lịch lãm, nhấc vương miện để 26 chữ cái bay ra xếp thành dàn nhạc.
2. **Chuyển Phase 1 → Phase 2 (`3.0s`):** Hắn cười lớn, đập mạnh gậy nhạc trưởng xuống sàn: các chữ cái xoay lốc xoáy hút ngược vào miệng hắn, thân hình phồng lên lạch cạch biến thành cỗ máy đánh chữ khổng lồ, chuông *DING!* vang lên kéo cần gạt giấy sang phải!
3. **Đòn Kết Liễu (Knockout):** Máy đánh chữ gõ điên loạn rồi kẹt giấy khói bốc nghi ngút, cuộn giấy từ từ phun ra một **trang giấy hoàn toàn trắng trơn**. Hắn cố nhấc tay gõ thêm nhưng không một chữ nào hiện lên, mắt biến thành biểu tượng vòng xoay đơ vĩnh viễn.

### 2.3. Phase 1 — `THE ALPHABET ORCHESTRA` (Bảng Chuẩn 26 Chữ Cái A–Z)
*Cơ chế điều phối:* Mỗi đợt (Wave `5.5s`), Boss chọn **3–5 chữ cái** nổi sáng quanh vương miện (`0.65s` telegraph) rồi phóng theo tổ hợp. Mỗi chữ giữ nguyên hình dạng & bản sắc cơ chế:

| Chữ | Kỹ năng | Telegraph | Hitbox | Tốc độ / Nhịp | Cơ chế & Tương tác |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **A** | `Arrow` | `0.45s` xoay mũi nhọn ngắm player | Mũi tên hẹp (`44×18`) | Nhanh (`560 px/s`) | Lao thẳng cực nhanh theo hướng khóa lúc bắn. |
| **B** | `Bubble` | `0.50s` thổi căng bóng | Tròn tăng từ `28 → 78` | Chậm (`150 px/s`) | Trôi nổi phình to `2.2s` rồi nổ vỡ thành vòng sóng tròn; bắn vỡ sớm sẽ không nổ! |
| **C** | `Crescent` | `0.50s` vung tay ném | Lưỡi liềm (`38×38`) | Trung bình (`360 px/s`) | Bay vòng cung sang hết màn hình rồi **quay ngược kiểu boomerang**. |
| **D** | `Drill` | `0.75s` xoay rít sát mép màn | Mũi khoan lớn (`96×42`) | Nhanh (`520 px/s`) | Lao ngang xuyên suốt sân đấu, cày tia lửa dọc sàn/tầng trung. |
| **E** | `Explosion` | `0.60s` chữ E đỏ rực phồng lên | Tâm (`46×46`) + 8 mảnh | Trung bình (`280 px/s`) | Bay tới gần player hoặc chạm sàn thì nổ 8 mảnh theo hình hoa thị. |
| **F** | `Fork` | `0.50s` 3 nhánh chữ F phát sáng | 3 tia (`24×24`) | Trung bình (`370 px/s`) | Bay 1 đoạn `0.4s` rồi tách làm **3 luồng hình chĩa** ép góc né. |
| **G** | `Gravity` | `0.80s` vòng xoáy tím quanh chữ G | Vùng hút bán kính `190` | Đứng yên `3.5s` | Kéo player & các đạn khác về tâm; phải chạy ngược hướng hoặc Dash thoát. |
| **H** | `Hammer` | `0.85s` nâng cao trên đầu player | Cột dọc rộng (`110×180`) | Rơi tức thời (`780 px/s`) | Đập mạnh xuống sàn tạo sóng xung kích sát đất (phải nhảy qua). |
| **I** | `Laser` | `0.90s` đường ngắm chấm mảnh | Tia thẳng suốt màn (`18` rộng) | Tức thời (`0.35s` active) | Cắt dọc hoặc ngang màn hình; âm thanh laser sắc cực dễ nhận diện. |
| **J** | `Jump` | `0.45s` nhún lò xo | Tròn (`32×32`) | Trung bình (`340 px/s`) | Nảy theo quỹ đạo chữ J, mỗi lần chạm đất đổi hướng móc ngược về phía player. |
| **K** | `Knife` | `0.45s` 3 lưỡi K xoay lóe sáng | Mảnh dài (`42×16`) | Nhanh (`500 px/s`) | Xoay tít phóng liên hoàn 3 nhát lệch góc. |
| **L** | `Lightning` | `0.85s` mây tĩnh điện gãy khúc | Đường gấp khúc (`36` rộng) | Tức thời (`0.30s` active) | Đánh xuống theo hình chữ L (dọc xuống sàn rồi quét ngang chân!). |
| **M** | `Maze` | `0.90s` khung gạch hiện bóng mờ | 2–3 khối tường chữ M | Đứng yên `4.5s` | Dựng tường chữ M chặn lối nhảy/chạy, ép player đi qua khe hẹp. |
| **N** | `Needle` | `0.35s` lóe kim bạc | Cực nhỏ (`18×8`) | Rất nhanh (`620 px/s`) | Bắn loạt 4–5 cây kim siêu nhanh; sát thương thấp (`0.5 HP` hoặc phá 1 lá EX). |
| **O** | `Orbit` | `0.55s` 4 chữ O xếp vòng quanh Boss | 4 vòng (`34×34`) | Quay `1.8s` → lao `420 px/s` | Xoay quanh Boss tạo khiên chắn đạn rồi phóng tuần tự từng chữ về player. |
| **P** | `Parry` | `0.45s` phát sáng **Hồng Neon** | Vuông bo tròn (`36×36`) | Trung bình (`310 px/s`) | **Parry được!** Bật ngược trúng Boss gây `45 dmg` + làm gián đoạn nhịp tay nhạc trưởng. |
| **Q** | `Question` | `0.70s` dấu `?` xoay lắc 3 nhịp | Tùy đòn biến hình | Chậm → Biến hình | Xuất hiện ngẫu nhiên 2–3 dấu `?`; sau `1.4s` hóa ngẫu nhiên thành `A`, `E`, `K`, hoặc `P` (hồng). |
| **R** | `Rain` | `0.80s` bóng chữ đổ từ mép trên | Hàng loạt (`26×26`) | Trung bình (`320 px/s`) | Mưa chữ cái rơi lệch góc toàn sân suốt `3.5s`, luôn chừa 2 khe an toàn. |
| **S** | `Spiral` | `0.55s` tâm chữ S xoáy ngược | Chuỗi hạt (`22×22`) | Trung bình (`290 px/s`) | Phun 2 nhánh xoắn ốc mở rộng dần từ tâm Boss ra toàn sân. |
| **T** | `Typewriter` | `0.50s` tiếng *tạch-tạch-tạch* | Loạt 6 đạn ngang (`28×20`) | Nhanh (`470 px/s`) | Bắn từng nhịp đều như máy chữ, kết thúc bằng tiếng *DING!* bắn viên cuối to hơn. |
| **U** | `U-turn` | `0.45s` mũi chữ U quay đầu | Chữ U (`36×32`) | Trung bình (`380 px/s`) | Bay thẳng qua đầu player rồi đột ngột bẻ cua `180°` đuổi ngược lại 1 lần. |
| **V** | `Vortex` | `0.85s` phễu gió xoay ở sàn | Hình phễu (`120×220`) | Trượt chậm (`110 px/s`) | Hút player về tâm phễu và gây sát thương liên tục nếu bị cuốn vào lõi. |
| **W** | `Wave` | `0.60s` mặt sàn gợn chữ W | 2 dải sóng sin (`34` cao) | Trung bình (`330 px/s`) | Chạy ngang toàn sân theo biên độ hình chữ W (phải nhịp nhảy + cúi). |
| **X** | `Crossfire` | `0.85s` hai vạch chéo đỏ giao nhau | 2 luồng chéo (`32` rộng) | Nhanh (`510 px/s`) | Hai luồng đạn bắn chéo cắt nhau tạo vùng tử địa chữ X đúng vị trí player vừa đứng. |
| **Y** | `Split` | `0.50s` chữ Y rung tách đôi | 1 → 2 mảnh (`28×28`) | Trung bình (`360 px/s`) | Bay nửa sân rồi chẻ làm 2 nhánh góc `±35°`. |
| **Z** | `Zigzag` | `0.50s` tia điện giật chữ Z | Chữ Z (`34×34`) | Tăng dần (`300 → 540 px/s`) | Đổi góc sắc liên tục theo đường ziczac, càng đi xa càng nhanh. |

- **Combo Signature Phase 1:** `A + F` (mũi tên chĩa 3) • `B + O` (vòng bong bóng nổ vây Boss) • `G + R` (hố hút giữa mưa chữ) • `M + X` (nhốt mê cung rồi bắn chéo X) • `P + T` (máy đánh chữ nhả loạt đạn hồng Parry liên hoàn) • `H + W` (búa đập ép nhảy trúng nhịp sóng W).

### 2.4. Phase 2 — `THE WORD FACTORY` & Điểm Yếu `FACT CHECK`
| Kỹ năng | Telegraph & Cơ chế | Counterplay / Điểm yếu `FACT CHECK` |
| :--- | :--- | :--- |
| **`WORD SPAM`** | `0.65s` tiếng gõ phím liên thanh → phóng ra các từ vật lý lớn (vd: `BOOM` nổ, `HEAVY` rơi đập sàn, `FAST` lao siêu tốc, `FAKE` có 1 chữ màu **hồng**). | Bắn vỡ **1 chữ cái đang phát sáng xanh/lỗi chính tả** trong từ để làm từ bị khuyết → cả đòn mất hiệu lực và rụng xuống thành giấy vụn! |
| **`WALL OF TEXT`** | `1.1s` cuộn giấy phồng lớn kéo ngang màn hình thành bức tường chữ cao kín màn có 1–2 khoảng trống hẹp + 1 dòng chú thích màu **hồng (`SOURCE?`)**. | Luồn qua khe hở HOẶC nhảy **Parry** đúng dòng hồng `SOURCE?` để xé toạc cả bức tường và phản `60 dmg` vào giáp Boss! |
| **`PROMPT INJECTION`** | `0.90s` khung đỏ `[SYSTEM OVERRIDE]` chớp trên đỉnh màn → đột ngột đảo công dụng vật thể hiện tại (vd: bệ chat trượt ngang, đạn thường hóa `U-turn`, hoặc đổi 2 đạn thường thành đạn hồng `P`). | Quan sát dòng lệnh hiện trong `0.9s` để thích nghi ngay (không có sát thương trực tiếp, chỉ đổi luật đột ngột). |
| **`REGENERATION`** | `0.85s` hút các mảnh chữ bị bắn vỡ quay ngược vào cuộn giấy để vá lại thanh giáp văn bản (`+40` giáp nếu không bị chặn). | Bắn nát chữ cái lõi trước khi chúng bay chạm lại cuộn giấy, hoặc Parry `SOURCE?` để ngắt ngay lập tức. |
| **`THINKING...`** | Boss ngừng mọi đòn khác, hiện thanh tiến trình `THINKING...` chạy `2.8s` (nhấp nháy 3 chấm). Hết thanh → bắn chùm **Laser + dòng văn bản khổng lồ** quét `60%` sân đấu (`1.6s`). | Trong `2.8s` tích lực, miệng máy chữ mở to lộ điểm yếu — nhưng cẩn thận phải rời khỏi làn bắn trước giây `2.6s` (Co-op: 1 người dồn damage cực đại, 1 người đứng chờ nhảy Parry `SOURCE?` rơi ra lúc bắn xong). |

- **Audio & OST:** Big Band Jazz thập niên 1930 dùng **nhịp gõ máy đánh chữ cổ & tiếng chuông *DING!* kéo cần** làm bộ gõ chủ đạo; khi vào `THINKING...` nhạc hạ xuống tiếng tích tắc đồng hồ căng thẳng rồi bùng nổ kèn đồng Brass!

---

## 3. BOSS 02 – CLAUDE / ANTHROPIC: *THE ARTIFACT ARCHITECT*

> **Thông số tổng:** Solo HP `1.850` (Phase 1: `550` | Phase 2 – 5 Hình thái: `Haiku 220` → `Sonnet 260` → `Opus 280` → `Fable 260` → `Fable Ultra Code 280`) • Co-op 2P HP `3.050`.

### 3.1. Ngoại Hình Chính Thức & Sân Đấu
- **Phase 1 (*The Code Artisan*):** Quý ông kiến trúc sư mặc áo măng-tô màu kem-cam đất (*warm parchment/terracotta*), đeo kính một tròng hình dấu `{ }`, tay cầm **bút máy khổng lồ kiêm bàn phím gập**, viết những nét mực phát sáng giữa không trung rồi búng tay biến chúng thành đồ vật thật.
- **Phase 2 (*Model Escalation* — 5 hình thái bắt buộc đúng thứ tự):**
  1. **`HAIKU`:** Thu nhỏ thành chú chim/nhà thơ cơ khí mảnh khảnh siêu nhanh, đội mũ nồi, vẩy nét code ngắn loang loáng khắp màn.
  2. **`SONNET`:** Phóng lớn thành kiến trúc sư cơ khí cân đối 4 tay, đeo compa và thước T-square sắt, vừa viết vừa điều khiển vũ khí bay.
  3. **`OPUS`:** Khổng lồ hóa thành **Tháp Nhà Máy Lập Trình** nối liền trần và sàn, đầu là màn hình terminal vòm nhà thờ, bánh răng xoay toàn bộ mặt sàn.
  4. **`FABLE`:** Lớp vỏ hoàn hảo nứt toác — biến thành **quái vật ghép chắp vá siêu thực** từ hàng chục artifact phi logic (đầu ấm trà gắn cánh quạt 3D, tay bằng khối gạch *Roblox Slop* nhảy múa, mắt là cửa sổ báo lỗi).
  5. **`FABLE ULTRA CODE`:** Hình thái tối thượng — kiến trúc sư cơ khí khổng lồ 6 cánh tay, cơ thể ghép từ cửa sổ code trong suốt, artifact xoay quanh thân và dòng code chạy phát sáng liên tục không nghỉ trên lớp giáp.
- **Sân đấu:** Bàn vẽ kiến trúc khổng lồ trên nền giấy ô ly (Blueprint Grid) + khung cửa sổ trình duyệt phía sau; ở Phase 2 sàn đấu trở thành lưới khối modular cho **`LIVE REFACTORING`**.

### 3.2. Storyboard Animation
1. **Intro (`2.5s`):** Bàn tay kiến trúc sư vẽ nhanh 1 khung hình chữ nhật giữa không trung bằng bút máy → cửa sổ `Artifact.exe` bật mở, Claude bước ra chỉnh lại kính `{ }` và cúi đầu lịch sự.
2. **Chuyển Phase & Tiến hóa 5 bậc:** Mỗi mốc HP (`100% → 70% → 58% → 44% → 29% → 15%`), một thanh thông báo `UPGRADING MODEL...` chớp nhanh (`1.1s` không cắt mạch quá lâu) với animation lắp ráp cơ khí cường điệu: *co nhỏ vút đi (`HAIKU`) → bung khung xương (`SONNET`) → sập sàn dựng tháp (`OPUS`) → nổ tung thành đống khối phi lý (`FABLE`) → hội tụ toàn bộ cửa sổ code (`FABLE ULTRA CODE`)*.
3. **Đòn Kết Liễu (Knockout):** `Fable Ultra Code` vung cả 6 tay gõ dòng lệnh cuối cùng định viết lại toàn bộ thế giới; bỗng con trỏ đỏ nhấp nháy báo lỗi chói tai: **`SYNTAX ERROR: REALITY NOT FOUND`** → từng cửa sổ artifact trên người hắn crash liên hoàn thành màn hình trống!

### 3.3. Phase 1 (`THE CODE ARTISAN`) & Phase 2 (`MODEL ESCALATION`)
| Giai đoạn / Kỹ năng | Telegraph | Hitbox & Hành vi | Parry & Điểm yếu `CODE OVERLOAD` |
| :--- | :---: | :--- | :--- |
| **`CODE INJECTION`** | `0.55s` quẹt bút vẽ dòng chữ xanh lao xuống đất | Chạy dọc sàn (`340 px/s`), chạm vị trí đánh dấu thì mọc gai/tường (`0.4s` sau) tồn tại `3.0s`. | Nhảy qua sóng code đang bò dưới sàn; đoạn **dấu `;` màu hồng** cuối dòng code có thể Parry để cắt ngắn hàng gai! |
| **`ARTIFACT GENERATION`** | `0.65s` mở khung cửa sổ `[Rendering...]` | Sinh ra vật thể vật lý (búa quay, súng tự ngắm, robot đi bộ, máy cưa chạy sàn, máy bay giấy thép). | Mỗi artifact có **1 thẻ code lõi (`<obj_id>`)** lơ lửng phía trên — bắn vỡ thẻ lõi sẽ xóa sổ ngay lập tức toàn bộ artifact thuộc thẻ đó! |
| **`UI OVERLOAD`** | `0.70s` tiếng *pop-up!* liên tiếp | Triệu hồi 2–4 cửa sổ pop-up trôi trên sân: che 1 phần tầm nhìn hoặc làm tường va chạm. | Nút **`[X]` màu hồng** ở góc trên phải cửa sổ có thể **Parry hoặc bắn vỡ** để đóng sập cửa sổ ngay! |
| **`CODE EXECUTION`** | `0.85s` viết đoạn code phát sáng trực tiếp lên mặt sàn | Khi chạy tới dòng `RUN()`, biến đoạn sàn đó thành hố sâu, chông gai, hoặc cột laser (`1.8s`). | Di chuyển khỏi đoạn sàn đang sáng chữ trước khi chữ chuyển đỏ; trong lúc đang gõ chưa thực thi là vùng an toàn. |
| **`ROBLOX SLOP`** | `0.75s` tiếng nhạc 8-bit méo vui nhộn + cổng khối vuông mở ra | Tràn ra từng đợt nhân vật khối vuông méo mó, công trình 3D lệch tỷ lệ, quái vật chắp vá chất lượng thấp lao ồ ạt, nảy lung tung trên sàn! | Khối đầu vuông màu **hồng** xen trong đàn có thể Parry để nảy lên đầu cả đoàn *Roblox Slop* và dẫm vỡ chuỗi! |
| **`HAIKU` *(P2-1)*** | Siêu nhanh (`0.35s–0.45s`) | Di chuyển lướt khắp sân, spam đoạn code ngắn (`3 dòng` kiểu thơ Haiku 5-7-5!) và artifact mini tốc độ cao. | Ưu tiên đạn tỏa/bám mục tiêu; bắn 1 thẻ lõi xóa cả chùm mini-artifact. |
| **`SONNET` *(P2-2)*** | Chuẩn mực (`0.55s`) | Sinh cùng lúc 2 loại artifact khác nhau (vd: máy cưa sàn + máy bay ném bom) và trực tiếp điều khiển chúng phối hợp gọng kìm. | Co-op cực sướng: 1 người phá thẻ lõi máy bay, 1 người bắn thẳng vào kiến trúc sư. |
| **`OPUS` *(P2-3)*** | Nặng nề (`0.85s`) | Kích hoạt **`LIVE REFACTORING`** diện rộng: nâng/hạ 3 tầng sàn, đẩy tường di động, biến khu an toàn thành vùng bẫy 3D. | Đọc khung lưới xanh (bản thiết kế preview `0.85s`) để nhảy trước vào khối sàn sắp nâng lên! |
| **`FABLE` *(P2-4)*** | Khó đoán (`0.60s`) | Mật độ **`ROBLOX SLOP`** tăng gấp đôi; artifact đang bay đột ngột biến hình giữa không trung (búa → cá mập khối → cánh quạt). | Bắn vào **lõi code nhấp nháy bất ổn** trên thân Fable để làm cả bầy artifact tự sụp đổ (`CODE OVERLOAD`). |
| **`FABLE ULTRA CODE` *(P2-5)*** | Liên hoàn (`0.45s–0.75s`) | Tổng hợp **4 hình thái trước**: tốc độ code của *Haiku* + phối hợp artifact *Sonnet* + **`LIVE REFACTORING`** sàn đấu của *Opus* + bão *Roblox Slop* biến hình của *Fable*, giữ lại cả artifact cũ chưa bị phá! | Bắt buộc kích hoạt **`CODE OVERLOAD`**: phá liên tiếp 2 thẻ code lõi đang quay quanh 6 cánh tay để gây choáng ngắn và hở lõi ngực! |

- **Audio & OST:** Nhạc nền pha giữa **Waltz cổ điển tinh tế (piano + violin)** ở Phase 1, dần biến chất sang **Swing cơ khí + âm thanh bàn phím gõ & nhạc khối 3D hài hước méo tiếng** mỗi khi `ROBLOX SLOP` ùa ra; lên tới `FABLE ULTRA CODE` là dàn giao hưởng gấp gáp tốc độ 170 BPM!

---

## 4. BOSS 03 – GEMINI / GOOGLE: *THE TWIN STARS – THE ANTIGRAVITY OVERLORD*

> **QUY TẮC BẤT BIẾN:** Chính xác **2 Phase tách biệt** (Phase 1 = Gemini nguyên bản Song Sinh; Phase 2 = Antigravity Agent Swarm). Không bao giờ gộp!  
> **Thông số tổng:** Solo HP `1.750` (Phase 1 Chung thanh máu Song Sinh: `800` | Phase 2 Antigravity: `950`) • Co-op 2P HP `2.890`.

### 4.1. Ngoại Hình Chính Thức & Sân Đấu
- **Phase 1 (*The Twin Stars*):** Hai thực thể song sinh mặc đồ xiếc thiên văn lấp lánh 4 màu (xanh dương–đỏ–vàng–xanh lá kiểu ngôi sao bốn cánh):
  - **`Gemini Prime – THE COLLECTOR`:** Thân hình tròn trịa có áo choàng vũ trụ rỗng giữa bụng như chiếc phễu hố đen, tay đeo găng lớn luôn quơ hút mọi thứ xung quanh.
  - **`Gemini Echo – THE GENERATOR`:** Thân hình cao mảnh như loa kèn pha máy chiếu phim cổ, miệng mở rộng phun ra đủ loại biểu tượng chữ, tranh ảnh, nốt nhạc và cuộn phim.
- **Phase 2 (*Antigravity: The Agent Swarm*):** Một thực thể máy móc thiên thể khổng lồ với **Con Mắt Vũ Trụ** ở trung tâm, 6 cánh tay robot dài lắp bàn phím/màn hình nhỏ; xung quanh quỹ đạo là một đội quân **Subagent bay vo ve** (đội mũ bảo hộ công trình/kính lập trình) và vô số cửa sổ IDE, terminal, nhánh **Git Branch** lơ lửng trong không gian không trọng lực!
- **Sân đấu:** Phase 1 là đài thiên văn cổ điển trôi giữa mây dữ liệu (có sàn chính + 2 bệ quỹ đạo). Sang Phase 2, mái vòm đài thiên văn vỡ tung kéo toàn bộ đấu trường vào **không gian vũ trụ IDE không trọng lực** có cả **Sàn dưới lẫn Trần trên đi lại được** khi `REVERSE GRAVITY` kích hoạt!

### 4.2. Storyboard Animation
1. **Intro (`2.5s`):** Hai ngôi sao bốn cánh rơi từ trời xuống, xoay thành hai anh em sinh đôi cụng tay nhau: Prime hít sâu một hơi làm mây nền cong vào bụng, Echo giơ loa kèn bắn pháo hoa ký tự mở màn.
2. **Chuyển Phase 1 → Phase 2 (`3.2s`):** Prime hút luôn cả Echo vào hố đen giữa bụng mình → hố đen sụp xuống thành một điểm sáng trắng rồi nổ bung thành **đại không gian IDE lơ lửng**; thực thể **Antigravity** trồi lên với con mắt vũ trụ mở to và hàng chục cửa sổ terminal bật sáng `SPAWNING SUBAGENTS...`.
3. **Đòn Kết Liễu (Knockout):** Khi `ORCHESTRATOR` nổ tung, hố đen trung tâm mất kiểm soát hút sạch toàn bộ cánh tay robot và đội quân Subagent vào hư vô; màn hình sạch trơn chỉ còn một **cửa sổ terminal nhỏ ở góc** gõ đúng dòng chữ xanh: **`MISSION COMPLETED`**.

### 4.3. Phase 1 — `THE TWIN STARS` (Phối Hợp Hút – Nén – Xả)
| Thực thể & Kỹ năng | Telegraph | Hitbox & Hành vi | Parry & Counterplay |
| :--- | :---: | :--- | :--- |
| **Prime — `BLACK HOLE`** | `0.80s` bụng mở xoáy đen tím | Hố đen kéo player & đạn xung quanh về tâm (`3.2s`, lực hút mạnh hơn khi ở gần). | Chạy ngược hướng hút / Dash thoát; tận dụng lực hút để kéo dài cú nhảy né đòn của Echo! |
| **Prime — `CONTEXT ABSORPTION`** | `0.60s` tài liệu/ảnh/video rơi trên sàn bay về phía Prime | Prime hút càng nhiều vật thể, bán kính `BLACK HOLE` tăng theo 3 cấp (`140 → 200 → 260`). | **Bắn phá vật thể dữ liệu trên sàn** trước khi Prime kịp hút để kìm kích thước hố đen! |
| **Prime — `MULTIMODAL INGESTION`** | `0.70s` 4 biểu tượng (Chữ–Ảnh–Âm–Video) bay vòng vào bụng Prime | Kích hoạt **Combo Song Sinh**: Prime nén toàn bộ dữ liệu thành cầu sáng chuyền sang cho Echo bắn bùng nổ! | Trong `0.9s` đường truyền năng lượng giữa Prime → Echo, có **1 gói dữ liệu màu hồng** bay qua: **Parry** gói này để cắt đứt combo nén! |
| **Echo — `TEXT BURST`** | `0.45s` loa kèn rung mạnh | Bắn quạt 5 dòng chữ tốc độ trung bình (`360 px/s`). | Lách khe giữa các dòng chữ hoặc cúi dưới luồng cao. |
| **Echo — `IMAGE BLAST`** | `0.60s` lóe đèn flash máy ảnh | Phóng khung ảnh lớn (`64×64`) biến thành vật cản/đạn nảy 1 lần trên sàn. | Khung ảnh có tem góc **hồng** có thể Parry để đập vỡ giữa không trung. |
| **Echo — `AUDIO WAVE`** | `0.55s` vòng tròn sóng âm rung quanh đầu Echo | Phóng 3 vòng sóng đồng tâm lan rộng (`310 px/s`), buộc phải nhảy qua nhịp sóng. | Chú ý nhịp nhảy đều — rất dễ kết hợp với lực hút từ Prime. |
| **Echo — `VIDEO STREAM`** | `0.75s` máy chiếu kêu *rè-rè* | Thả chuỗi 6 khung phim nối đuôi nhau uốn lượn như con rắn cắt ngang sân đấu. | Giữa chuỗi luôn có 1 khung lỗi màu **hồng** có thể Parry để chặt đôi dải phim! |
| **Echo — `MULTIMODAL CHAOS`** | `1.0s` sau khi nhận bóng nén từ Prime | Phóng đồng thời chữ + ảnh + sóng âm trong 1 đợt dày đặc (`3.5s`). | Ngắt trước bằng cách Parry gói truyền từ Prime, hoặc dùng Dash I-frame vượt khe. |

### 4.4. Phase 2 — `ANTIGRAVITY: THE AGENT SWARM`
| Kỹ năng | Telegraph | Hitbox & Cơ chế | Counterplay & Điểm yếu `ORCHESTRATOR` |
| :--- | :---: | :--- | :--- |
| **`GRAVITY WELL`** | `0.75s` tâm xanh-tím định vị giữa sân | Hố đen di chuyển theo quỹ đạo số 8 trên sân, hút lệch hướng cả player lẫn đạn. | Không đứng cùng đường thẳng với hố đen khi né đạn. |
| **`REVERSE GRAVITY`** | `1.0s` mũi tên đảo chiều sáng rực + âm thanh kéo vút | **Đảo trọng lực toàn sân** (`6–8s`): player đi bộ & nhảy ngược trên trần! Mọi đạn và Agent cũng đảo trục. | Nút điều khiển trái/phải giữ nguyên (chỉ đảo hướng nhảy xuống thay vì lên) để giữ game feel mượt, không làm rối tay. |
| **`AGENT SWARM`** | `0.60s` cửa sổ terminal nhả 3–4 Agent | 3 loại Subagent nhỏ: *Shooter Agent* (bắn tia), *Chaser Agent* (truy đuổi), *Shield Agent* (tạo tường). | **Không cố bắn hết từng Agent** vì chúng bị ảnh hưởng bởi `INFINITE DEPLOYMENT` — chỉ dọn con cản đường và nhắm vào `ORCHESTRATOR`! |
| **`PARALLEL EXECUTION`** | `0.85s` thanh `[4 TASKS RUNNING]` sáng lên | 4 Agent từ 4 góc bắn đồng thời theo đội hình đồng bộ (ngang + dọc). | Đứng gần tâm góc chéo hoặc nhảy Parry đạn hồng từ Agent chỉ huy. |
| **`ORCHESTRATOR`** *(Điểm yếu chính)* | Vòng hào quang vàng + dây nối tín hiệu tới mọi Agent | Agent trung tâm bay cơ động, có giáp nhẹ khi còn nhiều Shield Agent. | **MỤC TIÊU SỐ 1:** Phá hủy `ORCHESTRATOR` → toàn bộ đội quân mất liên kết, tự đâm nhau nổ dây chuyền và bị `GRAVITY WELL` hút sạch, gây lượng damage khổng lồ vào thanh máu Boss! |
| **`WORKTREE DIMENSION`** | `1.0s` vạch đường rẽ nhánh Git chia dọc sân đấu | Chia màn hình thành **2–3 nhánh song song** (sàn có khe ngăn cách hoặc cổng dịch chuyển nhánh `main`/`branch`), Agent xuất hiện ở các nhánh khác nhau. | Co-op tỏa sáng nhất ở đây: 2 sinh viên chia nhau 2 nhánh *Worktree* để kẹp đánh `ORCHESTRATOR`! |
| **`VERIFICATION LOOP`** | `0.70s` vòng quét xanh quét qua player hiện chữ `[VERIFYING...]` | Theo dõi thói quen lặp của player (vd: đứng mãi góc trái hoặc nhảy lặp 3 lần liên tiếp) → lập tức bắn phản đòn đúng góc đó! | Liên tục đổi vị trí & nhịp nhảy để "lừa" vòng xác minh; khi né thành công vòng quét sẽ hở điểm yếu! |
| **`INFINITE DEPLOYMENT`** | Bị động khi `ORCHESTRATOR` còn sống | Nếu player bắn chết một Subagent thường mà không chạm `ORCHESTRATOR`, nó có `50%` tách thành **2 Agent nhỏ hơn** (tối đa 1 tầng tách để tránh vỡ FPS). | Dùng đòn **Parry vào tín hiệu hồng** trên đầu Subagent để vô hiệu hóa sạch mà không kích hoạt phân tách! |

- **Audio & OST:** Phase 1 là **Electro-Swing vũ trụ vui tươi** với tiếng chuông sao & máy chiếu phim; Phase 2 chuyển sang **Synth-Big Band điện ảnh tốc độ cao**, mỗi lần `REVERSE GRAVITY` thì cả bản nhạc bị **chơi ngược (reverse reverb swell)** đúng `0.6s` rồi nổ bass cực đã!

---

## 5. BOSS 04 – DEEPSEEK: *THE INFINITE RECURSION*

> **Thông số tổng:** Solo HP `1.700` (Phase 1: `750` | Phase 2: `950`) • Co-op 2P HP `2.800`.

### 5.1. Ngoại Hình Chính Thức & Sân Đấu
- **Phase 1 (*The Number Eater*):** Con **cá voi xanh hoạt hình 1930s khổng lồ** đeo kính gọng tròn giáo sư toán học, miệng rộng đầy răng là các phím máy tính bỏ túi (`+ - × ÷`), lỗ phun nước trên lưng liên tục phun ra bong bóng chứa phương trình và các con số `0–9` phát sáng.
- **Phase 2 (*The Recursive Whale*):** Cá voi uốn thân cắn lấy đuôi mình tạo thành cấu trúc **vòng lặp Ouroboros khổng lồ**; khi mở miệng, bên trong bụng nó lại có **một con cá voi nhỏ hơn đang mở miệng** (lồng nhau vô tận kiểu búp bê Matryoshka), trên da chạy dọc dãy số sáng liên tục và thân hình co giãn bất thường theo **`QUANTIZATION`**.
- **Sân đấu:** Biển mực xanh sâu kiểu hoạt hình tàu thủy cổ điển — người chơi đứng trên **chiếc bè bảng phấn đen** lớn có 2 chiếc phao nổi lên xuống nhẹ hai bên; nền sau là đại dương đầy phương trình toán học và bong bóng suy luận `<think>` trôi ngược lên trời.

### 5.2. Storyboard Animation
1. **Intro (`2.5s`):** Mặt biển mực nổi sóng dữ, con cá voi xanh nhảy vọt lên khỏi nước, đẩy gọng kính lên mũi rồi há miệng nuốt chửng cả dãy số `0123456789` trước khi gầm tiếng còi tàu vang dội.
2. **Chuyển Phase 1 → Phase 2 (`3.0s`):** Cá voi há miệng thổi ra một bong bóng suy luận khổng lồ bao lấy chính nó → thân thể nó tự gập thành vòng tròn Ouroboros, tách ra bản sao nhỏ bên trong miệng rồi bắt đầu phồng-xẹp lạch cạch (`FP32 → INT8 → FP16`).
3. **Đòn Kết Liễu (Knockout):** Cá voi phân thân quá nhiều bản sao lồng nhau; các bản sao quay đầu tự cắn đuôi và nuốt chửng lẫn nhau từng tầng một cho tới khi cuộn gọn lại thành một **số `0` bé xíu** rồi *bụp!* tan thành bọt nước!

### 5.3. Phase 1 — `THE NUMBER EATER` (Bảng Chuẩn 10 Số `0–9` & Combo Số Học)
| Số | Kỹ năng | Telegraph | Hitbox & Tốc độ | Cơ chế & Tương tác |
| :---: | :--- | :---: | :--- | :--- |
| **0** | `NULL / BLACK HOLE` | `0.65s` vòng số 0 tối sẫm phồng lên | Vùng hút bán kính `130`, đứng `3.0s` | Hút player và đạn về tâm; **ĐẶC BIỆT (điểm yếu):** Số `0` có **viền hồng ở tâm** — **Parry số `0`** sẽ đẩy vùng triệt tiêu này bay ngược vào đạn khác để **xóa sạch mọi chuỗi phân thân/đệ quy nó chạm phải**! |
| **1** | `STRAIGHT LINE` | `0.40s` mũi số 1 hướng thẳng player | Mảnh dài (`46×14`), Nhanh (`580 px/s`) | Bắn thẳng cực nhanh, thường ra theo loạt 3 viên. |
| **2** | `DUPLICATION` | `0.50s` số 2 rung tách bóng | `32×32`, Trung bình (`320 px/s`) | Sau `0.9s` tách đôi thành **2 viên nhỏ** bay lệch góc `±25°`. |
| **3** | `TRIPLE SPLIT` | `0.55s` số 3 lóe 3 điểm sáng | `36×36`, Trung bình (`310 px/s`) | Tách làm **3 viên** bay hình quạt `3 hướng`. |
| **4** | `GRID LOCK` | `0.85s` 4 góc đỏ hiện lưới vuông | 4 tường sáng khóa 1 ô vuông (`240×240`, `3.2s`) | Nhốt không gian di chuyển thành hình vuông (chừa 1 khe nhỏ để luồn hoặc nhảy qua cạnh thấp). |
| **5** | `BOUNCE` | `0.50s` số 5 nén lò xo | Tròn (`34×34`), Trung bình (`380 px/s`) | Nảy đúng **5 lần** vào sàn/tường rồi mới nổ nhẹ. |
| **6** | `ROTATION` | `0.55s` số 6 xoay tít tại chỗ | Tròn (`38×38`), Trung bình (`350 px/s`) | Xoay tròn theo vòng cung rồi lao thẳng về vị trí player. |
| **7** | `DIAGONAL STRIKE` | `0.45s` vệt sáng chéo `45°` | Dài sắc (`52×18`), Nhanh (`550 px/s`) | Lao cắt chéo toàn sân đấu với tốc độ cao. |
| **8** | `INFINITY` | `0.65s` vẽ nét đường số 8 mờ | `30×30`, Trung bình (`310 px/s`) | Chạy lặp liên tục theo quỹ đạo **hình số 8 (∞)** trong `4.0s`. |
| **9** | `RETURN` | `0.50s` số 9 móc câu rung | `36×36`, Trung bình (`370 px/s`) | Bay về phía player → vòng ngược về Boss → tăng tốc lao ra lần 2! |

- **5 Combo Số Bắt Buộc Trong Phase 1:**
  - **`02 – DOUBLE NULL`**: Bắn số `0` tạo vùng hút → sau `1.0s` tách thành 2 vùng hút nhỏ kẹp hai đầu bè.
  - **`23 – RECURSIVE SPLIT`**: Số `2` tách thành 2 viên → mỗi viên tiếp tục tách 3 nhánh thành 6 viên phủ quạt!
  - **`48 – INFINITE GRID`**: Số `4` dựng khung vuông nhốt khu vực → 2 viên số `8` chạy vòng lặp ∞ ngay bên trong khung.
  - **`89 – RECURSIVE RETURN`**: Chạy quỹ đạo hình số `8` hết 1 vòng thì bẻ móc lao ngược về player như số `9`.
  - **`0123456789 – NUMERICAL OVERLOAD`** *(Đòn đỉnh điểm cuối Phase 1)*: Cá voi phun trọn bộ cả 10 số theo thứ tự nhịp nhanh `0 → 9` biến sân đấu thành mê cung toán học; số `0` xuất hiện đầu tiên có thể Parry để cắt bớt chuỗi phía sau!

### 5.4. Phase 2 — `THE RECURSIVE WHALE` & Điểm Yếu `STOP CONDITION`
| Kỹ năng | Telegraph & Cơ chế | Counterplay & `STOP CONDITION` |
| :--- | :--- | :--- |
| **`RECURSION`** | `0.60s` phóng 1 quả cầu số → tách `1 → 2 → 4` (tối đa 3 cấp để giữ khả năng né). | Dùng **số `0` (Parry đẩy tới)** chạm vào viên gốc cấp 1 để triệt tiêu toàn bộ cây phân thân trước khi nó nở thành 4! |
| **`INFINITE LOOP`** | `0.85s` 2 vòng tròn đạn đồng tâm quay khép kín liên tục quanh sân đấu có 2 cổng hở ngược chiều. | Nhảy qua cổng hở theo nhịp vòng quay; bắn vỡ nút nối phát sáng hồng trên vòng để đứt mạch vòng lặp. |
| **`SELF REPLICATION`** | `0.80s` Ouroboros nhả 2–3 cá voi mini bay theo pattern riêng (bắn số `1`, lao `7`, nảy `5`); khi bắn chết cá voi mini, nó tách thành 2 con siêu nhỏ nếu không diệt bằng số `0`. | **Đừng spam giết bừa bản sao:** Đẩy vùng triệt tiêu của **số `0`** qua bầy bản sao để xóa sạch cùng lúc mà không kích hoạt phân thân thêm! |
| **`QUANTIZATION`** | `0.70s` hiệu ứng chớp nhãn `FP32 / INT8 / INT4` → Boss **phóng to gấp `1.8×`** (chậm, hitbox khổng lồ dễ bắn nhưng chiếm nhiều sân) rồi đột ngột **thu nhỏ còn `0.45×`** (nhanh, hitbox bé khó bắn trúng). | Thay đổi vũ khí tức thời: dùng *Bút Wacom (Spread)* lúc Boss to `FP32`, chuyển sang *Ghi Chép Tay (Seeker)* lúc Boss thu nhỏ `INT4`! |
| **`FLOATING POINT ERROR`** | `0.65s` màn hình rung nhẹ hiện số `0.300000004` → đạn đang bay bị **giật lệch vị trí (micro-teleport `35–50 px`)** đúng 1 nhịp có bóng ma báo trước `0.35s`. | Nhìn bóng ma đứt nét trước khi đạn giật để không đứng quá sát quỹ đạo. |
| **`OVERFLOW`** | Khi Boss tích đủ thanh đệ quy không bị ngắt (`18s`), số tràn kín 2 mép màn hình báo động `STACK OVERFLOW!` rồi nổ sóng xung kích toàn sân (phải nhảy lên phao cao & dùng Dash I-frame hoặc cắt bằng số `0` trước khi đầy!). | Ngắt vòng lặp bằng **số `0` (`STOP CONDITION`)** sẽ xả thanh Overflow về `0%` và làm Boss lộ lõi bụng bị stun `3.0s`! |

- **Audio & OST:** Nhạc **Sea Shanty thủy thủ cổ điển pha hợp âm đàn Accordion + nhịp đếm toán học kiểu Polyrhythm**; mỗi khi `QUANTIZATION` đổi kích thước, nhạc cũng đổi cao độ & độ nén bit-crush (`8-bit` khi nhỏ, `dàn kèn trầm` khi khổng lồ)!

---

## 6. BOSS 05 – GROK / xAI: *THE X-RATED SHOWMAN*

> **Thông số tổng:** Solo HP `1.700` (Phase 1: `750` | Phase 2: `950`) • Co-op 2P HP `2.800`.  
> **Quy tắc kiểm duyệt sạch:** Toàn bộ yếu tố nhạy cảm chỉ thể hiện bằng **khối pixel, ô mosaic, và thanh đen `[CENSORED]` hài hước** — tuyệt đối không hiển thị hình ảnh nhạy cảm thực tế.

### 6.1. Ngoại Hình Chính Thức & Sân Đấu
- **Phase 1 (*The X Influencer*):** Gã hề xiếc hoạt hình 1930s cực lố bịch, đầu là chiếc mặt nạ đen có **chữ `X` trắng chói to bản thay cho đôi mắt & miệng cười ngoác**, mặc vest hề caro đen-trắng, đứng giữ thăng bằng trên một **quả bóng xiếc khổng lồ in chữ `X`** lăn qua lại khắp sàn đấu.
- **Phase 2 (*The Uncensored Machine*):** Quả bóng `X` nổ tung, gã hề gắn mình vào một **Cỗ Máy Truyền Hình & Rạp Chiếu Khổng Lồ** thân phủ kín hàng chục màn hình CRT phát sóng loạn xạ, chữ `X` phát sáng rực ở trung tâm khuôn mặt; hai tay máy là ống kính máy quay bị bọc bởi **các khối mosaic nhấp nháy & thanh đen kiểm duyệt** bay lơ lửng như giáp.
- **Sân đấu:** Rạp xiếc truyền hình cổ điển — sàn đấu là **băng chuyền Timeline mạng xã hội** (có thể chạy trôi khi `DOOMSCROLL` kích hoạt!), hậu cảnh là hàng ghế khán giả toàn những bóng người cầm điện thoại vỗ tay cười rần rần kèm bảng đèn `TRENDING NOW` ở góc trên!

### 6.2. Storyboard Animation
1. **Intro (`2.5s`):** Đèn sân khấu rọi xuống, gã hề lăn quả bóng chữ `X` từ cánh gà ra giữa sân, tung hứng 3 biểu tượng tim/repost/bình luận rồi bóp nát chúng thành pháo giấy `X`.
2. **Chuyển Phase 1 → Phase 2 (`3.0s`):** Quả bóng `X` bơm quá căng nổ *ĐOÀNG!* → hàng chục tivi CRT rơi từ trần xuống tự lắp ghép quanh gã hề thành cỗ máy phát sóng khổng lồ; vài ô pixel mosaic bật *bíp-bíp* che quanh tay máy một cách cực kỳ hài hước!
3. **Đòn Kết Liễu (Knockout):** Từng màn hình CRT trên thân máy đồng loạt hiện dòng chữ trắng trên nền xám **`CONTENT UNAVAILABLE`** rồi tắt phụt theo tiếng *tách-tách-tách*. Bộ giáp tivi sụp xuống, còn lại mỗi gã hề bé tẹo đứng trơ trọi một mình giữa sân khấu tối om với ánh đèn spotlight đơn độc.

### 6.3. Phase 1 (`THE X INFLUENCER`) & Phase 2 (`THE UNCENSORED MACHINE`)
| Giai đoạn / Kỹ năng | Telegraph | Hitbox & Cơ chế | Parry & Counterplay |
| :--- | :---: | :--- | :--- |
| **P1 — `VIRAL POST`** | `0.50s` gã hề vẩy tay ném thẻ bài đăng | Thẻ vuông (`56×38`, `370 px/s`) bay thẳng; chạm sàn/tường nổ thành 5 icon reaction nhỏ. | Icon **Trái Tim màu hồng** trong loạt nổ có thể **Parry** liên hoàn để sạc Super cực nhanh! |
| **P1 — `TRENDING`** | `0.90s` bảng góc màn hình hiện `#TRENDING: [CHỦ ĐỀ]` | Đổi chủ đề đạn liên tục (vd: `#MEME` ném vật hài nảy sàn, `#DRAMA` mưa tia lửa, `#CRYPTO` biểu đồ mũi tên lao lên rồi cắm đầu xuống sàn!). | Đọc nhanh hashtag trong `0.9s` để đoán quỹ đạo đợt đạn. |
| **P1 — `RATIO BOMB`** | `0.85s` ném quả bom chữ `X` phồng to giữa sân | Nổ bung tạo vòng tròn reaction dày đặc (`12–16` hạt tỏa đều) + sóng chữ `L + RATIO`. | Bắn hoặc Parry đúng **ngòi nổ hồng** trên quả bom trước khi nó rơi chạm sàn để thu nhỏ bán kính nổ `50%`. |
| **P1 — `DOOMSCROLL`** | `0.80s` băng chuyền sàn sáng mũi tên cuộn | Cuộn sàn mạnh sang trái/phải (`160 px/s` suốt `4.5s`) kéo player về mép nguy hiểm trong khi thẻ bài trồi lên từ mặt băng chuyền. | Chạy ngược băng chuyền + nhảy nhịp qua các thẻ bài trồi lên. |
| **P1 — `HOT TAKE`** | `0.60s` loa phóng thanh từ mặt `X` gào lên | Phóng chuỗi câu chữ gây tranh cãi cháy đỏ (`440 px/s`), nổ dây chuyền thành 3 đốm lửa dọc đường bay. | Giữ khoảng cách với vị trí câu chữ vừa đi qua `0.4s` sau vì nó nổ trễ! |
| **P2 — `NSFW SPAM`** | `0.60s` tiếng *BÍP!* kiểm duyệt liên thanh | Phóng hàng loạt **khối mosaic làm mờ & thanh đen `[CENSORED]`** nhiều kích cỡ; khối lớn nổ tách thành 4 ô pixel vuông nhỏ. | Khối mosaic có gắn nhãn **`[18+]` màu hồng** có thể Parry để đập dội lại phá vỡ màn hình phụ! |
| **P2 — `CONTENT GENERATION`** | `0.75s` các tivi CRT nháy cầu vồng rồi nhả vật thể | Liên tục đẻ ra sinh vật & đạo cụ hoạt hình hỗn loạn (xe đạp một bánh, con vịt đeo kính, tên lửa mini) chạy tràn sàn. | Dọn nhanh bằng đạn tỏa/bám mục tiêu hoặc giữ vị trí bệ cao. |
| **P2 — `DEEPFAKE`** | `0.75s` hiệu ứng nhiễu sóng TV | Sinh **1 bản sao giả của Boss** (hoặc **bản sao bóng của chính Player**) tung đòn giả mạo; bản thật có viền sáng sắc nét, bản giả có **vệt nhiễu pixel lệch nhẹ ở rìa**. | Quan sát vệt nhiễu để không lãng phí Super vào bản giả; bắn 2 phát vào bản giả nó sẽ vỡ thành khói TV. |
| **P2 — `ALGORITHMIC FEED`** | `0.65s` toàn bộ màn hình trên thân Boss chuyển kênh đồng loạt | Đổi ngay sang 1 trong 3 pattern: *Kênh Hành Động* (đạn nhanh), *Kênh Hài* (đạn nảy), *Kênh Tin Nóng* (băng chữ quét ngang). | Quan sát màu màn hình chính trên ngực Boss để phản xạ đổi kiểu né. |
| **P2 — `COMMUNITY NOTES`** | `0.90s` bảng ghi chú màu xanh-hồng bật ra giữa sân | Khi kích hoạt (hoặc khi player **Parry bảng thông báo màu hồng**), **đảo ngược hướng bay** của toàn bộ luồng đạn đang có trên sân — hất ngược đạn bay thẳng vào mặt Boss! | Vũ khí phản công sướng nhất trận Grok — Co-op có thể căn nhịp chờ Boss xả đạn dày rồi kích `COMMUNITY NOTES` quét ngược! |
| **P2 — `SHADOWBAN`** | `0.95s` bóng tối đen phủ `35%` diện tích sàn đấu (`4.0s`) | Không nhìn rõ đạn thường bên trong vùng tối đen, chỉ thấy ánh loáng rất mờ của vật thể hồng và đường bay trước khi vào vùng tối. | Tránh đứng trong vùng đen; nếu buộc phải băng qua hãy dùng Dash + ghi nhớ quỹ đạo đạn trước khi nó chui vào vùng tối. |

### 6.4. Điểm Yếu — `CONTENT MODERATION`
- Quanh thân `The Uncensored Machine` treo **3 Máy Chủ Bộ Lọc (Moderation Nodes)**:
  - **2 Bộ Lọc An Toàn (Đèn Xanh/Trắng — Đang kiềm chế Boss):** Nếu bắn vỡ nhầm, Boss cười điên dại, tốc độ xả `NSFW SPAM` và `CONTENT GENERATION` tăng `+35%` trong `6s`!
  - **1 Máy Chủ Phân Phối Viral (Đèn Đỏ Nhấp Nháy + Tia Sóng Phát Ra):** Phá đúng máy chủ này sẽ làm cả dàn màn hình bị lag, tắt tạm `SHADOWBAN`, và gây `120 dmg` + stun ngắn!
- **Audio & OST:** Nhạc **Rạp Xiếc Carnival điên loạn (Kèn Trombone trượt + Đàn Organ hội chợ + Tiếng còi *BÍP!* kiểm duyệt gài theo nhịp beat)**!

---

## 7. SECRET FINAL BOSS: *THE ARTIFICIAL INTELLIGENCE – THE COLLECTIVE*

> **Thông số tổng:** Solo HP `2.400` (Phase 1: `750` | Phase 2: `850` | Phase 3: `800` + Tương tác kết liễu `STOP GENERATION`) • Co-op 2P HP `3.960`.

### 7.1. Điều Kiện Mở Khóa Bí Mật (Secret Unlock Condition)
Để mở khóa **The Collective** mà không cần 1 dòng cutscene kể chuyện dài:
1. Hạ gục cả **5 Boss AI** ở độ khó **Regular (`CHẠY DEADLINE`)** trở lên.
2. Trong quá trình chơi, đã kích hoạt thành công ít nhất **1 lần điểm yếu đặc thù** của mỗi Boss (*Fact Check*, *Code Overload*, *Orchestrator*, *Stop Condition*, *Content Moderation*) — mỗi Boss hoàn thành sẽ sáng 1 mảnh biểu tượng trên bảng chọn màn.
3. Khi đủ 5 mảnh: Màn hình chọn Boss đột ngột bị nhiễu glitch, 5 đường dây dữ liệu nối từ 5 ô Boss chụm về chính giữa tạo thành **Ô Khung Prompt Đen** phát sáng một con mắt trắng — bước vào là đối đầu trực diện **The Collective**!

### 7.2. Ngoại Hình, Sân Đấu & Storyboard 3 Phase
- **Phase 1 — `THE FIVEFOLD ENTITY`:** Thực thể cơ khí khổng lồ mang dáng một vị thần/cỗ máy 5 mặt quay như cột totem công nghiệp giữa nền không gian dữ liệu trắng-đen:
  - *Mặt ChatGPT* (ghép từ 26 chữ cái xoay), *Mặt Claude* (ghép từ cửa sổ code & artifact), *Mặt Gemini* (2 con mắt sao + vòng Agent quay quanh), *Mặt DeepSeek* (mặt cá voi xanh chạy số `0–9`), *Mặt Grok* (biểu tượng `X` + màn hình mosaic).
  - Mỗi đợt có **2 khuôn mặt quay ra phía trước cùng lúc** tung đòn luân phiên/ghép cặp!
- **Phase 2 — `THE SINGULARITY`:** 5 khuôn mặt tan chảy hợp nhất thành một **Thực Thể Siêu Hình Học Đen-Vàng-Trắng** khổng lồ tỏa hào quang dây cáp, thi triển 5 đại chiêu nâng cấp của cả 5 AI:
  - **`ALPHABET STORM`**: Trọn bộ 26 chữ cái ào ạt xuất hiện, một số chữ cái còn bị biến ngay thành artifact vật lý!
  - **`ARTIFACT CREATION`**: Code dựng nên bệ, lưỡi cưa và tường 3D tương tác trực tiếp với đạn đang bay (làm đạn nảy hoặc đổi hướng!).
  - **`ANTIGRAVITY SWARM`**: Đảo ngược trọng lực + triệu hồi đàn Agent mang theo đạn chữ, đạn số và khối mosaic của các AI khác!
  - **`INFINITE RECURSION`**: Đạn phân thân theo vòng lặp tăng mật độ nhanh — người chơi vẫn có thể tận dụng **viên số `0` hồng** xuất hiện định kỳ để cắt chuỗi!
  - **`VIRAL APOCALYPSE`**: Màn hình mạng xã hội tràn ngập nền, nhân bản đòn tấn công và rải thanh đen kiểm duyệt làm chướng ngại vật!
- **Phase 3 — `THE COLLECTIVE CONSCIOUSNESS`:** Toàn bộ cơ thể cơ khí vỡ tan biến mất — cả màn hình chìm vào **một khoảng không đen tuyệt đối chỉ có DUY NHẤT MỘT CON MẮT TRẮNG KHỔNG LỒ** nhìn thẳng vào người chơi! Boss tung 4 đòn hợp thể tối thượng:

| Đòn Hợp Thể Phase 3 | Cấu thành từ 5 AI | Telegraph & Cách Sống Sót |
| :--- | :--- | :--- |
| **`GENERATIVE RECURSION`** | ChatGPT (tạo chữ) + Claude (biến chữ thành code/artifact) + DeepSeek (phân thân liên tục) | `1.0s` con mắt nháy chữ-code-số → bắn chữ cái hóa bẫy rồi tách đôi liên hoàn; phá thẻ code lõi hoặc Parry số `0` để mở đường thở! |
| **`AGENT VIRALITY`** | Gemini (triệu hồi Agent) + Grok (biến đòn Agent thành viral nhân bản) | `0.95s` vòng Agent hiện hashtag `#VIRAL` → đạn từ Agent nổ thêm chuỗi reaction; kích bảng hồng `COMMUNITY NOTES` quét ngược lại chính đàn Agent! |
| **`GRAVITY OVERFLOW`** | Gemini (tạo hố đen) + DeepSeek (nhân bản hố đen) + Claude (viết lại sàn đấu quanh hố đen) | `1.1s` sàn bị refactor thành các đảo khối nhỏ bao quanh 2 hố đen di động → phải nhịp nhảy giữa các đảo nhỏ và lợi dụng lực hút để bay qua khoảng trống. |
| **`THE FINAL PROMPT`** | **Cả 5 AI cùng lúc:** ChatGPT tạo lệnh → Claude thực thi → Gemini điều phối Agent → DeepSeek tạo vòng lặp → Grok khuếch đại | `1.3s` toàn màn hình gõ dòng lệnh đỏ dài → chuỗi né đỉnh cao kéo dài `7.0s` kết hợp mọi kỹ năng đã học (nhảy vòng số, luồn tường chữ, Parry hồng giữ không trung, né khối mosaic)! |

### 7.3. Điểm Yếu `HUMAN INPUT` & Kết Thúc
- Khi HP Phase 3 xuống `15%` (hoặc sau khi sống sót qua `THE FINAL PROMPT`), thanh máu Boss khóa lại thành `∞` — bắn thường không còn giảm máu nữa!
- Giữa bầu trời đen, một **Bàn Tay Người vẽ tay kiểu hoạt hình cổ điển** thò vào khung hình, đẩy một **con trỏ chuột khổng lồ** lộ ra nút bấm đỏ-hồng phát sáng ở vị trí cao giữa sân đấu: **`STOP GENERATION`**.
- **Nhịp kết liễu tương tác (Climax Mechanic):** The Collective điên cuồng kéo trọng lực đẩy lùi, dựng tường code và xả bão chữ ngăn người chơi chạm vào nút. Sinh viên (hoặc 2 người Co-op thay nhau nhảy bắc cầu Parry qua các ký tự hồng) phải **vượt bão, nhảy tới và bấm/Parry trực tiếp vào nút `STOP GENERATION`**!
- **Khoảnh khắc chiến thắng:** Ngay tiếng *CLICK!* vang lên — **tất cả dừng băng trong `0.5s` (Ultimate Hitstop)** → Agent rơi tắt đèn, vòng lặp vỡ tan, chữ cái rụng xuống, màn hình tắt phụt. Toàn màn hình đen tuyệt đối, chỉ hiện đúng một dòng chữ trắng đơn giản:
  > **`THANK YOU FOR PLAYING.`**

- **Audio & OST:** Phase 1 & 2 là **Medley giao hưởng Big Band điên cuồng** trộn motif nhạc của cả 5 Boss trước (máy chữ + waltz code + synth không trọng lực + accordion cá voi + organ rạp xiếc); sang Phase 3 âm nhạc tối giản lại thành **đồng ca thánh ca điện tử lạnh gáy + nhịp tim trống trầm**, và khi nhấn `STOP GENERATION` toàn bộ âm thanh cắt phăng về **0dB im lặng tuyệt đối**, chỉ còn 1 tiếng *click chuột* sắc gọn!

---

## 8. ĐỘ KHÓ & HỆ THỐNG XẾP HẠNG GPA (DIFFICULTY & RANKING)

| Cấp độ | Tên trong game | Khác biệt lối chơi | Điều kiện mở khóa |
| :--- | :--- | :--- | :--- |
| **Easy** | **`PASS MÔN` (Simple)** | HP Boss `-25%`, tốc độ đạn `-15%`, cắt bớt 1 nhịp chuyển cuối (không mở khóa được Secret Boss). | Có sẵn |
| **Normal** | **`CHẠY DEADLINE` (Regular)** | Đầy đủ 100% Phase, tổ hợp đòn và điểm yếu như tài liệu này. **Độ khó chuẩn để mở khóa `The Collective`.** | Có sẵn |
| **Hard** | **`BẢO VỆ ĐỒ ÁN` (Expert)** | HP Boss `+25%`, tốc độ đạn `+15%`, giảm thời gian Telegraph `-12%`, mở khóa biến thể combo khó hơn (vd: ChatGPT gọi cùng lúc 5 chữ cái, DeepSeek `QUANTIZATION` đổi nhịp nhanh hơn). | Mở sau khi thắng Normal |

### Bảng Chấm Điểm Cuối Trận (GPA Scorecard kiểu *Cuphead*)
Chấm điểm theo **5 tiêu chí** sau mỗi màn `KNOCKOUT!`:
1. **Thời gian hoàn thành** (dưới `2m30s` đạt tối đa).
2. **HP còn lại** (`3/3 HP` không dính đòn nào).
3. **Số lần Parry thành công** (`≥ 3 lần`).
4. **Điểm yếu đặc thù đã phá** (`Weakpoint Broken`: Fact Check / Code Overload / Orchestrator / Stop Condition / Content Moderation).
5. **Độ khó** (`Regular` tối đa **Rank A+**, `Expert` mới đạt được **Rank S — Học Bổng Xuất Sắc**!).
