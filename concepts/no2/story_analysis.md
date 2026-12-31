# [No.2] Phân Tích Chuyển Thể Game: *NGƯỠNG NĂM — Mùa Tết Ở Thị Xã Yên Đồi*

> **Đọc cốt truyện gốc:** [story_no2.md](./story_no2.md) • **World Bible:** [world_and_lore_no2.md](./world_and_lore_no2.md)  
> **Mục đích tài liệu:** Đánh giá khả năng chuyển thể `no2` thành game cốt truyện trên **Godot 4** (cùng khung phân tích với [no1/story_analysis.md](../no1/story_analysis.md) để team 7 người dễ đặt `no1` và `no2` lên bàn cân so sánh trực diện).

---

## 1. Đánh Giá Tổng Quan Tiềm Năng Chuyển Thể Game

| Hạng mục | Đánh giá | Phân tích thẳng thắn cho Team 7 Người |
| :--- | :---: | :--- |
| **Bản sắc & Độ chống AI Slop** | ⭐⭐⭐⭐⭐ | **Cực mạnh:** Thị xã ven đô trung du ngày Tết (nhà ống, dây đèn nháy, chiếu gói bánh chưng, đình làng, hầm chui bỏ dở) là thứ **AI không thể nào giả lập có hồn**. |
| **Cấu trúc Gameplay tự nhiên (Calendar Loop)** | ⭐⭐⭐⭐⭐ | **Độc đáo kiểu *Persona* thu gọn / *Oxenfree* / *Night in the Woods*:** Trục thời gian **10 ngày Tết (đếm ngược đến Hóa Vàng Mùng 3)** tạo sẵn cấu trúc *Ban ngày sinh hoạt Tết & điều tra ↔ Ban đêm/Ranh giới đối đầu siêu nhiên* cực kỳ cuốn! |
| **Độ đồng cảm đại chúng (Relatability)** | ⭐⭐⭐⭐⭐ | Cao hơn `no1` với số đông người chơi Việt Nam và châu Á: ai cũng từng về quê ăn Tết, dọn nhà, nghe hỏi lương, trông nồi bánh chưng và lướt điện thoại đến đờ người. |
| **Chi phí Asset 3D/2.5D cho 3 Art** | ⭐⭐⭐ | **Lưu ý rủi ro Scope:** `no2` có khá nhiều bối cảnh (Phố mới, Nhà Khoa, Chợ hoa, Đình Yên Đồi, Hầm chui 14B, Quán trà chanh) và dàn nhân vật tương đối đông → cần tối ưu theo kiểu **Diorama / Khu phố nhỏ kết nối** hoặc cắt lát Vertical Slice nếu làm bản ngắn. |
| **Độ dễ bẻ lái theo Theme Game Jam** | ⭐⭐⭐⭐ | Rất linh hoạt với các theme liên quan tới *Thời gian, Ranh giới, Ký ức, Kết nối, Màn hình/Ảo ảnh, Lời hứa, Phán xét, Chu kỳ*. |

---

## 2. Thể Loại Game Phù Hợp Nhất Cho `no2`

So với `no1` (thiên về *Biopunk Action / Survival* lạnh lẽo đơn độc), `no2` có nhịp sinh hoạt cộng đồng và điều tra đối chất rõ nét hơn → **2 thể loại tối ưu nhất:**

1. **Phương án A (Đỉnh nhất cho Full Indie): 2.5D / Isometric Narrative Mystery-RPG với Chu Kỳ Ngày–Đêm *(Cảm hứng: Persona 4 × Night in the Woods × SIGNALIS × Until Then)***
   - **Ban ngày (Thế giới Đời thường):** Đi lại trong thị xã Yên Đồi thu nhỏ, thực hiện các mini-activity Tết xúc giác (lau ban thờ, gập lá dong, chọn câu trả lời khi chúc Tết họ hàng, đọc tin nhắn của Thảo Linh, dò tìm manh mối ở đình/chợ).
   - **Ban đêm / Dưới Hầm chui 14B (Thế giới Ranh giới):** Chuyển tông màu & không khí đột ngột — né tránh/sinh tồn trước Bóng Trùng Niên, sử dụng **Đèn Dầu của Trực Cửa** chiếu phá ảo ảnh, và đấu trí **Phiên Đối Chất Sổ Niên** (giống *Ace Attorney* kết hợp né đòn tâm lý!).
