# [No.2] NGƯỠNG NĂM: CHUYỆN Ở THỊ XÃ YÊN ĐỒI
## Game Design & Narrative Bible

> **Tác giả & Bản quyền:** Copyright © 2026–2027 **trieuwu** (`anhgo5k2@gmail.com`) — **All Rights Reserved** (xem [LICENSE](../../../LICENSE)). Nghiêm cấm sao chép, phân phối lại, chuyển thể hoặc dùng để huấn luyện AI khi chưa được sự đồng ý bằng văn bản.  
> **Tài liệu liên quan:** [OVERVIEW.md](../OVERVIEW.md) (Bản tóm tắt chuẩn) • [dialogue_scenes.md](./dialogue_scenes.md) (Kịch bản thoại mẫu 5 phân cảnh & Flag rẽ nhánh) • [production_godot4.md](./production_godot4.md) (Kiến trúc Godot 4, Color Script, Asset Budget & Phạm vi Demo 28–30 Tết).

---

## 1. Tổng Quan Tác Phẩm (High Concept)

- **Tên tác phẩm:** *Ngưỡng Năm — Chuyện Ở Thị Xã Yên Đồi*
- **Thể loại:** **2.5D Side-Scrolling × Visual Novel / Life-Sim Đa Nhân Vật** *(Story-Driven • Slice-of-Life Hài Bựa • Romance / Quan hệ • Tâm Linh Đô Thị)*
- **Độ tuổi định hướng:** 16+ *(đời thường, khẩu ngữ tự nhiên, tình huống hài bựa, lãng mạn tuổi trẻ, kinh dị tâm lý đô thị nhẹ về đêm)*.
- **Hệ quy chiếu thiết kế:**
  - **Cấu trúc Gameplay (*Summertime Saga* × *Persona 4*):** Bản đồ thị xã + Khung giờ trong ngày (*Sáng – Chiều – Tối – Khuya*) + Lịch trình NPC tự do + Hệ thống Chỉ số / Tiền / Vật phẩm + Tuyến nhân vật (Routes) đan xen khóa/mở lẫn nhau + Minigame đời thường.
  - **Chất thoại & Chuyển tông (*Tiệm Phở Của Anh Hai*):** Ban ngày sinh hoạt trà đá vỉa hè, cà khịa, chạy kèo kiếm tiền, thả thính, né câu hỏi họ hàng; đêm xuống bầu không khí đổi gắt sang rợn gáy với hiện tượng tâm linh đô thị và hệ thống đa kết cục (bao gồm cả Troll Endings).
  - **Trình bày (*Until Then* × *Oxenfree*):** Di chuyển màn hình ngang 2.5D nhẹ trong từng dải phố ngắn, chuyển nhanh địa điểm qua Bản đồ, hội thoại sử dụng Portrait 2D nhiều biểu cảm.

**Logline:**
> Về quê ăn Tết với hai môn đại cương nợ đọng và đúng 150 nghìn trong ví, cậu sinh viên năm ba chỉ định chạy vài kèo kiếm tiền, tán lại cô bạn bán vàng mã và bà chị quán net — cho tới khi phát hiện cả thị xã đang bị **"cơ quan kiểm toán cõi âm" (Tứ Quan Hành Niên)** lập biên bản chuẩn bị khóa sổ đúng đêm Giao thừa.

---

## 2. Định Hướng Giọng Văn & Nhịp Kể (Tone & Writing Direction)

