# [No.2] NGƯỠNG NĂM: KỊCH BẢN THOẠI MẪU & PHÂN CẢNH THỰC CHIẾN

> **Tác giả & Bản quyền:** Copyright © 2026–2027 **trieuwu** (`anhgo5k2@gmail.com`) — **All Rights Reserved** (xem [LICENSE](../../../LICENSE)). Nghiêm cấm sao chép, phân phối lại, chuyển thể hoặc dùng để huấn luyện AI khi chưa được sự đồng ý bằng văn bản.  
> **Tài liệu liên quan:** [OVERVIEW.md](../OVERVIEW.md) (Bản tóm tắt chuẩn) • [design_bible.md](./design_bible.md) (Game Design & Narrative Bible) • [production_godot4.md](./production_godot4.md) (Kế hoạch sản xuất Godot 4).  
> **Mục tiêu tài liệu:** Cung cấp 5 phân cảnh mẫu hoàn chỉnh (đồng bộ 100% tên vật phẩm, chỉ số và Flag với `concept_no2.md`), sẵn sàng chuyển thẳng thành file `.dialogue` trong **Godot Dialogue Manager**.

---

## Quy Ước Kịch Bản
- `[CẢNH 2.5D]` = Hành động nhân vật trong không gian ngang 2.5D, camera, ánh sáng, SFX.
- `(Portrait: ...)` = Biểu cảm Sprite 2D hiển thị trên khung thoại VN.
- `-> [LỰA CHỌN]` = Nhánh người chơi chọn, kèm điều kiện (`stat_talk` / `stat_grit` / `stat_eye` / `money`) và tác động trạng thái (`FLAG_*`, `item_*`).

---

## CẢNH 1 — 28 TẾT (SÁNG) | `loc_quan_khanh` — QUÁN TRÀ CHANH "KHÁNH BÉO"
*Vai trò cảnh: Giới thiệu bộ đôi Khoa – Khánh, mở Bản đồ thị xã, mở Minigame Pha Trà Chanh và gieo manh mối `item_giay_vang`.*

