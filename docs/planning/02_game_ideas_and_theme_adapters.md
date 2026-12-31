# 02. Kho Game Idea Tổng Thể & Chiến Lược Bẻ Lái Theo Theme BTC

> **Lưu ý quan trọng:** Toàn bộ tài liệu này là **Menu các Optional Choices** để cả team 7 người cùng bàn và quyết định — không áp đặt cứng.
> - **Hướng ưu tiên đang được cân nhắc:** **Story-Rich / Narrative Craft** (cốt truyện sâu sắc, nhân vật & worldbuilding thủ công — vũ khí cực mạnh chống AI Slop).
> - **Về thời lượng trải nghiệm:** Kiểu mini-experience gói gọn 5–10 phút chỉ là **optional (và không được recommend trong thị trường AI Slop hiện nay)** vì dễ bị mỏng và chìm nếu thiếu chiều sâu nội dung/cảm xúc.

---

## 1. 9 Game Archetype / Option Định Hướng (Team Tự Chọn)

### Option 0 (Ưu tiên thảo luận): Story-Rich / Narrative Craft *(Cảm hứng: Mouthwashing × Signalis × Inscryption × Night in the Woods × Slay the Princess)*
- **Bản chất:** Đặt **câu chuyện, xung đột tâm lý, giọng văn có cá tính con người và Environmental Storytelling** làm linh hồn — kết hợp với 1–2 cơ chế tương tác giàu tính ẩn dụ (soi vật chứng, đối thoại rẽ nhánh có hệ quả, thay đổi góc nhìn/ký ức, giải đố gắn chặt vào cốt truyện).
- **Tại sao cực mạnh để chống AI Slop & ăn điểm CV Senior:**
  - AI viết thoại và cấu trúc cảm xúc cực kỳ sáo rỗng và dễ đoán; một kịch bản có **subtext, nhịp nghỉ (pacing), ánh sáng/âm thanh đồng bộ cảm xúc** sẽ tạo ra cú đánh trực diện vào người chơi.
  - **Tận dụng hoàn hảo 7 người trong 60h:** Trong khi Dev dựng hệ thống Dialogue/State/Cutscene Camera (`Dialogue Manager` / `Dialogic 2` + `Phantom Camera`) và tương tác môi trường, 3 Artist có thể tập trung toàn lực vào **nhân vật biểu cảm, đạo cụ kể chuyện, ánh sáng điện ảnh & Key Art**.
  - **Định dạng linh hoạt:** Có thể làm trọn 1 câu chuyện sâu sắc (15–30+ phút chơi hoặc nhiều nhánh kết thúc / Replayable branching) hoặc 1 **Chương 1 / Vertical Slice đủ chiều sâu** để phát triển tiếp sau jam!

### Archetype 1: Kinetic 3D Arena / Bullet-Heaven Có Chiều Sâu Địa Hình *(Cảm hứng: Megabonk × Risk of Rain × Ultrakill)*
- **Core Verb:** Chạy – Nhảy – Lướt – Đập xuống (Slam) trên địa hình 3D nhiều tầng trong khi vũ khí/kỹ năng tự động hoặc bán tự động tạo combo dây chuyền.
- **Cú Twist để vượt tầm game jam thường:** Thay vì chỉ bắn quái vòng tròn, gắn thêm **1 cơ chế tương tác vật lý với đám đông hoặc đấu trường** — ví dụ:
  - *Bowling/Knockback Physics:* Hất văng kẻ địch nhỏ đâm vào kẻ địch lớn như bi-a.
  - *Địa hình sống / sụp đổ:* Đấu trường thay đổi hình dạng theo từng wave (tầng sập, trọng lực đảo, vùng an toàn di chuyển).
  - *Hy sinh để mạnh hơn:* Mỗi lần nâng cấp phải "đánh đổi" 1 thứ (tốc độ, tầm nhìn, kích thước sân).
- **Tại sao hợp team 7 người:**
  - *Dev Flex (CV):* Xử lý **500–2,000 thực thể 3D mượt mà** (`MultiMeshInstance3D` + spatial hashing / Jolt Physics), hệ thống Upgrade/Synergy Data-driven (`Resource` trong Godot), game feel (hitstop, screen shake, knockback).
  - *Art Flex (CV):* 3D Low-Poly / 3D-Pixel readability đỉnh cao, thiết kế 4–5 loại kẻ địch khác biệt hoàn toàn về silhouette & màu, VFX bùng nổ rõ ràng không rối mắt.