- **Tỉ trọng cảm xúc:** **65% Đời thường – Hài bựa – Romance ↔ 35% Bí ẩn – Tâm linh – Lắng đọng.** Nhịp hài và sinh hoạt đời thường ban ngày là đòn bẩy làm cú chuyển tông tâm linh ban đêm trở nên bất ngờ và rợn hơn.
- **Kể chuyện qua đời tư, không thuyết minh lore:** Toàn bộ sự thật về *Thủ Niên* và *Tứ Quan* được chia nhỏ vào chuyện làm ăn, chuyện nợ nần, chuyện cũ gia đình và tin đồn vỉa hè của từng nhân vật. Người chơi tự xâu chuỗi bằng cách chơi từng Route.
- **Ngôn ngữ thị xã trung du miền Bắc tự nhiên:** Thoại ngắn, có nhịp ngắt, cà khịa vừa tầm, phản ánh đúng tâm lý sinh viên và người dân thị xã dịp cận Tết.
- **Việt hóa hình tượng siêu nhiên:** Các thực thể tâm linh hòa lẫn vào đời sống hiện đại — cựu Phán Quan chạy xe ôm/shipper ca đêm cầm bật lửa Zippo; mảnh linh vật canh cổng hóa thành đứa trẻ lang thang đi cùng con chó cỏ cụt tai; Tứ Quan Hành Niên vận hành như một bộ máy hành chính kiểm toán cứng nhắc.

---

## 3. Thế Giới Quan & Cốt Lõi Tâm Linh (World & Core Lore)

### 3.1. Bối Cảnh: Thị Xã Yên Đồi (28 – 30 Tết [Demo] / 26 Tết – Mùng 5 [Full])
Một thị xã ven đô trung du miền Bắc đang đô thị hóa dở dang: dãy nhà ống, quán trà chanh – bi-a, chợ hoa ven sông Bạc, quán net phố mới nằm chen cạnh **Đình Yên Đồi** cổ trên đỉnh đồi và công trình **Hầm Chui Tỉnh Lộ 68B** xuyên chân đồi bỏ dở sau hai vụ tai nạn kỳ lạ.

### 3.2. Ba Trục Thần Thoại Cốt Lõi
1. **Thủ Niên (Linh Nghê Đá Cụt Tai):**
   - Linh vật canh cổng cổ của Đình Yên Đồi, mỗi đêm Giao thừa (*Lễ Trừ Tịch*) có nhiệm vụ giữ hộ Vía lành của dân làng qua thời khắc chuyển năm.
   - Đời xưa, vào một năm đại hạn dịch bệnh, Thủ Niên phải tạm giữ Vía dân làng ba ngày để vá khe nứt ranh giới, nhưng bị quan lại hiểu nhầm là ác thú đoạt hồn, bị chém làm đôi và bôi xóa tên trong sắc phong.
   - **Đứt gãy hiện đại (1995):** Khi xã sửa đường trước đình, đám thanh niên địa phương (có bố Khoa) được thuê 50 nghìn tiền công khiêng bức **tượng Nghê đá cụt tai** cũ ném vào kho hậu cung để thay bằng đôi sư tử đá trắng ngoại lai.
2. **Mảnh Tán Vía & Hiện Tượng "Lag Vía":**
   - Nửa vỡ mất ký ức của Thủ Niên lang thang trong thị xã, âm thầm rút Vía của những người đang kiệt sức, nợ nần hoặc muốn trốn tránh áp lực để đưa họ vào trạng thái "êm đầu".
   - **Biểu hiện ngoài đời thực (Uncanny Valley):** NPC đang nói chuyện bỗng đứng hình vài giây, lặp đi lặp lại đúng một câu chúc Tết vô hồn như bị lỗi kịch bản, đứng thao tác trước cây ATM tắt điện lúc nửa đêm, hoặc ngồi quán trà chanh nói chuyện với chiếc ghế trống.
3. **Tứ Quan Hành Niên ("Cơ Quan Kiểm Toán Cõi Âm"):**
   - Bốn vị thần được lập ra sau biến cố năm xưa để thay Thủ Niên giữ sổ giao mùa, tương ứng 4 sắc phủ (*Vàng – Xanh lục – Trắng – Đỏ*). Trải qua hàng trăm năm không còn lòng bao dung của vị canh cổng cũ, họ cứng hóa thành bộ máy hành chính soi lỗi máy móc:
     - **Quan Lục Bộ (Vàng — Xuất hiện trong Demo):** Cầm sổ đỏ dày cộp, soi từng lời hứa thất hứa của người dân như cán bộ kiểm toán khó tính.
     - **Quan Trừ Tịch (Trắng — Xuất hiện trong Demo):** Lịch sự nhưng lạnh băng, trực tiếp thi hành lệnh *Niêm Phong* (rút ký ức, đóng băng cả vùng vào trạng thái *Vô Niệm*) vào đêm khuya.
     - **Quan Truy Vấn (Xanh lục — Bản Full Mùng 1–3):** Đeo kính râm ngồi quán nước, hỏi xoáy thẳng vào nỗi tự ti thầm kín.
     - **Quan Định Mệnh (Đỏ — Bản Full Mùng 3 Hóa Vàng):** Đóng chiếc ấn son khổng lồ chốt sổ cả vùng đất.