```text
[CẢNH 2.5D: Dải phố mới Yên Đồi nắng nhạt (08:00). Loa phường rè rè đọc thông báo "nghiêm cấm đốt pháo nổ". 
Trước quán Trà Chanh - Bi-a "Khánh Béo", ghế nhựa xanh đỏ xếp chổng ngược. 
Khoa đi bộ từ trái sang. Khánh đang quét vỏ hướng dương, lẩm bẩm chửi cái chổi rụng nan.]

KHÁNH (Portrait: Nhăn nhó, cầm chổi):
Ơ kìa, thủ khoa Mỹ Đình hạ phàm rồi à? Nghe đồn lên Hà Nội làm ăn lớn lắm mà sao đi dép tổ ong rách mõm thế kia?

KHOA (Portrait: Bất cần):
Mưa phùn ướt giày thôi ông tướng. Pha hộ cốc trà chanh ít đường, ghi sổ nhé.

KHÁNH (Portrait: Trợn mắt):
Ghi sổ cái đầu mày! Sổ nợ nhà tao riêng cái tên "Nguyễn Minh Khoa" đã kín mặt trang ba rồi. 
Nào, móc ví ra xem đại gia Hà Nội mang về mấy chục củ ăn Tết?

-> [LỰA CHỌN 1 — Thật thà] "Còn đúng trăm rưỡi, mới rớt hai môn đại cương."
    KHÁNH (Portrait: Cười sặc): Vãi chưởng, thế mày về đây ăn bám hay về làm gương xấu cho con Châu?
    KHÁNH (Đẩy cốc trà chanh ra): Thôi uống đi bố trẻ, tao mời. Chiều rảnh ra bưng bê phụ tao mấy tiếng, tao trả trăm nghìn mà đi mua trà sữa tán con Linh.
    [+1 Thiện cảm Khánh | Mở Minigame: Pha Trà Chanh & Hóng Biến]

-> [LỰA CHỌN 2 — Cà khịa (Cần Mồm Mép >= 1)] "Ít nhất tao không nợ tiền bàn bi-a như ai kia."
    KHÁNH (Portrait: Đứng hình, mặt xụ xuống): ...Đù, ai xì với mày đấy? Con Châu à?
    KHOA (Portrait: Cười đểu): Chuyện ở cái thị xã này, chưa kịp nói to thì bà bán bún đầu ngõ đã biết rồi.
    KHÁNH (Thở dài): Ừ thì đợt trước tao hăng quá, vay nóng lấy thêm hai cái bàn lỗ. Tưởng Tết mấy thằng đi làm xa về đánh đông, ai ngờ năm nay phố vắng tanh như chùa Bà Đanh.
    [+1 Mồm Mép | SET FLAG_KHANH_NO_TIEN = true]

-> [LỰA CHỌN 3 — Lầy lội] "Không cho ghi sổ tao sang quán đối diện."
    KHÁNH (Chỉ tay ra đường): Mời! Quán đối diện đóng cửa từ 25 Tết rồi. Ông chủ quán bảo dạo này cứ ngồi bán hàng là buồn ngủ díp mắt, bán chác gì nữa.
    KHOA: Gì lạ thế? Tết nhất kiếm nhất năm mà đóng?

[SFX: Một ông khách trung niên mặc áo khoác phao đi ngang vỉa hè. Ông dừng khựng lại giữa khung hình 2.5D, 
nhìn thẳng vào bức tường bê tông, lẩm bẩm đều đều: "Chúc mừng năm mới... chúc mừng năm mới..." rồi quay ngoắt đi thẳng.]

KHOA (Portrait: Nhíu mày):
...Ông chú nhà bán vật liệu xây dựng đấy à? Nay uống rượu sớm thế?

KHÁNH (Portrait: Chép miệng, hạ giọng):
Rượu cái khỉ gì. Ba hôm nay tao thấy ít nhất bốn người ngoài chợ bị kiểu đấy rồi. Đứng đờ ra như máy tính bị treo, gọi không thưa, lát sau lại đi tiếp như chưa có gì.
À mà thôi, kể mày nghe cái này mới rợn. Đêm qua tao dọn quán muộn, tầm một giờ sáng, có ông nào cao nhồng mặc áo trắng toát vào ngồi tuốt góc bàn số 5.

KHOA:
Trời rét mười hai độ mặc áo trắng? Mấy ông tập dưỡng sinh à?

KHÁNH (Portrait: Rùng mình):
Dưỡng sinh cái mả bố nó! Lúc tao bưng cốc trà nóng ra thì chẳng thấy mặt đâu — tại lão đeo cái khăn vải gì che nửa mặt trên. 
Tao hỏi uống gì, lão không trả lời, chỉ lấy ngón tay gõ "cốc" một phát xuống mặt bàn rồi biến mất tăm lúc tao quay vào lấy cái gạt tàn!

KHOA:
Mày xem phim ma nhiều quá lú rồi Khánh ạ.

KHÁNH (Móc từ túi tạp dề ra một mẩu giấy vàng nhạt, ném lên bàn):
Lú cái này à? Lão để lại dưới đáy cốc đây này. Đọc xem viết cái quái gì — tao nhìn toàn chữ nho loằng ngoằng, chỉ dịch được mỗi tên tao với cái số "30".

[ADD ITEM: item_giay_vang (Mảnh Giấy Vàng Nhà Khánh)]
[MỞ KHÓA BẢN ĐỒ: loc_cho_hoa • loc_quan_net • loc_dinh_yen_doi • loc_ham_chui_68b]

KHÁNH (Portrait: Cười bựa):
Mà thôi dẹp đi, nghĩ nhiều đau đầu. Mày cầm mảnh giấy sang hỏi con Thảo Linh nhà bán vàng mã xem có phải thằng nào chơi ngải trù ẻo quán tao không. 
Tiện thể nhìn mặt crush cũ xem dạo này nó có bớt đanh đá không!
```

---

## CẢNH 2 — 28 TẾT (CHIỀU) | `loc_cho_hoa` — TIỆM VÀNG MÃ BÀ LAN (THẢO LINH)
*Vai trò cảnh: Mở Route Romance #1 (Thảo Linh), đưa `item_giay_vang` để lộ manh mối Quan Lục Bộ đặt đốt 100 bộ Sổ Khóa Hạn.*