- **Khả năng bẻ theo Theme:** Hợp với hầu hết các theme mang tính *Tăng trưởng, Hỗn loạn, Kết nối, Chu kỳ, Áp lực, Sóng, Bóng tối, Quá tải...*

---

### Archetype 2: Single-Room Tactile Toy / Bàn Cơ Khí Căng Thẳng *(Cảm hứng: Buckshot Roulette × Inscryption × Papers, Please 3D)*
- **Core Verb:** Ngồi trước 1 cái bàn / 1 bảng điều khiển / 1 căn phòng chật hẹp — dùng chuột/tay tương tác trực tiếp với vật thể vật lý (kéo cần gạt, nạp đạn, soi kính lúp, đóng dấu, nối dây, xoay nút vặn) để đấu trí hoặc xử lý tình huống leo thang.
- **Cú Twist:** **100% Diegetic UI** (không có thanh máu hay menu truyền thống; máu là đèn bóng chân không trên bàn, điểm là đồng xu vật lý, luật chơi là tờ giấy nhàu nhĩ có thể cầm lên xem!). Cuối game có 1 cú đảo luật (Meta Twist).
- **Tại sao hợp team 7 người:**
  - *Art Flex (CV) CỰC KHỦNG:* Vì toàn bộ game chỉ diễn ra trong **1 không gian duy nhất**, 3 Artist có thể trau chuốt căn phòng, ánh sáng, vật liệu và nhân vật đối diện đạt chất lượng **như trailer game AAA indie**!
  - *Dev Flex (CV):* Hệ thống tương tác vật thể 3D siêu mượt (raycast drag/rotate/snap, spring physics cho tay/đồ vật), State Machine cho nhịp độ đối thoại/đấu trí, hệ thống camera focus chuyển cảnh mượt (Phantom Camera).
- **Khả năng bẻ theo Theme:** **Đa năng số 1!** Gần như **100% mọi theme** (từ *Bí mật, Lời nói dối, Sửa chữa, Nhịp tim, Giấc mơ, Tín hiệu...*) đều có thể đóng gói thành 1 cỗ máy/1 cuộc đối đầu trên bàn.

---

### Archetype 3: Micro Diorama Island + 1 Công Cụ Di Chuyển/Tương Tác Đỉnh Cao *(Cảm hứng: A Short Hike × Sable × Chibi-Robo)*
- **Core Verb:** Khám phá 1 hòn đảo / khu phố / tòa tháp thu nhỏ (chơi hết trong 7–10 phút) với **1 công cụ di chuyển hoặc biến đổi môi trường cực sướng tay** (vd: dù lượn + móc kéo, ván trượt phản lực, súng phun sơn đổi tính chất bề mặt, chiếc kính nhìn xuyên 2 chiều không gian).
- **Cú Twist:** Không có bản đồ chỉ đường hay mũi tên nhiệm vụ! Toàn bộ dẫn dắt dựa vào **Level Design & Landmarks** (đỉnh tháp cao nhất, cột khói, ánh đèn, âm thanh xa gần) — tinh hoa thiết kế của Senior Game Designer.
- **Tại sao hợp team 7 người:**
  - *Art Flex (CV):* Xây dựng 1 tiểu cảnh 3D Pixel / Cel-Shaded đẹp như tranh, có chu kỳ chuyển ánh sáng/thời tiết khi người chơi tiến gần cao trào.
  - *Dev Flex (CV):* Movement controller mượt như lụa (coyote time, momentum preservation, IK chân bám địa hình mới của Godot 4.6+), procedural foliage/wind shader.
- **Khả năng bẻ theo Theme:** Cực hợp các theme *Hành trình, Ký ức, Kết nối, Mở khóa, Gió, Ánh sáng, Dấu vết, Mất mát...*

---