---

## 4. Hệ Thống Gameplay & Vòng Lặp Cốt Lõi

### 4.1. Vòng Lặp Chơi (Core Loop)
```mermaid
flowchart LR
    T["Khung giờ\n(Sáng / Chiều / Tối / Khuya)"] --> M["Điện thoại Yên Đồi Hub\n(Xem Map & Vị trí NPC)"]
    M --> S["Cảnh ngang 2.5D\n(Đi bộ, Click Hotspot, Nhặt đồ)"]
    S --> D["Hội thoại VN\n(Cà khịa / Thả thính / Minigame / Quest)"]
    D --> R["Cập nhật\nTiền • 3 Stats • Thiện cảm • Flags"]
    R --> N["Chuyển khung giờ kế\n(Khuya: Rủi ro đụng Tứ Quan / Lag Vía)"]
```

### 4.2. Chỉ Số, Tài Nguyên & Giao Diện Trung Tâm
- **3 Chỉ số cá nhân (Stats, thang `0–10`):**
  1. **Mồm Mép (`stat_talk`):** Mở lựa chọn cà khịa, thả thính, mặc cả, né câu hỏi họ hàng và phản biện trước Quan Lục Bộ.
  2. **Lì Đòn (`stat_grit`):** Trụ được khi ngồi nhậu với Bố Hùng, chịu áp lực thức khuya không tụt Vía, giữ tỉnh táo trước đòn tâm lý.
  3. **Tinh Mắt (`stat_eye`):** Phát hiện vật phẩm ẩn trong cảnh 2.5D, soi gian lận ở sới bầu cua, nhận diện NPC đang bị *Lag Vía*.
- **Tiền Tết (`money`):** Khởi đầu `150.000đ`. Kiếm thêm qua phụ quán Khánh, bầu cua, việc vặt cho bố; chi tiêu để mua vật phẩm tặng NPC và mở khóa các nút thắt Route.
- **Điện thoại "Yên Đồi Hub" (Diegetic UI):**
  - *Bản đồ thị xã:* Hiển thị trực quan biểu tượng khuôn mặt NPC đang có mặt tại từng địa điểm trong khung giờ hiện tại.
  - *Sổ Kèo (Quest & Route Tracker):* Theo dõi tiến độ từng nhân vật và các mảnh chứng cứ *Ngưỡng Năm*.
  - *Tin nhắn "Dép Lào":* Nhận tin hóng biến từ Minh Châu, lời rủ rê từ Khánh, tin khịa từ Thảo Linh và tin nhắn lỗi lúc `00:00`.