```text
[CẢNH 2.5D: Chợ Hoa Sông Bạc (14:00) rực màu đào phai, quất cảnh. Tiệm "Vàng Mã - Đồ Cúng Bà Lan" treo lủng lẳng 
ngựa giấy, nhà lầu xe hơi giấy, điện thoại bìa các-tông. 
Thảo Linh mặc áo len rộng, tóc buộc củ tỏi, đang cầm băng dính dán lại chân một con ngựa giấy bị gãy.]

THẢO LINH (Portrait: Chưa ngẩng lên, giọng sắc):
Mua gì thì tự nhặt rồi ra tính tiền nhé, không bán chịu... Ơ?
(Ngẩng lên, nhếch mép)
Chà, người thành phố nay rẽ qua tiệm vàng mã mua cái gì? Định đốt cho hai môn trượt kỳ vừa rồi à?

KHOA (Portrait: Cứng họng):
Này, tin nội bộ sao cả cái thị xã biết nhanh hơn báo mạng thế?

THẢO LINH (Portrait: Cười khẩy):
Con Châu vừa chạy qua đây mua tập tiền âm phủ, tiện mồm kể hết rồi. "Anh em về mặt như cái bánh bao thiu, mẹ em đang chửi um".
Nào, qua đây có việc hay lại định đứng ngắm như hồi lớp 12 xong không dám mở mồm?

-> [LỰA CHỌN 1 — Thả thính ngược] "Qua ngắm chủ tiệm chứ ngắm ngựa giấy làm gì."
    THẢO LINH (Portrait: Hơi đỏ tai, giữ mặt lạnh):
    ...Càng lên đại học càng dẻo mồm nhỉ. Rảnh tay thì đỡ hộ chân con ngựa này đi, gió thổi sập bây giờ.
    (Khoa bước tới giữ khung tre. Tay hai đứa chạm nhẹ.)
    THẢO LINH (Lầm bầm): Tối nay mà không bận đánh bài với thằng Khánh thì... à mà thôi, giữ chắc vào!
    [+2 Thiện cảm Thảo Linh | SET FLAG_LINH_FLIRT_01 = true]

-> [LỰA CHỌN 2 — Đưa thẳng item_giay_vang] "Nói nghiêm túc, xem hộ tao tờ này là bùa gì."
    THẢO LINH (Portrait: Nheo mắt, tắt hẳn giọng đùa):
    ...Mày lấy cái này ở đâu ra?
    KHOA: Khách lạ bỏ lại ở quán thằng Khánh lúc 1 giờ sáng.
    THẢO LINH (Lật mặt sau tờ giấy): Không phải bùa chợ đâu Khoa. Giấy dó ép mực son kiểu cổ, dấu đóng là chữ "Trừ Tịch".

-> [LỰA CHỌN 3 — Cà khịa lại] "Mua cho mày cái xe ga giấy để đỡ phải đi con Wave cà tàng."
    THẢO LINH (Gõ nhẹ cuộn băng dính lên vai Khoa):
    Miệng chó không mọc được ngà voi! Thôi vào việc đi, mặt mày trưng ra cái vẻ kia là có chuyện nhờ vả chứ gì?
    [+1 Mồm Mép | +1 Thiện cảm Thảo Linh]

[Sau khi Thảo Linh kiểm tra item_giay_vang]

THẢO LINH (Portrait: Nghiêm túc, hạ giọng nhìn quanh chợ):
Nghe này, tao không định kể vì sợ mày bảo tao hoang tưởng. Sáng nay có một ông mặc áo vest vàng kiểu mấy chục năm trước — nhìn sạch sẽ lắm, đeo kính gọng tròn — vào đặt mẹ tao làm **một trăm cuốn sổ bìa đỏ bằng giấy cúng**.

KHOA:
Sổ đỏ? Ai giờ cúng cả sổ đất âm phủ à?

THẢO LINH:
Không phải sổ đất! Ổng đưa mẫu giấy ghi tiêu đề **"YÊN ĐỒI NIÊN SỔ — KHÓA HẠN"** rồi dặn đúng chiều 30 Tết phải đốt đủ trăm cuốn. 
Mẹ tao thấy trả tiền mặt tận năm triệu nên nhận vội. Lúc ổng đưa tiền tao mới để ý — mấy tờ 500 nghìn mới cứng nhưng... lạnh ngắt như vừa rút từ tủ đá ra.

KHOA:
...Ông áo vàng mặt mũi trông thế nào?

THẢO LINH:
Tao chẳng nhớ rõ mặt, chỉ nhớ ổng nhìn tao một cái rồi nói đúng một câu nghe cực kỳ mất dạy:
*"Cô bé này hứa ra trường sửa lại cái gác xép cho mẹ mà hai năm chưa làm — tạm ghi một chấm."*
Mẹ kiếp, sao ổng biết chuyện nhà tao?!

[QUEST ROUTE THẢO LINH: "Ông Khách Áo Vàng"]
- Mục tiêu: Tìm bằng chứng về ông khách áo vàng (hỏi Minh Châu về clip quay ở Chợ Hoa) để lấy `item_bien_nhan` (`FLAG_LINH_EVIDENCE`).
```