### Archetype 4: Perspective / Stencil / Lighting-as-Mechanic Puzzle-Action *(Cảm hứng: Viewfinder × Superliminal × Echochrome)*
- **Core Verb:** Dùng **ánh sáng, bóng đổ, góc nhìn camera hoặc Stencil Portal** để biến đổi trực tiếp vật lý của màn chơi (vd: vật nằm trong bóng tối biến thành vật rắn; chụp ảnh 2D dán lên không gian 3D thành cầu; xoay nguồn sáng để tạo đường đi).
- **Cú Twist:** Thiết kế đúng **5–6 phòng/màn ngắn** theo cấu trúc chuẩn *Portal*: Màn 1 dạy luật không cần chữ → Màn 2–3 kết hợp biến thể → Màn 4 "Aha! moment" bẻ ngược kỳ vọng → Màn 5 Climax.
- **Tại sao hợp team 7 người:**
  - *Dev & Tech Art Flex (CV) ĐỈNH CAO:* Tận dụng trực tiếp **Stencil Buffer (Godot 4.5+), SubViewport Projection, Custom Compositor Shader** hoặc **Real-time Shadow/CSG Geometry**. Đây là thứ khiến Recruiter Senior dừng lại đọc code ngay lập tức!
  - *Art Flex (CV):* Môi trường tối giản kiểu kiến trúc siêu thực (Monument Valley / Manifold Garden / Sable) — ít mesh nhưng bố cục hình học và ánh sáng đẹp mê hồn.
- **Rủi ro cần kiểm soát:** Phải test prototype kỹ thuật từ **Tuần 1–2** nếu định theo hướng này, tránh đến lúc jam mới phát hiện bug collision.

---

### Archetype 5: Chaotic Physics Job / Co-op-Style Solo Simulator *(Cảm hứng: Lethal Company × Overcooked × Moving Out × Human Fall Flat)*
- **Core Verb:** Thực hiện một công việc tưởng chừng đơn giản (giao hàng, sửa tàu vũ trụ đang rò rỉ, điều khiển 1 con mech hỏng từng bộ phận, dọn dẹp quái vật) bằng **cơ chế vật lý hơi "quậy" và có quán tính thật**, dưới áp lực sự cố leo thang liên tục.
- **Cú Twist:** Dùng **Physics Jolt + Procedural Ragdoll/Spring Joint** để tạo ra những khoảnh khắc hài hước bất ngờ (emergent comedy) mà không cần viết kịch bản dài — cực kỳ dễ viral khi quay clip ngắn (GIF/TikTok/YouTube Shorts).
- **Tại sao hợp team 7 người:**
  - *Dev Flex (CV):* Active physics joints, grab/throw/balance mechanics, event director điều phối sự cố theo nhịp độ (AI Director).
  - *Art Flex (CV):* Prop thiết kế cực duyên, animation biểu cảm hài hước, hiệu ứng vỡ/cháy/khói/nước sống động.

---

### Archetype 6: Audio-Reactive / Rhythm-Tactile 3D *(Cảm hứng: Hi-Fi Rush mini × Crypt of the NecroDancer × Sayonara Wild Hearts)*
- **Core Verb:** Mọi hành động (nhảy, né, chém, bấm công tắc) đồng bộ theo nhịp beat; đồng thời **toàn bộ môi trường 3D, ánh sáng, shader nhún nhảy theo âm nhạc**.
- **Cú Twist:** Kết hợp **Foley thủ công** (team tự thu tiếng gõ cốc, vỗ tay, búng ngón, kéo khóa tại phòng jam) làm nhạc nền & SFX. Khi người chơi đánh đúng nhịp, từng lớp nhạc cụ/âm thanh mở thêm (Dynamic Layered Music).
- **Tại sao hợp team 7 người:**
  - *Dev Flex (CV):* Audio clock synchronization chuẩn không bị drift (dùng `AudioServer.get_time_since_last_mix()`), FFT audio spectrum lái shader môi trường theo thời gian thực.
  - *Art Flex (CV):* Shader & animation phản ứng trực tiếp với nhịp beat (pulsing outlines, color shift, squash-stretch đồng bộ).

---