### 4.3. Danh Sách 6 Địa Điểm (2.5D Side-Scrolling)
| Mã cảnh | Tên địa điểm | Đặc trưng không gian & Vai trò gameplay |
| :--- | :--- | :--- |
| `loc_nha_khoa` | **Nhà Khoa (Sân & Xưởng Điện)** | Điểm ngủ qua khung giờ, bàn nhậu tối với Bố Hùng, lục kho xép, tương tác Minh Châu. |
| `loc_quan_khanh` | **Quán Trà Chanh – Bi-a Khánh Béo** | Trung tâm tin đồn, chạy Minigame *Pha Trà Chanh & Hóng Biến*, mua Trà sữa. |
| `loc_cho_hoa` | **Chợ Hoa Sông Bạc & Tiệm Vàng Mã Bà Lan** | Sới *Bầu Cua Cổng Chợ*, mua Rượu trắng/Kẹo mút, Route Thảo Linh & manh mối Quan Lục Bộ. |
| `loc_quan_net` | **Quán Net "Cyber Đồi" & Kho Đồ Cũ** | Mở từ Chiều đến Khuya, Route Chị Vy, lấy `Chìa Khóa Kho Hậu Cung` & tư liệu Hầm chui 68B. |
| `loc_dinh_yen_doi` | **Cổng Đình Yên Đồi & Hậu Cung** | Gặp Lão Tĩnh & Bé Tý ban ngày; mở Kho Hậu Cung lấy `Tượng Nghê Đá Cụt Tai`; nguy hiểm về khuya. |
| `loc_ham_chui_68b` | **Ngã Ba Hầm Chui Tỉnh Lộ 68B** | Công trình bỏ dở; nơi Anh Trực Shipper ngồi trà đá buổi tối và sân khấu **Phiên Kiểm Toán Giao Thừa** đêm 30. |

### 4.4. Danh Mục Vật Phẩm Cốt Lõi (Canonical Items)
| Mã vật phẩm | Tên hiển thị | Nguồn nhận / Giá | Công dụng mở khóa |
| :--- | :--- | :--- | :--- |
| `item_giay_vang` | Mảnh Giấy Vàng Nhà Khánh | Khánh đưa (Sáng 28) | Đưa Thảo Linh xem để kích hoạt Route điều tra đơn hàng mã. |
| `item_tra_sua` | Trà Sữa Full Topping | Mua tại Quán Khánh (`35.000đ`) | Đút lót cho Minh Châu đổi `Clip Ông Áo Vàng`. |
| `item_clip_ao_vang` | Clip Ông Áo Vàng | Đổi với Minh Châu | Đưa Thảo Linh xác minh danh tính Quan Lục Bộ → nhận `Biên Nhận 100 Bộ Sổ`. |
| `item_ruou_trang` | Rượu Trắng Quê | Mua tại Chợ Hoa (`45.000đ`) | Nhậu với Bố Hùng (mở chuyện năm 1995) hoặc biếu Lão Tĩnh (mở Cổ luật). |
| `item_keo_mut` | Kẹo Mút / Bánh Chưng Góc | Chợ Hoa (`15.000đ`) / Bếp nhà | Dụ Bé Tý & Chó Cục Đá đánh hơi đồ ẩn / báo động Quan Trừ Tịch. |
| `item_chia_khoa` | Chìa Khóa Kho Hậu Cung | Chị Vy cho (Route Vy) hoặc mua đứt (`200.000đ`) | Mở cửa Kho Hậu Cung Đình Yên Đồi. |
| `item_tuong_nghe` | Tượng Nghê Đá Cụt Tai | Lấy trong Kho Hậu Cung | **Chứng cứ #1** cho Phiên Kiểm Toán Giao Thừa. |
| `item_co_luat` | Cuộn Sổ Cổ Luật Sổ Niên | Nhận từ Lão Tĩnh | **Chứng cứ #2** (Điều 4 Cổ Luật Hoãn Án). |
| `item_bien_nhan` | Biên Nhận 100 Bộ Sổ Khóa Hạn | Nhận từ Thảo Linh | **Chứng cứ #3** (Bóc phốt Quan Lục Bộ gian lận tiến độ). |