2. **Phương án B (Tối ưu cho Demo / Vertical Slice trên Godot 4): Side-Scrolling 2.5D Cinematic Adventure *(Cảm hứng: Until Then × Oxenfree × INSIDE)***
   - Đi ngang qua các lát cắt phố thị xã, dốc Đồi Đình và lòng Hầm chui 14B; thoại nổi tự nhiên không cắt mạch đi bộ (kiểu *Oxenfree*), kết hợp tương tác gần (mở điện thoại trong game, soi tờ giấy dó, giữ nhịp châm lửa nồi bánh chưng). **Rất nhẹ cho 3 Art vì chỉ cần dựng mặt cắt ngang đẹp như tranh!**

---

## 3. 7 Cơ Chế Tương Tác "Đo Ni Đóng Giày" Từ Cốt Truyện `no2`

1. **Cơ chế "Điện Thoại & Màn Hình Đen" (Diegetic Smartphone Mechanic):**
   - Người chơi có thể mở điện thoại của Khoa bất cứ lúc nào (xem tin nhắn Thảo Linh, xem giờ, ghi chú manh mối).
   - **Cú twist lối chơi:** Nếu người chơi đứng yên không làm gì hoặc lướt feed trong điện thoại quá lâu, **màn hình game ngoài đời thực bắt đầu xám dần, âm thanh gia đình nhỏ đi**, thanh **Vía** của Khoa tụt xuống! Ngược lại, **tắt máy và chủ động nói chuyện thật** với bố mẹ/Khánh giúp hồi phục Vía và mở khóa manh mối ẩn.
2. **Tầm Nhìn Soi Vía (Black-Screen Detection):**
   - Khi đi qua chợ hoa sông Bạc hoặc nhà họ hàng Mùng 1, người chơi quan sát ánh sáng phản chiếu trên mặt NPC: người bình thường có ánh đèn ấm/biểu cảm mắt, còn người đang bị rút Vía có **màn hình điện thoại tắt đen kịt nhưng ngón tay vẫn vuốt** — cho phép nhận diện vùng nhiễm *Mảnh Tán Vía* mà không cần minimap chấm đỏ.
3. **Các Micro-Interactions Ngày Tết Mang Tính Xúc Giác (Tactile Tết Mini-Moments):**
   - Không làm thành minigame arcade vô hồn — làm thành **khoảnh khắc chạm tay giàu kể chuyện**:
     - Lau lớp bụi trên hoành phi & kéo hộp thiếc kẹt trong kho → chạm tay lật từng trang giấy dó gạch mực đỏ.
     - Gấp lá dong / buộc lạt gói bánh chưng cùng mẹ (đan xen thoại gia đình rất đời).
     - Canh lửa nồi bánh chưng đêm 29 cùng Khánh (nhịp châm củi chậm rãi để mở cuộc tâm sự sâu nhất trước khi biến cố ập tới).
4. **Hệ Thống Đối Thoại Đa Tầng Khi Chúc Tết Họ Hàng (Social Navigation):**
   - Mùng 1 ngồi bàn trà nhà bác Cả: vừa chọn cách đáp lại mấy câu hỏi kinh điển ngày Tết, vừa phải chọn đúng thời điểm **hỏi xoáy sang chuyện cũ của Đình Yên Đồi** mà không làm bố nghi ngờ hay cắt ngang cuộc trò chuyện.
5. **Cơ Chế "Ánh Đèn Dầu vs. Gương Truy Vấn" (Hầm Chui 14B — Action & Stealth):**
   - Trong không gian ngầm, Khoa không có kiếm/súng phép. Cậu phối hợp với **ngọn đèn dầu linh khí** (giới hạn tầm sáng & nhiên liệu) để xua *Bóng Trùng Niên*, đồng thời bấm giữ/chọn lời đáp giữ vững tâm lý khi *Quan Truy Vấn* chiếu gương đồng moi nỗi tự ti (nếu nao núng, thao tác điều khiển bị đảo/chậm lại).