---

## CẢNH 3 — 28 TẾT (TỐI) | `loc_nha_khoa` — BÀN NHẬU SÂN NHÀ (BỐ HÙNG & MINH CHÂU)
*Vai trò cảnh: Mở `FLAG_BO_1995` (Chứng cứ #4) qua bài kiểm tra `Lì Đòn` khi nhậu cùng bố và kích hoạt chuỗi đổi `item_tra_sua` lấy `item_clip_ao_vang` từ Minh Châu.*

```text
[CẢNH 2.5D: Sân nhà ống hai tầng (19:00), ánh đèn tuýp trắng hơi chập chờn. Mùi đậu phụ rán và lòng xào dưa.
Bố Hùng mặc áo phao gile cũ ngồi bên mâm rượu. Mẹ đang xem thời sự trong nhà. 
Con Châu ngồi bậc thềm dán mắt điện thoại, nhai hạt hướng dương cười khanh khách.]

BỐ HÙNG (Portrait: Rót rượu trắng ra chén mắt trâu):
Ngồi xuống đây làm với bố một chén. Học hành dưới đấy thế nào? Đừng tưởng bố không biết mày giấu giấy báo học lại trong ba lô.

KHOA (Portrait: Giật mình):
Ơ bố lục cặp con à?!

BỐ HÙNG (Hừ mũi, gắp miếng đậu cho Khoa):
Tao dọn phòng hộ mày thấy nó rơi ra. Thôi, trượt thì học lại, có cái đéo gì mà phải giấu như giấu hàng cấm. Uống đi!

-> [LỰA CHỌN 1 — Uống cạn chén (Cần Lì Đòn >= 2 hoặc có item_ruou_trang)] "Dạ, con mời bố!"
    [SFX: Tiếng chạm chén. Màn hình hơi rung nhẹ hiệu ứng men rượu.]
    BỐ HÙNG (Portrait: Gật gù, khoái chí): Khá! Đỡ giống mấy thằng công tử bột ngoài phố. Nào, rót thêm chén nữa, bố kể mày nghe chuyện này...
    [+1 Lì Đòn | +2 Thiện cảm Bố Hùng | Mở nhánh Hỏi Chuyện Đình Yên Đồi]

-> [LỰA CHỌN 2 — Đổ sang con Châu] "Bố hỏi con Châu kìa, suốt ngày quay clip không chịu rửa bát."
    MINH CHÂU (Portrait: Lườm cháy mắt): Ơ cái ông này! Tí tôi không gửi clip cho nữa thì đừng có khóc nhé!
    [-1 Thiện cảm Châu | Bố Hùng bật cười xòa]

[Khi qua chén thứ 2, Khoa hỏi khéo về đôi sư tử đá ngoài cổng Đình Yên Đồi]

BỐ HÙNG (Chén rượu trên tay hơi khựng lại, giọng trầm hẳn):
Tự dưng nay mày hỏi cái đình làm gì? Thằng Tĩnh già ngoài đấy lại chém gió với mày à?

KHOA:
Không, con thấy mấy nhà ngoài phố dạo này cứ đờ đờ kiểu gì ấy. Hồi xưa cổng đình có phải đôi sư tử kia đâu đúng không bố?

BỐ HÙNG (Rít một hơi thuốc lào, thở khói dài):
Ừ. Năm 95, hồi mày còn chưa đẻ. Xã được tài trợ sửa đường trước đình, ông chủ tịch hồi đấy bảo đôi Nghê đá cũ vừa bé vừa xấu — một con còn cụt mất cái tai trái nhìn rách rưới quá — nên thuê mấy anh em thanh niên xóm tao vào khiêng vứt xó kho sau hậu cung, mua đôi sư tử trắng về đặt cho sang.
Hồi đấy tao ham 50 nghìn tiền công, cũng nhảy vào bưng...

KHOA:
Xong có chuyện gì hả bố?

BỐ HÙNG (Portrait: Hơi tái mặt dưới ánh đèn tuýp):
Khiêng xong về tao sốt ba ngày liền. Trong mơ cứ nghe tiếng một con chó sủa ngoài cửa — không phải sủa dữ, mà sủa kiểu... gọi cửa xin vào nhà ấy. 
Tới ngày thứ tư ông Cả Tĩnh mang sang cho bát nước lá với dặn: *"Đuổi thằng giữ cửa đi rồi thì từ giờ đêm 30 nhớ khóa cửa cho kỹ."* Tao cứ tưởng cụ dọa ma...
[SET FLAG_BO_1995 = true (Mở khóa Chứng cứ #4: Nhân chứng vụ năm 1995)]

[SFX: Tiếng chuông thông báo "Tíng!" — Con Châu bật dậy chạy ra bàn nhậu, dí điện thoại vào mặt Khoa.]

MINH CHÂU (Portrait: Hào hứng kiểu chiến thần hóng biến):
Anh Khoa! Bố ơi! Nhìn cái clip chiều nay em quay ngoài Chợ Hoa đi! 
Cái ông mặc vest vàng kia kìa — rõ ràng ổng đi qua đám đông mà **bóng dưới đất không có**, xong hai bà bán đào đứng cạnh ổng tự dưng quay sang chúc Tết nhau đúng mười lăm lần liên tục!

KHOA (Cứng đờ người nhìn màn hình điện thoại):
...Châu. Gửi ngay cái clip đấy sang máy anh.

MINH CHÂU (Portrait: Cười nham hiểm, giơ 2 ngón tay):
Một cốc **Trà Sữa Full Topping** (`35.000đ`) mua quán anh Khánh nhé? Không thì em xóa cho đỡ nặng máy!

[QUEST ĐAN XEN: Mua item_tra_sua (35.000đ) tại loc_quan_khanh -> Đổi item_clip_ao_vang từ Minh Châu -> Đưa Thảo Linh tại loc_cho_hoa]
```

---

## CẢNH 4 — 29 TẾT (KHUYA) | `loc_quan_net` — QUÁN NET CHỊ VY → CHẠM TRÁN QUAN TRỪ TỊCH & ANH TRỰC SHIPPER
*Vai trò cảnh: Mở Route Romance #2 (Chị Vy), lấy `item_chia_khoa`, tạo cú cua rợn gáy đột ngột ngoài cửa quán Net và giới thiệu thân phận thật của Anh Trực Shipper.*

```text
[CẢNH 2.5D: 23:30 đêm 29 Tết. Quán Net "Cyber Đồi" vắng tanh, hai dãy màn hình chớp ánh xanh lạnh.
Chị Vy mặc áo khoác bò, ngồi gác chân sau quầy thu ngân vừa ăn mì ly vừa xem livestream.]

CHỊ VY (Portrait: Lười biếng, liếc Khoa):
Giờ này còn mò ra net làm gì em trai? Cày rank xuyên Tết à? Máy 14 hỏng chuột nhé, ngồi máy 12 đi.

KHOA:
Em không chơi game. Em hỏi nhờ cái hộp sắt cũ chị bảo nhặt được hồi giải tỏa đất chân Đồi Đình ấy.

CHỊ VY (Đặt hộp mì xuống, chống cằm nhìn Khoa):
Ồ. Đúng là trai trẻ có mục đích thì nói chuyện lịch sự hẳn. Hộp đấy chị vứt trong kho sau rồi, trong có mỗi cái chìa khóa đồng rỉ với mấy tấm ảnh công trình Hầm chui 68B. 
Mà chị hỏi thật: sao tối nay cả cậu lẫn thằng Khánh béo đều lấm la lấm lét thế?

-> [LỰA CHỌN 1 — Kể thật chuyện lạ trong thị xã] "Chị có tin chuyện tâm linh quanh cái Hầm chui 68B không?"
    CHỊ VY (Portrait: Cười nhạt, châm điếu thuốc): 
    Chị không tin ma, nhưng chị tin nhà chị mất trắng miếng đất ngay chân đồi vì cái hầm đấy. Hồi khoan xuyên chân Đồi Đình, hai ông công nhân tự dưng bỏ chạy khỏi hầm giữa trưa, miệng cứ lẩm bẩm "trong kia đông người quá không thở được" — trong khi hầm còn chưa đào thông!
    (Chị ném chiếc chìa khóa đồng rỉ lên mặt quầy)
    Cầm lấy đi. Coi như cho mượn. Ra Tết nhớ dẫn chị đi ăn lẩu trả công đấy, đừng có chuồn thẳng lên Hà Nội.
    [ADD ITEM: item_chia_khoa | +2 Thiện cảm Chị Vy | SET FLAG_VY_PROMISE = true | SET FLAG_HAS_KEY = true]

-> [LỰA CHỌN 2 — Trả tiền mua đứt (Cần money >= 200.000đ)] "Chị để lại em hai trăm nhé, em đang cần gấp."
    CHỊ VY (Nhún vai, cầm tờ 200k): Sòng phẳng thế lại dễ sống. Cầm đi em, ngoài đường giờ vắng lắm, đi cẩn thận.
    [ADD ITEM: item_chia_khoa | money -= 200.000đ | SET FLAG_HAS_KEY = true]

---
[CHUYỂN CẢNH 2.5D: Khoa đẩy cửa kính quán Net bước ra vỉa hè Phố Mới. 
AUDIO CUT: Toàn bộ tiếng chó sủa, tiếng xe tải ngoài Tỉnh lộ 68B CẮT PHĂNG VỀ 0dB. 
Shader chuyển bảng màu: Đèn cao áp nháy 2 nhịp ngả trắng bệch. Sương mù tràn sát mặt đường nhựa.]

[Ở mép phải dải phố 2.5D — cách Khoa 15 mét — một bóng người cao gầy mặc áo dài trắng đứng bất động giữa vạch kẻ đường. 
Nửa mặt trên che bằng dải lụa trắng có vệt mực son dọc sống mũi.]

QUAN TRỪ TỊCH (Khung thoại đặc biệt viền đỏ, chữ hiện chậm, giọng vang thẳng):
Nguyễn Minh Khoa. 
Ngươi vừa tiếp nhận vật phẩm thuộc diện niêm phong của Đình Yên Đồi. 
Vui lòng giao nộp chìa khóa, hoặc chuẩn bị đối chiếu Sổ Niên trước hạn.

[GAMEPLAY: Tốc độ di chuyển Khoa giảm còn 30%, viền màn hình tối hẹp dần, SFX nhịp tim đập mạnh.]

KHOA (Lùi va lưng vào cửa kính quán Net — cửa khóa cứng không kéo ra được):
...Cái đệch gì thế này?! Chị Vy ơi!

[Đèn đường chớp tắt 1 nhịp. Bóng áo trắng KHÔNG bước chân nhưng đã ĐỨNG CÁCH KHOA ĐÚNG 2 MÉT. 
Bàn tay gầy giơ lên chuẩn bị gõ ngón tay xuống trán Khoa...]

[SFX: KÍTTTTTT!! Tiếng phanh đĩa cháy lốp + tiếng còi xe Wave bóp "BÍP BÍP" xé toạc khoảng lặng!]

[Một chiếc xe Wave đỏ cà tàng tạt đầu chắn ngang giữa Khoa và Quan Trừ Tịch. 
Người lái mặc áo khoác shipper bạc màu, đội mũ bảo hiểm nửa đầu, rút bật lửa Zippo bật "TÁCH" — 
ngọn lửa xanh-vàng hắt thẳng vào mặt Quan Trừ Tịch khiến dải lụa trắng bay phất ngược lại!]

ANH TRỰC SHIPPER (Portrait: Mặt xương xương, quầng thâm kiểu trực đêm 300 năm, giọng ngái ngủ):
Ê sếp! Luật ghi rõ: chưa qua 00 giờ đêm Ba Mươi thì cấm thu đồ dân thường ngoài đường nhé. 
Tôi còn đang giữ **Thẻ Giám Sát Ranh Giới** đây này — sếp định để tôi báo cáo lên trên tội vượt quy trình à?

QUAN TRỪ TỊCH (Im lặng 3 giây, nhìn chiếc thẻ tre nứt đôi trên tay Anh Trực):
...Cựu Phán Quan. Ngươi bị giáng chức canh cửa vẫn chưa bỏ được thói soi luật à?

ANH TRỰC SHIPPER (Gạt chân chống xe, cười nhếch mép):
Lương hưu không có, thưởng Tết không có, giờ có mỗi cái quyền soi luật để hành lại mấy ông thôi. Lùi đi. Đêm mai 00:00 gặp nhau ở Ngã Ba Hầm Chui cho đúng thủ tục.

[Đèn đường chớp 1 nhịp. Quan Trừ Tịch biến mất. Âm thanh phố đêm ùa ngược trở lại.]

KHOA (Thở hổn hển, dựa lưng vào cửa kính):
Anh... anh là ai thế?! Hôm kia anh vừa ship cho con em tôi hai đôi dép mà?!

ANH TRỰC SHIPPER (Cất bật lửa Zippo, rút mũ bảo hiểm gãi đầu):
Thì ban ngày chạy ship kiếm tiền đổ xăng, ban đêm trực cửa âm dương. Thời buổi kinh tế khó khăn, thần linh cũng phải làm job tay trái chứ em.
Nào, leo lên yên sau đi anh đèo về. Mai 30 Tết rồi — thằng bạn bán trà chanh của em sắp bị gọi tên lên thớt trước đấy!

[SET FLAG_TRUC_SAVED_NIGHT29 = true]
```

---

## CẢNH 5 — 30 TẾT (23:55) | `loc_ham_chui_68b` — PHIÊN "KIỂM TOÁN GIAO THỪA" (ĐỈNH CAO DEMO)
*Vai trò cảnh: Trận đấu trí Evidence Presentation chốt cục diện bản Demo — kết hợp hài châm biếm của Quan Lục Bộ, áp lực lạnh gáy của Quan Trừ Tịch và phần thưởng từ các Route người chơi đã cày.*

```text
[CẢNH 2.5D: Miệng Hầm chui 68B ngập trong ánh sáng đỏ-vàng-trắng-xanh. 
Giữa vòng phấn trắng, Khánh Béo ngồi bó gối, mặt đờ đẫn như mất hồn. 
Đối diện là Quan Lục Bộ (áo vàng, kính gọng tròn, ôm quyển sổ đỏ dày cộp) và Quan Trừ Tịch (áo trắng). 
Phía Khoa có Anh Trực Shipper đứng chống nạnh, Thảo Linh (nếu mở Route Linh), Bé Tý + Chó Cục Đá, và Bố Hùng (nếu FLAG_BO_1995 == true).]

QUAN LỤC BỘ (Portrait: Nghiêm túc cực đoan kiểu cán bộ kiểm toán):
Khụ! Đúng 23 giờ 55 phút đêm Ba Mươi. Căn cứ biên bản rà soát năm vừa qua của thị xã Yên Đồi:
- Công dân Trần Quốc Khánh: hứa bỏ lô đề 2 lần thất hứa 1, tâm trí bất ổn muốn bỏ quê chạy nợ -> **Đạt chuẩn Niêm Phong Vô Niệm.**
- Công dân Nguyễn Minh Khoa: nợ 2 môn đại cương, hứa tập thể dục 4 lần bỏ từ ngày thứ 2, nợ tiền trà chanh 7 tháng chưa trả -> **Đạt chuẩn Niêm Phong kèm cảnh cáo.**

KHÁNH (Mắt lờ đờ, lẩm bẩm trong vòng phấn):
...Ở đây sướng lắm Khoa ơi... Không ai đòi tiền bàn bi-a... Không phải rửa cốc...

KHOA (Portrait: Cáu tiết):
Bà mẹ nó, mấy ông soi cả chuyện tôi lười tập gym để đóng băng cả thị xã à?! Đấy mà là công lý cõi âm đấy hả?!

QUAN TRỪ TỊCH (Giọng băng giá):
Trật tự không cần cảm xúc. Nhân gian vùng này đã tự đánh mất Vía lành, vết nứt Ngưỡng Năm sắp vỡ. 
Không còn gì để biện hộ — mời Quan Lục Bộ đóng ấn khóa sổ!

[EVIDENCE PRESENTATION UI: Người chơi lần lượt chọn Chứng Cứ / Nhân Chứng đã gom từ các Route (Cần >= 3/4 để đạt END_TRUE_HOAN_AN)]

-> [TRÌNH CHỨNG CỨ #2 + #3: item_co_luat (Lão Tĩnh) + item_bien_nhan (Thảo Linh)]
    KHOA (Giơ thẳng cuộn sổ ra): 
    Khoan đã mấy sếp! Trong **Điều 4 Cổ Luật Sổ Niên** ghi rõ: án khóa sổ chỉ được chốt vào **giờ Hóa Vàng Mùng Ba**, nếu trước Giao thừa có người sống xuất trình chứng cứ về **án oan thần tích cũ** thì bắt buộc phải HOÃN ÁN!
    THẢO LINH (Bước lên, dí tờ biên nhận vào mặt Quan Lục Bộ):
    Và tiện thể hỏi luôn ông áo vàng: tại sao sáng 28 ông lén đi đặt tiệm nhà tôi đốt trước 100 bộ "Sổ Khóa Hạn" làm giả tiến độ? Gian lận KPI cõi âm à?!
    QUAN LỤC BỘ (Portrait: Kính trượt xuống sống mũi, toát mồ hôi hột):
    Ơ... cái đó là... là **dự trù vật tư trước Tết** thôi! Ai gọi là gian lận!

-> [TRÌNH CHỨNG CỨ #1 + #4: item_tuong_nghe (Kho Hậu Cung) + FLAG_BO_1995 (Bố Hùng)]
    [Bố Hùng bước tới đặt mạnh bức Tượng Nghê Đá Cụt Tai xuống ngay rìa vòng phấn trắng!]
    BỐ HÙNG (Portrait: Hít sâu, giọng khàn nhưng chắc nịch):
    Tôi là Nguyễn Văn Hùng, năm 1995 tôi ngu tôi khiêng con Nghê này ném vào kho! 
    Nó là thằng giữ cửa làng tôi, không phải ác thú như mấy tờ sắc phong láo mấy ông dán ngoài đình! Có ngon thì đóng dấu lên mặt tôi trước đi!
    [SFX: Con chó cỏ "Cục Đá" bên chân Bé Tý sủa vang một tiếng "GÂU!" chấn động — vòng phấn trắng quanh Khánh nứt toác!]

KHÁNH (Giật nảy mình, mắt sáng lại, ngơ ngác nhìn quanh):
...Đù má lạnh vãi! Khoa?! Bác Hùng?! Sao tao lại ngồi ngoài Hầm chui thế này? Ai trả tiền cốc trà chanh bàn 5 chưa?!

QUAN TRỪ TỊCH (Im lặng nhìn bức tượng Nghê đá, rồi liếc sang Quan Lục Bộ đang luống cuống kẹp lại sổ):
...Quy trình bị gián đoạn. Chứng vật gốc hợp lệ.
Án Niêm Phong thị xã Yên Đồi — **tạm hoãn tới giờ Hóa Vàng Mùng Ba**.

[SFX: BÙM! BÙM! ĐOÀNG!! Đúng 00:00 — Pháo hoa Giao thừa ngoài quảng trường nổ rợp trời, hắt ánh đỏ vàng rực cả cảnh 2.5D! 
Tứ Quan tan vào làn khói pháo hoa.]

ANH TRỰC SHIPPER (Châm điếu thuốc bằng bật lửa Zippo, cười khoái trá):
Chúc mừng năm mới nhé mấy đứa. Chúc mừng các em vừa cãi thắng cấp trên của anh... và vừa chính thức nhận job tăng ca từ Mùng Một tới Mùng Ba không lương!

THẢO LINH (Quay sang Khoa, khẽ cười):
Coi như lần này mày không phế. Đi ăn mì tôm trứng quán thằng Khánh không, lạnh sun vòi rồi!

[==> TRIGGER ENDING: END_TRUE_HOAN_AN ("Hoãn Án Thành Công — Hẹn Mùng Ba Hóa Vàng")]
```