### 4.5. Bộ Hoạt Động & Minigame
1. **Pha Trà Chanh & Hóng Biến (Minigame độc lập — Quán Khánh):** 45 giây pha đúng order khách (trà, quất, đường, đá, hướng dương) kiếm `80.000đ–120.000đ`/ca, đồng thời bấm nút **"Hóng"** đúng lúc khách buột miệng nói hớ tin đồn trong thị xã.
2. **Bầu Cua Cổng Chợ (Minigame độc lập — Chợ Hoa):** Cược tiền thật trong game. Đạt `Tinh Mắt >= 2` mở nút **"Soi"** phát hiện nhà cái xóc đĩa bịp để đòi lại tiền và tăng uy tín.
3. **Đỡ Đạn Họ Hàng (Cơ chế Dialogue Timer):** Trả lời nhanh trong 5 giây trước loạt câu hỏi ngày Tết của họ hàng bằng 3 chiêu (*Lái chủ đề / Nổ sảng / Hỏi ngược*) để nhận lì xì và tăng `Mồm Mép`.
4. **Soi Vía Bằng Zippo (Hotspot 2.5D ban đêm):** Dùng ánh lửa Zippo của Anh Trực rọi vào các bóng người đứng khựng ngoài phố để phân biệt người thường và người đang bị *Lag Vía*.
5. **Phiên Kiểm Toán Giao Thừa (Evidence Presentation — Đỉnh cao Demo):** Trình đúng các chứng cứ và nhân chứng gom được từ các Route để bẻ gãy lập luận khóa sổ của Quan Lục Bộ và Quan Trừ Tịch.

---

## 5. Hồ Sơ Nhân Vật & Mạng Lưới Route Đan Xen

### 5.1. Dàn Nhân Vật Chính & Phụ
| Nhân vật | Vai trò & Tính cách | Xung đột / Bí mật cá nhân | Tuyến truyện (Route) |
| :--- | :--- | :--- | :--- |
| **Nguyễn Minh Khoa (21t)** | **MC** — SV năm 3 nợ 2 môn, ví 150k, thực tế, mồm mép tùy người chơi chọn. | Muốn yên ổn qua Tết, kiếm tiền trả nợ môn, tiện hàn gắn/tán gái. | Định hình qua lựa chọn thoại & 3 Stats. |
| **Trần Quốc Khánh ("Khánh Béo", 21t)** | **Bạn chí cốt / Chủ quán Trà Chanh.** Mồm loa mép giải, trùm tin đồn thị xã. | Nợ tiền nhập 2 bàn bi-a; 3 đêm liền có khách áo trắng ngồi bàn 5 lúc 1h sáng để lại giấy gọi tên. | **Route Brotherhood:** Phụ quán + xử lý kèo nợ → dẫn thẳng tới cao trào cứu Khánh đêm 30. |
| **Phạm Thảo Linh (21t)** | **Bạn cấp 3 / Oan gia.** Nhà bán tiệm vàng mã lớn nhất chợ; sắc sảo, hay khịa Khoa. | Khách áo vàng bí ẩn đặt đốt 100 bộ *"Yên Đồi Niên Sổ — Khóa Hạn"* bằng tiền 500k lạnh ngắt. | **Route Romance #1:** Thả thính, phụ việc tiệm vàng mã, truy dấu Quan Lục Bộ → lấy `item_bien_nhan`. |
| **Chị Vy (26t)** | **Chủ quán Net "Cyber Đồi" & Tiệm đồ cũ.** Dân Hà Nội dạt về, bất cần, thẳng tính. | Đất cũ nhà chị ngay chân Đồi Đình bị giải tỏa làm Hầm chui 68B; giữ hộp sắt nhặt được từ nền công trình. | **Route Romance #2:** Trông net đêm, tâm sự kèo ăn lẩu ra Tết → lấy `item_chia_khoa` & hồ sơ Hầm chui 68B. |
| **Ông Hùng (54t) & Minh Châu (17t)** | **Bố (thợ sửa điện) & Em gái (chiến thần TikTok).** Gia đình Việt ồn ào, ngoài mắng trong thương. | Bố giấu chuyện năm 1995 nhận 50k khiêng tượng Nghê ném vào kho; Châu vô tình quay dính ông áo vàng không có bóng. | **Route Gia Đình:** Nhậu với bố (`Lì Đòn >= 2`) mở **Chứng cứ #4 (`FLAG_BO_1995`)**; đút trà sữa cho Châu lấy `item_clip_ao_vang`. |
| **Lão Tĩnh (72t)** | **Cụ từ Đình Yên Đồi.** Tính đồng bóng, thích rượu trắng & cờ tướng vỉa hè. | Giả lẩm cẩm để né Tứ Quan soi ký ức; giữ bản ghi cổ luật Sổ Niên. | **Route Mentor:** Mua `item_ruou_trang` & ngồi chém gió → nhận `item_co_luat`. |
| **Anh Trực ("Trực Shipper")** | **Cựu Phán Quan bị giáng chức.** Chạy xe Wave ship hàng ban ngày, trực cửa âm dương ban đêm bằng Zippo & Thẻ Tre nứt. | Bị đày trăm năm vì từng cãi cấp trên vụ chém Thủ Niên; khoái soi quy trình để hành lại Tứ Quan. | **Route Đồng Minh Ngầm:** Cứu Khoa đêm 29 trước cửa quán Net và làm nhân chứng pháp lý đêm 30. |
| **Bé Tý & Chó "Cục Đá"** | **Mảnh ý thức Thủ Niên.** Nhóc con lanh chanh hay ngồi cổng đình xin kẹo cùng con chó cỏ cụt một tai. | Biết mấy ông áo 4 màu sắp đóng băng thị xã nhưng không nhớ hết thân phận gốc. | **Trợ thủ tìm đồ:** Cho ăn `item_keo_mut` để đánh hơi đồ ẩn & phá vòng phấn đêm 30. |