### Archetype 7: 10-Minute Risk-Reward Extraction Loop *(Cảm hứng: Dredge × Dome Keeper × Deep Rock mini)*
- **Core Verb:** Chu kỳ 2 pha nén trong 10 phút: **Pha 1 (Lao vào vùng nguy hiểm)** khai thác/thu thập càng sâu càng giàu nhưng càng nguy hiểm (hết oxy/hết sáng/quái thức giấc) → **Pha 2 (Quay về căn cứ)** nâng cấp nhanh trong 15 giây trước khi cơn bão/đợt tấn công ập tới → Đủ điều kiện thì kích hoạt Ending!
- **Cú Twist:** Tài nguyên mang về chiếm **trọng lượng/không gian thật** (ảnh hưởng tốc độ di chuyển hoặc phải xếp hình như *Dredge/Backpack Battles*) — ép người chơi đưa ra quyết định tham lam hay an toàn từng giây.
- **Tại sao hợp team 7 người:** Dễ chia việc rạch ròi giữa 4 Dev (Movement/Harvesting, Inventory/Upgrade, Hazard/AI, Base/Loop) và 3 Art (Safe Base, Danger Zone, Hero/Creatures).

---

### Archetype 8: Meta-Rule Breaker / "Đập Vỡ Giao Diện" *(Cảm hứng: Pony Island × Baba Is You × Inscryption)*
- **Core Verb:** Game mở đầu như 1 thể loại rất bình thường (vd: 1 game platformer/arcade nhỏ), nhưng sau 2 phút người chơi phát hiện mình có thể **cầm, kéo, cắt hoặc viết lại chính UI, thanh máu, nút bấm hoặc cửa sổ game** để giải quyết màn chơi!
- **Tại sao hợp team 7 người:** Ghi điểm tuyệt đối về **Creativity & Innovation** tại Game Jam — cực hợp với tinh thần "con người thông minh lắt léo hơn AI".

---

## 2. Công Thức "Theme Twist" Cho 60 Phút Đầu Ngày 24/01

Khi BTC vừa chiếu Theme lên màn hình, tuyệt đối **không chốt ý tưởng đầu tiên**. Áp dụng quy trình **4 bước trong 60 phút**:

1. **Bước 1 — Xả rác Cliché (10 phút):** Viết nhanh **5 ý tưởng đầu tiên hiện ra trong đầu** → **Gạch bỏ cả 5!** (Đó là thứ 80% đội khác và AI sẽ làm).
2. **Bước 2 — Đảo nghĩa Theme (15 phút):** Xét Theme ở 3 tầng nghĩa:
   - *Nghĩa đen vật lý* (vd: Theme "Echo" → sóng âm dội tường nhìn thấy được bằng shader).
   - *Nghĩa cơ chế (Systemic)* (vd: hành động 5 giây trước của bạn tạo ra một "cái bóng" lặp lại chính xác y hệt).
   - *Nghĩa ẩn dụ / cảm xúc* (vd: món đồ cũ vang vọng ký ức của chủ nhân trên 1 chiếc bàn).
3. **Bước 3 — Ghép vào Top 2 Archetype phù hợp nhất (20 phút):**
   - Thử ghép Theme đã đảo nghĩa với 2 Archetype từ danh sách trên (chọn loại hợp nhất với Style Art đã khóa ở Tuần 1!).
   - Đặt câu hỏi sinh tử:
     - *Người chơi bấm gì trong 10 giây đầu tiên? (Core Verb)*
     - *Có ảnh chụp màn hình nào nhìn phát biết ngay game gì không? (Screenshot Hook)*
     - *Có hoàn thành được Vertical Slice 60 giây trước 24h00 Ngày 1 không? (Scope Check)*
4. **Bước 4 — Chốt 1-Page GDD & Asset Budget (15 phút):**
   - Nếu sau 10 phút tranh luận không ngã ngũ → **Creative Tie-breaker chốt ngay**, không kéo dài sang giờ thứ 3!

---

## 3. Tiêu Chuẩn "Screenshot Hook" Để Ăn Điểm CV & Giám Khảo

Trước khi code dòng đầu tiên của game thật ngày 24/01, hãy vẽ nháp trên giấy **1 khung hình duy nhất (Mockup Screenshot)** đáp ứng đủ 4 tiêu chí:
1. **Nhìn không cần chữ** vẫn đoán được 70% cách chơi (ai là nhân vật, đâu là mục tiêu, đâu là mối nguy).
2. **Tương phản Silhouette rõ ràng:** Nền (low contrast/muted) tách hẳn khỏi Nhân vật & Vật tương tác (high contrast/accent color).
3. **Có ít nhất 1 dấu ấn thị giác "không giống ai"** (custom shader, góc nhìn lạ, diegetic UI, hoặc chất liệu thủ công rõ rệt).
4. **Cắt thành GIF 5 giây** người xem muốn bấm chơi ngay lập tức.