6. **Phiên Đối Chất Sổ Niên (Evidence-Based Climax — Mùng 3 Hóa Vàng):**
   - Trận "Boss cuối" không phải đánh hết thanh máu của 4 vị thần, mà là **một cuộc đối chất sống còn giữa bão sương đen**:
     - *Pha 1:* Chạy né & dẫn đường cùng bố đặt **Tượng Nghê cụt tai** vào rìa vòng tròn.
     - *Pha 2:* Chọn đúng những mảnh ký ức thật để **đánh thức Khánh** khỏi tiếng thì thầm ru ngủ.
     - *Pha 3:* Trình đúng **Thần Tích lụa vàng + Cổ luật Sổ Niên** để bác bỏ lập luận của *Quan Lục Bộ* và *Quan Trừ Tịch*.
7. **Hệ Thống "Lời Hứa Đầu Năm" (Ending Reflection):**
   - Những lựa chọn ứng xử của người chơi với bố, mẹ, Minh Châu, Khánh và Thảo Linh suốt 26 Tết → Mùng 3 sẽ quyết định sắc thái của 3 lời hứa đầu năm ngày Mùng 5 và các phân cảnh hậu kết.

---

## 4. Vibe, Phong Cách Thị Giác, Bảng Màu & Âm Thanh

### 4.1. Định vị Vibe: *"Ấm Lạnh Đan Xen — Tết Đương Đại & Dân Gian Huyền Ảo"*
- Khác với vẻ lạnh khốc liệt toàn tập của `no1`, sức hút thị giác của `no2` nằm ở **cú va chạm cực đẹp giữa 3 lớp thẩm mỹ Việt Nam**:
  1. **Ấm áp đời thường:** Đèn dây nháy, màu hồng đào phai, xanh lá dong, ánh lửa bếp củi bập bùng, mâm cơm Tết, khói hương trầm.
  2. **Lạnh lẽo công nghệ hiện đại:** Ánh sáng **Xanh Cyan màn hình điện thoại** hắt lên khuôn mặt vô cảm giữa đám đông tối, bê tông ẩm mốc của công trình Hầm chui 14B bỏ dở.
  3. **Uy nghiêm huyền ảo dân gian:** 4 sắc màu chuẩn Tứ Phủ (**Đỏ – Vàng – Trắng – Xanh lục** của Tứ Quan Hành Niên), nét đá xanh rêu phong của con Nghê cụt tai, giấy dó mực tàu và dấu son đỏ.

### 4.2. Phong Cách Thị Giác Đề Xuất Trên Godot 4 (Liên Kết [File 01](../../docs/01_visual_styles_and_anti_ai_slop.md))
- **Ứng viên #1 (Cực hợp `no2`): 2.5D Diorama / Mixed-Media hoặc 3D Pixel Art Ấm Áp *(kiểu Until Then × A Short Hike × Oxenfree)***
  - Môi trường 3D low-poly có ánh sáng động cực đẹp (đèn đường vàng, ánh lửa bếp đỏ, ánh màn hình xanh lạnh đổ bóng thật lên mặt nhân vật) kết hợp texture pixel vẽ tay có vân gỗ, ngói rêu, tường vôi loang ẩm đặc trưng miền Bắc.
- **Ứng viên #2: Stylized Cel-Shaded / Tranh Khắc Gỗ – Mực Tàu Hiện Đại:**
  - Ban ngày màu nhẹ kiểu tranh minh họa truyện tranh Việt hiện đại; bước vào Hầm chui 14B shader tự động chuyển sang **tương phản mực đen gắt + 4 màu phủ rực** như tranh dân gian Đông Hồ / Hàng Trống phiên bản siêu thực!