### 5.2. Sơ Đồ Đan Xen Giữa Các Route (Interlocking Dependencies)
```mermaid
flowchart TD
    K["Route Khánh\n(Nhận Mảnh Giấy Vàng + Mua Trà Sữa)"] --> CH["Minh Châu\n(Đổi Trà Sữa -> Clip Ông Áo Vàng)"]
    K --> L["Route Thảo Linh\n(Xem Giấy Vàng + Xem Clip)"]
    CH --> L
    L --> E3["Chứng cứ #3:\nBiên Nhận 100 Bộ Sổ"]
    V["Route Chị Vy\n(Thiện cảm / 200k -> Chìa Khóa Hậu Cung)"] --> D["Kho Hậu Cung Đình Yên Đồi"]
    D --> E1["Chứng cứ #1:\nTượng Nghê Cụt Tai"]
    B["Route Bố Hùng\n(Nhậu + Lì Đòn >= 2)"] --> E4["Chứng cứ #4:\nNhân chứng vụ năm 1995"]
    T["Lão Tĩnh\n(Rượu Trắng Quê)"] --> E2["Chứng cứ #2:\nCuộn Sổ Cổ Luật"]
    E1 & E2 & E3 & E4 --> BOSS["Đêm 30 (23:55)\nPhiên Kiểm Toán Giao Thừa"]
```

---

## 6. Lịch Trình NPC Chuẩn (Demo 3 Ngày: 28 – 29 – 30 Tết)

| Địa điểm | Sáng (08:00) | Chiều (14:00) | Tối (19:00) | Khuya (23:00+) |
| :--- | :--- | :--- | :--- | :--- |
| **Nhà Khoa** | Bố Hùng, Mẹ | Minh Châu, Bố Hùng | **Bàn nhậu Bố Hùng + Châu** | Khoa (Ngủ / Lục kho) |
| **Quán Khánh Béo** | **Khánh** (dọn quán) | **Khánh** (Minigame Pha Trà Chanh) | Khánh + Hội bạn cũ | **Khánh** (dính khách áo trắng) |
| **Chợ Hoa & Tiệm Vàng Mã** | **Thảo Linh**, Sới Bầu Cua | **Thảo Linh**, Khách áo vàng (Ngày 28) | Chợ vắng, NPC *Lag Vía* | Đóng cửa |
| **Quán Net Chị Vy** | Đóng cửa | Chị Vy | **Chị Vy** (quầy thu ngân) | **Chị Vy** (kho đồ cũ — Đêm 29 đụng Quan Trừ Tịch ngoài cửa) |
| **Đình Yên Đồi** | **Lão Tĩnh** (đánh cờ) | **Bé Tý & Chó Cục Đá** | Lão Tĩnh (uống rượu) | **Vùng nguy hiểm** (Quan Trừ Tịch tuần tra) |
| **Ngã Ba Hầm Chui 68B** | Trống | Trống | **Anh Trực Shipper** (trà đá) | **Đêm 30: Phiên Kiểm Toán Giao Thừa** |

---

## 7. Hệ Thống Flag & Đa Kết Cục (Canonical 5 Endings — Bản Demo)

### 7.1. Bảng Flag Trạng Thái Cốt Lõi
- `FLAG_KHANH_NO_TIEN`: Biết Khánh đang nợ tiền bàn bi-a.
- `FLAG_NO_BAU_CUA`: Vay nóng Khánh chơi bầu cua và chưa trả được tiền.
- `FLAG_LINH_FLIRT_01`: Đã mở nhánh tình cảm với Thảo Linh.
- `FLAG_VY_PROMISE`: Đã hứa kèo ăn lẩu ra Tết với Chị Vy (nhận chìa khóa miễn phí).
- `FLAG_CHAU_CLIP`: Đã lấy được `item_clip_ao_vang` từ Minh Châu.
- `FLAG_TRUC_SAVED_NIGHT29`: Đã kích hoạt sự kiện Anh Trực phanh xe Wave cứu Khoa đêm 29.
- **4 Flag Chứng Cứ Phiên Kiểm Toán:** `FLAG_HAS_NGHE` (#1), `FLAG_TINH_CO_LUAT` (#2), `FLAG_LINH_EVIDENCE` (#3), `FLAG_BO_1995` (#4).

### 7.2. Ma Trận 5 Kết Cục (Ending Conditions)
| Mã Ending | Tên kết cục | Điều kiện kích hoạt | Diễn biến kết thúc |
| :--- | :--- | :--- | :--- |
| `END_TRUE_HOAN_AN` | **Hoãn Án Thành Công — Hẹn Mùng Ba Hóa Vàng** *(True Hook)* | Tham dự phiên đêm 30 + sở hữu **≥ 3/4 Flag Chứng Cứ** + trình đúng chứng cứ. | Phản biện thành công Quan Lục Bộ & Quan Trừ Tịch, hoãn án 72 tiếng. Pháo hoa 00:00 nổ rợp trời, mở hậu kết riêng theo nhân vật đạt thiện cảm cao nhất (Linh / Vy / Khánh) và mở đường sang Phần 2 (Mùng 1–Mùng 3). |
| `END_NORMAL_MO_SUONG` | **Chốt Sổ Tạm — Yên Đồi Mờ Sương** *(Normal)* | Tham dự phiên đêm 30 + cứu được Khánh nhưng có **< 3 Flag Chứng Cứ**. | Thị xã thoát án đóng băng toàn diện, nhưng sáng Mùng 1 mọi người quên sạch đêm 30 trừ Khoa và Anh Trực; tượng Nghê biến mất khỏi hậu cung. |
| `END_BAD_0_GIO` | **Thị Xã 0 Giờ** *(Bad)* | Không đến Ngã Ba Hầm Chui đêm 30 hoặc thua trắng trong phiên đối chất. | Sáng Mùng 1 nắng đẹp bất thường; từ bố mẹ tới Khánh và Thảo Linh đều cười tươi lặp đi lặp lại đúng 1 câu chúc Tết với ánh mắt trống rỗng. |
| `END_TROLL_NGU_XUYEN_TET` | **Ngủ Xuyên Giao Thừa** *(Troll #1)* | Bấm `Ngủ` liên tục đủ 12 khung giờ không tương tác các Route. | Mở mắt ra sáng Mùng 6; Quan Lục Bộ dán giấy phạt lên màn hình laptop: *"Đối tượng vô hại tuyệt đối — phạt rớt thêm 1 môn Đại cương."* |
| `END_TROLL_RUA_COC` | **Cháy Túi Cổng Chợ — Rửa Cốc Trừ Nợ** *(Troll #2)* | Chiều 30 Tết có `money <= 0` và `FLAG_NO_BAU_CUA == true`. | Tối 30 bị Khánh xích lại rửa 400 cái cốc trà chanh trừ nợ không kịp ra Đình. Quan Trừ Tịch đi ngang qua thấy thảm quá bèn lắc đầu đi thẳng sang xóm bên. |