### 4.3. Color Script Theo Nhịp Tết
| Không gian / Giai đoạn | Bảng màu chủ đạo (HEX đề xuất) | Cảm xúc thị giác |
| :--- | :--- | :--- |
| **Chuyến xe 26 Tết & Người mất Vía** | `#121820` (Tối xanh) • **`#38BDF8` (Ánh sáng xanh màn hình lạnh)** • `#64748B` (Xám sương) | Tê liệt, cô độc giữa đám đông. |
| **Gia đình, Dọn nhà & Gói bánh (27–29 Tết)** | `#F59E0B` (Ánh lửa / Đèn vàng ấm) • `#2D6A4F` (Xanh lá dong) • `#F472B6` (Đào phai) • `#78350F` (Gỗ cũ) | Ấm áp, gần gũi, giàu hơi người. |
| **Đình Yên Đồi & Chứng vật cổ** | `#2B3A35` (Rêu đá xanh) • `#D4A373` (Giấy dó cũ) • **`#B91C1C` (Mực đỏ gạch xóa / Dấu son)** | Cổ kính, bí ẩn, u uất. |
| **Hầm chui 14B — Đêm Giao Thừa & Mùng 3** | `#0B0F14` (Bê tông đen) • `#0F766E` (Sương Trùng Niên đen-xanh) + **4 sắc Tứ Quan:** `#DC2626` (Đỏ) • `#EAB308` (Vàng) • `#F8FAFC` (Trắng) • `#16A34A` (Xanh lục) | Choáng ngợp, uy nghiêm, đối đầu đa phe. |
| **Hồi sinh Nghê đá & Nắng Mùng 4–5** | `#FDE68A` (Nắng tháng Giêng) • `#FB923C` (Hơi ấm bếp lửa) • `#E0F2FE` (Trời xuân trong) | Giải tỏa, nhẹ nhõm, khởi đầu mới. |

### 4.4. Thiết Kế Âm Thanh (Audio Direction)
- **Âm thanh đời thường gây "nổi da gà" vì quá quen:** Tiếng chổi quét sân, tiếng nước nồi bánh chưng sôi lục bục, tiếng pháo hoa nổ xa từ quảng trường, tiếng loa nhạc xuân rè rè ngoài phố, tiếng *ting-ting* thông báo điện thoại lặp lại vô hồn.
- **Thủ thuật âm thanh ranh giới:** Khi bước qua miệng Hầm chui 14B đúng 00:00, **cắt phăng toàn bộ tiếng pháo hoa về 0dB im lặng tuyệt đối**, chỉ còn tiếng nước nhỏ giọt, tiếng thì thầm như đoạn clip mạng bị tua chậm, và tiếng phách/trống chầu văn trầm vang lên mỗi khi Tứ Quan Hành Niên xuất hiện!

---

## 5. So Sánh Trực Diện `no1` vs. `no2` Cho Team 7 Người Chọn Lựa

| Tiêu chí | **`no1` — Neo-Thăng Long 2822** | **`no2` — Ngưỡng Năm (Thị Xã Yên Đồi)** |
| :--- | :--- | :--- |
| **Thể loại & Tone** | Biopunk / Cyberpunk bi tráng, tăm tối, cô độc, hành động–sinh tồn nặng đô. | Urban Fantasy / Vietnamese Folklore Tết hiện đại, ấm áp xen bí ẩn & hành động 50/50. |
| **Bản sắc Việt** | Việt hóa Sci-Fi tương lai (*Neo-Thăng Long, Viện Di Truyền Việt, Trường Sa*). | Việt Nam đương đại + Dân gian cực gần gũi (*Tết, Bánh chưng, Đình làng, Con Nghê, Trừ Tịch*). |
| **Nhân vật chính** | Lyra — sát thủ nhân bản phi nhân tính, cơ thể tan vỡ dần. | Khoa — sinh viên bình thường về quê ăn Tết, gần gũi với mọi người chơi. |
| **Điểm sáng Gameplay** | *Đau vs. Psychedelis*, chui bụng Sát, Boss puzzle Sát Thánh, đoạn bò cuối *Lõi Lạnh*. | *Lịch ngày Tết*, cơ chế *Điện thoại/Màn hình đen vs. Vía*, gói bánh/chúc Tết điều tra, *Phiên Đối Chất Mùng 3*. |
| **Sức hút thị trường & Viral** | Cực chất với fan *SIGNALIS / Cyberpunk / BLAME!*, CV Tech Art & Boss Design đỉnh cao. | **Dễ viral mạnh ở Việt Nam & cộng đồng indie toàn cầu** (đặc biệt nếu ra mắt demo dịp cận Tết!), cực hợp xu hướng *Until Then / Persona / Mouthwashing*. |
| **Khả thi nếu cắt làm Demo / Jam 60h** | Cắt 1 lát dọc **Vườn Địa Đàng + Sát Thánh** (ít NPC, tập trung 1 bãi hoa + 1 boss lớn). | Cắt 1 lát dọc **Đêm 29–30 Tết** (Ngồi trông nồi bánh chưng với Khánh → Khánh mất tích → Đối chất đầu tiên ở Hầm chui 14B). |
