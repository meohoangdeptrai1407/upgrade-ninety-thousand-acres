# Sổ Tay Toàn Diện: Vùng Xanh Lá, Vùng Vàng Bảo Vệ & Cơ Chế Ngục Sắt
> **Game:** Ninety Thousand Acres (`twgame.global.acers` — APK v4.6.1)  
> **Nguồn dữ liệu:** Giải mã trực tiếp từ `ui.json`, `ecode.json`, `updateDescText.json`, `mailText.json`, `buildAttr.json`, `buildText.json`, `policy.json`, `pawnAttr.json`, `BuildPrisonPnl.prefab`  
> **Bản Web Tương Tác (VI / EN):** https://meohoangdeptrai1407.github.io/upgrade-ninety-thousand-acres/bao-ve-nguc-sat.html  
> **Sổ Tay 15 Công Trình Lv.1–20:** https://meohoangdeptrai1407.github.io/upgrade-ninety-thousand-acres/

---

## Tóm Tắt Nhanh (Trả Lời Trực Tiếp)

1. **Khiên Xanh Lá (`avoidwar_icon_1` — Đình Chiến Thường):**
   - Chiếm **đất hoang lần đầu** (trước Mùa Thu, Chế độ Bình Thường) → **7 giờ đình chiến**. Chiếm đất của **người chơi khác** = **0 giờ**.
   - Nếu trận chiến kéo dài **> 3 giờ** → tự động đuổi toàn bộ quân tấn công về thành và bên thủ nhận **3.5 giờ Khiên Xanh** (**DUY NHẤT còn hoạt động cả vào Mùa Thu & Mùa Đông!**).
   - **Đình Chiến Thành Chính** bị cắt **-24h (>100 ô)**, **-48h (>200 ô; sang Hạ mất hẳn)**, và **hủy ngay lập tức** khi **>300 ô**, **chiếm Thành Chính địch**, hoặc **Liên Minh giữ 2 Di Tích**.
2. **Khiên Vàng (`avoidwar_icon_2` — Kim Thuẫn) & Vùng Bảo Vệ 6 Ô (`farm_type_1`):**
   - **Khiên Vàng (Kim Thuẫn):** Hoạt động **3 ngày đầu mở server** khi **lãnh địa lịch sử < 100 ô**. Bảo vệ **2 chiều** (địch không đánh mình & mình không đánh địch). **Mất ngay lập tức** nếu: (1) quá 3 ngày, (2) lịch sử đạt **≥ 100 ô**, hoặc (3) **gia nhập Liên Minh**.
   - **Vùng Bảo Vệ 6 Ô (Chế độ Bảo Vệ `farm_type_1`):** Mọi ô trong **bán kính 6 ô quanh Thành Chính** không thể bị người chơi khác chiếm **trước Mùa Hạ** (nhưng không có 7h Khiên Xanh cho đất hoang bên trong). **Biến mất ngay** khi **sang Mùa Hạ** HOẶC khi **Thành Chính mất Đình Chiến**.
3. **Ngục Sắt (`Iron Prison`, ID `2017`):**
   - **Tỉ lệ bắt tướng:** **50%** mỗi lần đánh bại tướng địch trong chiến đấu.
   - **Thời gian giam MAX (Lv.20):** **24 giờ (24 tiếng)** (Lv.1 = 5h → Lv.9 = 9h → Lv.16 = 16h → Lv.20 = 24h).
   - **Số lượng tướng giam tối đa:** **KHÔNG có giới hạn ô cố định trong APK** (danh sách cuộn dọc không giới hạn `ScrollView`, không có thuộc tính sức chứa trong `buildAttr`, không có mã lỗi "ngục đầy" trong 237 mã `ecode.json`).

---

## Phần 1: Phân Biệt 4 Lớp Bảo Vệ Trong Game

| Lớp Bảo Vệ | Mã / Sprite APK | Phạm Vi | Thời Hạn | Tác Dụng Chặn | Điều Kiện Biến Mất Sớm |
|:---|:---|:---|:---|:---|:---|
| **Khiên Xanh Lá (Đất hoang)** | `avoidwar_icon_1` | Từng ô đất hoang mới chiếm | **7 giờ** (trước Thu) | Chặn địch chiếm ô đó (`ecode 500035`) | Hết 7h · Sang Thu/Đông · LM giữ 2 Di Tích · Không có trong Vùng 6 ô |
| **Khiên Xanh Lá (Trận >3h)** | `avoidwar_icon_1` | Mục tiêu bị đánh kéo dài >3h | **3.5 giờ (MỌI MÙA)** | Đuổi toàn quân công + chặn đánh 3.5h | Hết 3.5h — **duy nhất sống sót ở Thu & Đông!** |
| **Khiên Vàng (Kim Thuẫn)** | `avoidwar_icon_2` | Toàn bộ lãnh địa của bạn | **3 ngày đầu server** | **2 chiều**: địch không đánh bạn & bạn không đánh người chơi | Quá 3 ngày · Lịch sử **≥ 100 ô** · **Gia nhập Liên Minh** (`3_0_14_005`) |
| **Vùng Bảo Vệ 6 Ô** | `farm_type_1` | **Bán kính 6 ô** quanh Thành Chính | Đầu trận → hết **Mùa Xuân** | Không thể bị chiếm (`ecode 500134`); nhưng không có 7h xanh bên trong | **Sang Mùa Hạ** · HOẶC **Thành Chính mất Đình Chiến** (`4_4_3_004`) |
| **Đình Chiến Thành Chính** | `main_city_time` | Thành Chính (2×2) | Theo đồng hồ server | Ngăn bị công hạ Thành Chính sớm | `>100` (-24h) · `>200` (-48h / mất vào Hạ) · `>300` (mất ngay) · Chiếm Thành địch · LM giữ 2 Di Tích |
| **Hòa Bình & Tầm Đánh 5 Ô** | `guide_help_sub3_desc_2` / `ecode 500150` | Toàn bản đồ | Tự do đánh **19:00–23:00** | Ngoài giờ không tự do chiếm đất người chơi; tầm đánh tối đa **≤ 5 ô** | Đất người chơi đã bị loại / bỏ hoang (`4_0_0_007`) · Khóa lập/vào LM **19:00–24:00** |

---

## Phần 2: Sơ Đồ Quyết Định Trạng Thái Bảo Vệ & Chu Kỳ 4 Mùa

### 2.1. Cây Kiểm Tra Trạng Thái Bảo Vệ (Mermaid Flowchart)

```mermaid
flowchart TD
    A["Bắt đầu kiểm tra trạng thái bảo vệ"] --> B{"Ngày 1-3 mở server<br/>Lịch sử &lt; 100 ô<br/>Chưa vào Liên Minh?"}
    B -- "ĐÚNG CẢ 3" --> GOLD["KHIÊN VÀNG (KIM THUẪN)<br/>Bảo vệ 2 chiều toàn bản đồ<br/>(ecode 500134)"]
    B -- "SAI 1 TRONG 3" --> C{"Đang ở Mùa nào?"}

    C -- "Mùa Xuân" --> D{"Chọn Chế độ Bảo Vệ 6 Ô<br/>&amp; Thành Chính còn Đình Chiến?"}
    D -- "CÓ" --> Z6["VÙNG BẢO VỆ 6 Ô HOẠT ĐỘNG<br/>Lõi 6 ô miễn bị chiếm<br/>(Không có 7h xanh trong 6 ô)"]
    D -- "KHÔNG" --> G7["CHẾ ĐỘ BÌNH THƯỜNG<br/>Đất hoang ngoài được 7h Khiên Xanh<br/>(Chiếm đất người chơi = 0h)"]

    C -- "Mùa Hạ" --> SUM["VÙNG 6 Ô ĐÃ BIẾN MẤT!<br/>• Đất hoang vẫn được 7h Khiên Xanh<br/>• &gt;200 ô mất hẳn Đình Chiến Thành Chính"]

    C -- "Mùa Thu / Đông" --> AW["MẤT TOÀN BỘ ĐÌNH CHIẾN LÃNH ĐỊA!<br/>• Đất hoang = 0h đình chiến<br/>• Chiến tranh toàn diện"]

    AW --> B3{"Trận thủ kéo dài &gt; 3 giờ?"}
    SUM --> B3
    G7 --> B3
    B3 -- "CÓ" --> LIFE["PHAO CỨU SINH: KHIÊN XANH 3.5 GIỜ<br/>Đuổi toàn bộ quân công về thành!<br/>(Hoạt động ở MỌI MÙA)"]
    B3 -- "KHÔNG" --> PVP["Kiểm tra khung 19:00-23:00 &amp; tầm ≤ 5 ô<br/>Phòng thủ bằng Cứ Điểm + Tháp Canh + Chính Sách"]
```

### 2.2. Chu Kỳ 4 Mùa (Mùa Nào Mất Gì?)

| Lớp Bảo Vệ | Mùa Xuân | Mùa Hạ | Mùa Thu | Mùa Đông |
|:---|:---:|:---:|:---:|:---:|
| **Khiên Vàng Kim Thuẫn** (`<100` ô, 3 ngày, chưa vào LM) | ✅ Hoạt động | ❌ Hết hạn (sau ngày 3) | ❌ Không còn | ❌ Không còn |
| **Vùng Bảo Vệ 6 Ô (`farm_type_1`)** | ✅ Hoạt động *(nếu Thành còn ĐC)* | ❌ **Biến mất** | ❌ Không còn | ❌ Không còn |
| **Khiên Xanh 7h Đất Hoang** | ✅ Hoạt động *(ngoài vùng 6 ô)* | ✅ Vẫn hoạt động | ❌ **Biến mất** | ❌ Không còn |
| **Đình Chiến Thành Chính** | ✅ Còn *(cắt theo 100/200/300 ô)* | ⚠️ `>200` ô mất hẳn | ❌ Mất đình chiến | ❌ Mất đình chiến |
| **Khiên Xanh 3.5h (Trận chiến > 3 giờ)** | ✅ Hoạt động | ✅ Hoạt động | ✅ **DUY NHẤT CÒN!** | ✅ **VẪN HOẠT ĐỘNG!** |

---

## Phần 3: Toàn Bộ 10 Điều Kiện Làm Biến Mất / Rút Ngắn Bảo Vệ

| # | Điều Kiện / Hành Động | Ảnh Hưởng Khiên Vàng & Vùng 6 Ô | Ảnh Hưởng Khiên Xanh & ĐC Thành Chính | Bằng Chứng APK |
|---:|:---|:---|:---|:---|
| **01** | **Hết đồng hồ đếm ngược** | Khiên Vàng tắt sau ngày 3 mở server | Khiên Xanh 7h / 3.5h tắt khi về 0 | `2_3_0_003` |
| **02** | **Gia nhập Liên Minh (Union)** | ❌ **MẤT KHIÊN VÀNG NGAY LẬP TỨC** *(Vùng 6 ô không mất)* | Không hủy Khiên Xanh hiện có | `3_0_14_005` |
| **03** | **Lãnh địa lịch sử đạt ≥ 100 ô** | ❌ **MẤT KHIÊN VÀNG NGAY LẬP TỨC** | Vượt `>100` ô bắt đầu trừ giờ ĐC Thành Chính | `2_3_0_003` |
| **04** | **Số ô đất vượt > 100 ô** | Gián tiếp rút ngắn Vùng 6 Ô 1 ngày | ⚠️ Đình Chiến Thành Chính bị **giảm 24 giờ (1 ngày)** | `2_2_21_003`, `main_city_time_tip_1` |
| **05** | **Số ô đất vượt > 200 ô** | Rút ngắn mạnh Vùng 6 Ô | ⚠️ ĐC Thành Chính bị **giảm 48 giờ (2 ngày)**; sang Hạ **mất hẳn** | `2_2_21_003`, `3_0_14_023` |
| **06** | **Số ô đất vượt > 300 ô** | ❌ **MẤT NGAY VÙNG BẢO VỆ 6 Ô** | ❌ **HỦY NGAY LẬP TỨC** Đình Chiến Thành Chính | `2_2_21_003`, `4_4_3_004` |
| **07** | **Chiếm Thành Chính người chơi khác** | ❌ **MẤT NGAY VÙNG BẢO VỆ 6 Ô** | ❌ **HỦY NGAY LẬP TỨC** ĐC Thành Chính của bạn | `2_2_21_004`, `4_4_3_004` |
| **08** | **Liên Minh kiểm soát 2 Di Tích Cổ Đại** | ❌ **TOÀN BỘ THÀNH VIÊN LM MẤT BẢO VỆ** | ❌ Toàn bộ thành viên LM mất Đình Chiến *(Di Tích mở 10:00–18:00, không có đình chiến)* | `win_rule_desc_2_5`, `3_0_8_002`, `3_0_10_016` |
| **09** | **Chuyển sang Mùa Hạ** | ❌ **VÙNG BẢO VỆ 6 Ô BIẾN MẤT** | Đất hoang vẫn được 7h xanh; `>200` ô mất ĐC Thành Chính | `farm_type_1_desc`, `3_0_14_023` |
| **10** | **Chuyển sang Mùa Thu & Đông** | ❌ Không còn Vùng Bảo Vệ / Kim Thuẫn | ❌ Mất 7h đất hoang & mọi đình chiến — **trừ luật đánh >3h → 3.5h!** | `farm_type_0_desc`, `season_desc_3` |

> **Luật tăng tốc & đuổi quân khi giao tranh dài (`battle_rule_desc_1_2` & `1_3`):**  
> Sau **30 phút** chiến đấu → tốc độ đánh **×2**; sau **1 giờ** → tốc độ đánh **×3**. Nếu giao tranh kéo dài **> 3 giờ**, hệ thống tự động **đuổi toàn bộ quân công về thành** và cấp cho bên phòng thủ **3.5 giờ Khiên Xanh** — ngay cả trong Mùa Thu và Mùa Đông!

---

## Phần 4: Chiến Thuật Tự Bảo Vệ Toàn Diện (6 Bước + Công Trình & Chính Sách Hạng S)

### 4.1. 6 Bước Tự Bảo Vệ Hiệu Quả Nhất
1. **Khống chế 4 ngưỡng cấm kỵ đầu trận:** Nếu muốn farm yên ổn 3 ngày đầu dưới **Khiên Vàng**, tuyệt đối giữ **< 100 ô lịch sử** và **chưa gia nhập Liên Minh**. Khi dùng **Vùng Bảo Vệ 6 Ô**, giữ lãnh địa dưới ngưỡng `100 / 200 / 300` ô và **không đánh chiếm Thành Chính địch sớm** để tránh tự phá Đình Chiến Thành Chính (kéo sập luôn Vùng 6 Ô).
2. **Chọn đúng chế độ đầu trận:**
   - Chọn **Chế độ Bảo Vệ (`farm_type_1`)** nếu cần giữ an toàn tuyệt đối lõi 6 ô quanh Thành Chính suốt Mùa Xuân.
   - Chọn **Chế độ Bình Thường (`farm_type_0`)** nếu chơi chủ động và muốn dùng "tường Khiên Xanh 7h" từ đất hoang để chặn đường tiến quân địch trước Mùa Thu.
3. **Khai thác tầm đánh tối đa 5 ô (`ecode 500150`) & khung giờ 19:00–23:00:** Địch chỉ được tự do chiếm đất từ **19:00 – 23:00 giờ server** và chỉ đánh được mục tiêu cách **≤ 5 ô** (ngoài 19:00–24:00 mới đổi được Liên Minh). Hãy xây cụm **Cứ Điểm + Tháp Canh** tại cổ chai rìa vùng 6 ô trước 19:00 để ép địch phải mất thêm nhịp dựng Cứ Điểm áp sát. Tuyến **Thành Chính ↔ Cứ Điểm** chạy tốc độ ×3 gốc (tới ×6 với Chính sách `1012`).
4. **Dùng chiến thuật thủ câu giờ > 3 tiếng vào Thu & Đông:** Xoay vòng đội **Lính Khiên** (Chính sách `1050`) + quân tiếp viện từ Cứ Điểm để giữ trận thủ vượt mốc **3 giờ** → hệ thống cưỡng chế đuổi toàn bộ quân công về và tặng **3.5 giờ Khiên Xanh** hồi thương tại Y Quán!
5. **Chuẩn bị lực lượng trước khi Liên Minh lấy Di Tích thứ 2:** Ngay khi LM giữ 2 Di Tích, cả LM mất toàn bộ đình chiến — đừng để bị tập kích bất ngờ khi toàn bộ thành viên đang bỏ trống nhà.
6. **Chống bẫy Ngục Sắt địch:** Tránh đẩy tướng chủ lực đi lẻ vào tường thành / cứ điểm của đối thủ có Ngục Sắt Lv.15–20 (50% bắt giam 15–24 giờ, mất chủ lực xuyên suốt khung PvP ngày hôm sau!).

### 4.2. Bộ Công Trình & 5 Chính Sách Thủ Thành Hạng S (APK v4.6.1)

| Hạng Mục | ID APK | Chỉ Số / Hiệu Ứng Tối Đa | Vai Trò Phòng Thủ |
|:---|:---:|:---|:---|
| **Tường Thành (City Wall)** | `2000` | Lv.20: **580 HP · 79 Công** (tầm 6) | Giáp trực tiếp cho Thành Chính |
| **Đình → Tháp Canh** | `2012` / `2103` | Lv.20: **135 HP · 50 Công** → Với Policy `1019` đạt **Lv.29 = 180 HP · 68 Công** | Rỉa máu & chặn đường tiến quân cực mạnh |
| **Đồn Trại Biên Giới → Cứ Điểm** | `2013` / `2102` | Lv.20: **270 HP · 54 Công** | Bàn đạp tiếp viện tốc độ ×3–×6 & chốt chặn cổ chai |
| **Trái Tim Bảo Vệ** | `Policy 1019` | Tháp Canh **+3 / +6 / +9 cấp** (lên tới Lv.29!) | Đột phá giới hạn Lv.20 của Tháp Canh |
| **Hào Quang Bảo Vệ** | `Policy 1026` | **+15% / +20% / +30% HP tối đa** khi đánh trên lãnh địa mình | Tăng độ trâu toàn quân khi thủ sân nhà |
| **Thành Lũy Liên Phong** | `Policy 1048` | Công trình phòng thủ đánh liên tiếp 1 mục tiêu **+4% / +8% / +12% DMG**, cộng dồn **20 lần (+240% DMG)** | Nghiền nát đội tank/đập thành của địch |
| **Tinh Thông Lính Khiên** | `Policy 1050` | Toàn bộ Lính Khiên **giảm 15% / 25% / 35% sát thương nhận** | Xương sống của chiến thuật thủ câu giờ > 3 tiếng |
| **Phóng Hỏa Chi Viện** | `Policy 1012` | Tốc độ hành quân Thành Chính ↔ Cứ Điểm tăng từ ×3 lên **×4 / ×5 / ×6** | Đảo quân & cứu viện chớp nhoáng khung 19:00–23:00 |

---

## Phần 5: Cơ Chế Ngục Sắt (`Iron Prison`, ID `2017`) Toàn Tập

### 5.1. Thời Gian Giam Max & Tỉ Lệ Bắt Tướng
- **Điều kiện mở khóa:** **Tướng Điện Lv.5** (`build_2015`, yêu cầu Thành Chính Lv.8 + Binh Doanh Lv.1). Cấp tối đa của Ngục Sắt bị giới hạn theo cấp Thành Chính.
- **Tỉ lệ bắt giữ:** **50% cơ hội bắt giữ tướng địch** mỗi lần đánh bại tướng địch trong chiến đấu (`buildText.desc_2017`).
- **Thời gian giam giữ MAX (Lv.20):** **24 GIỜ (24 tiếng)**!
  - **Lv.1 – Lv.9 (+0.5 giờ/cấp):** `5h → 5.5h → 6h → 6.5h → 7h → 7.5h → 8h → 8.5h → 9h`
  - **Lv.10 – Lv.16 (+1 giờ/cấp):** `10h → 11h → 12h → 13h → 14h → 15h → 16h`
  - **Lv.17 – Lv.20 (+2 giờ/cấp):** `18h → 20h → 22h → 24h` *(bước nhảy giá trị nhất!)*

### 5.2. Ngục Sắt Có Thể Giam Giữ Tối Đa Bao Nhiêu Tướng?
**Kết luận từ APK v4.6.1: KHÔNG CÓ GIỚI HẠN SỐ Ô CỐ ĐỊNH (DANH SÁCH CUỘN KHÔNG GIỚI HẠN).**  
Được chứng minh bằng **4 bằng chứng độc lập** trong mã nguồn APK:
1. **`buildAttr.json` (`2017001`–`2017020`):** Cả 20 cấp chỉ có duy nhất **effect `64`** (thời gian giam theo giờ) — hoàn toàn không có thuộc tính sức chứa (slot cap).
2. **`view/build/BuildPrisonPnl.prefab`:** UI Ngục Sắt hiển thị tù binh bằng một `cc.ScrollView` cuộn dọc vô hạn (`hero_sv`) kèm bộ đếm tổng (`count`) — không hề có mảng ô cố định hay giao diện kiểu `x / max`.
3. **`ecode.json` (237 mã lỗi server):** Chỉ có mã `500273` (*"Tướng đang bị giam"*) — **không có** bất kỳ mã lỗi "Ngục Sắt đã đầy" nào.
4. **`ui.json` & `toast.json`:** Không tồn tại chuỗi thông báo giới hạn số lượng tướng giam. Trên thực tế, số tướng giam cùng lúc chỉ bị giới hạn gián tiếp bởi số tướng địch bạn đánh bại được trong khung 5h–24h trước khi họ tự được thả.

### 5.3. Vòng Đời Giam Giữ & 4 Cách Thoát Khỏi Ngục Sắt (Mermaid Flowchart)

```mermaid
flowchart LR
    A["Đánh bại tướng địch<br/>trong chiến đấu PvP"] --> B{"Tỉ lệ bắt 50%<br/>(desc_2017)"}
    B -- "50% Trượt" --> C["Tướng địch về<br/>Tướng Điện"]
    B -- "50% Bắt được" --> D["GIAM TẠI NGỤC SẮT<br/>5h (Lv.1) → 24h (Lv.20)<br/>Khóa ra trận (ecode 500273)<br/>Danh sách ∞ slot"]
    D --> E1["1. Hết thời gian giam<br/>Tự trả về Tướng Điện (message_117)"]
    D --> E2["2. Kẻ giam thất thủ Thành Chính / bị loại<br/>Bất kỳ ai hạ cũng tự do ngay (mailText 100056)"]
    D --> E3["3. Thương lượng thả sớm<br/>Chat trực tiếp (chat_be) → Kẻ giam bấm Thả sớm"]
    D --> E4["4. Chủ tướng bị loại khỏi trận<br/>Tướng bị giam tự biến mất (mailText 100057)"]
```

#### Chuyện Gì Xảy Ra Khi Người Giam Giữ Bị Đánh Bại?
- **Chỉ thua giao tranh ngoài bản đồ (mất quân, mất đất thường / Cứ Điểm — Thành Chính vẫn còn):** Tướng bị giam **KHÔNG được thả**, vẫn tiếp tục đếm ngược bình thường trong Ngục Sắt.
- **Bị đánh chiếm Thành Chính hoặc bị loại khỏi trận:** Toàn bộ tướng bị người đó giam giữ **ĐƯỢC TỰ DO NGAY LẬP TỨC** và quay về Tướng Điện của chủ sở hữu. Hệ thống gửi thư **`mailText 100056` ("Thả tướng sớm")**:
  > *"Người chơi `0` đã bị loại, Tướng `1` của bạn đã được tự do, hãy đến Tướng Điện kiểm tra."*
- **Bất kỳ ai hạ Thành Chính kẻ giam cũng cứu được tướng:** Dù là chính bạn, đồng minh hay người chơi thứ 3 đánh sập Thành Chính kẻ giam, tù binh đều được trả tự do — **không có cơ chế "cướp tù binh"** sang Ngục Sắt của bên thứ 3 (APK chỉ có đúng 3 thư Ngục Sắt: `100055` thả sớm thủ công, `100056` kẻ giam bị loại → tướng được tự do, `100057` chủ tướng bị loại → tướng bị giam tiêu tán).

### 5.4. Bảng Chi Tiết Ngục Sắt Lv.0 → Lv.20 (Giam Giữ, Gỗ, Đá, Thời Gian & Ngưỡng Kho)

| Bậc Nâng | Thời Gian Giam | Bước Tăng | Gỗ | Đá | TG Xây (0%) | Giảm 20% | Giảm 40% | Giảm 60% | Điều Kiện / Ngưỡng Kho Tối Thiểu |
|:---:|:---:|:---:|---:|---:|---:|---:|---:|---:|:---|
| **Lv.0 → 1** | **5h** | Gốc | 248 | 303 | 5m 50s | 4m 40s | 3m 30s | 2m 20s | Yêu cầu **Tướng Điện Lv.5** (Thành Chính Lv.8 + Binh Doanh Lv.1) |
| **Lv.1 → 2** | **5.5h** | +0.5h | 288 | 352 | 7m 50s | 6m 16s | 4m 42s | 3m 8s | 1× Kho Lv.1 (1,500) |
| **Lv.2 → 3** | **6h** | +0.5h | 337 | 411 | 10m 10s | 8m 8s | 6m 6s | 4m 4s | 1× Kho Lv.1 (1,500) |
| **Lv.3 → 4** | **6.5h** | +0.5h | 396 | 483 | 13m | 10m 24s | 7m 48s | 5m 12s | 1× Kho Lv.1 (1,500) |
| **Lv.4 → 5** | **7h** | +0.5h | 468 | 571 | 16m 30s | 13m 12s | 9m 54s | 6m 36s | 1× Kho Lv.1 (1,500) |
| **Lv.5 → 6** | **7.5h** | +0.5h | 556 | 680 | 20m 50s | 16m 40s | 12m 30s | 8m 20s | 1× Kho Lv.1 (1,500) |
| **Lv.6 → 7** | **8h** | +0.5h | 666 | 814 | 26m 10s | 20m 56s | 15m 42s | 10m 28s | 1× Kho Lv.1 (1,500) |
| **Lv.7 → 8** | **8.5h** | +0.5h | 803 | 982 | 33m | 26m 24s | 19m 48s | 13m 12s | 1× Kho Lv.1 (1,500) |
| **Lv.8 → 9** | **9h** | +0.5h | 976 | 1,193 | 41m 30s | 33m 12s | 24m 54s | 16m 36s | 1× Kho Lv.1 (1,500) |
| **Lv.9 → 10** | **10h** | +1h | 1,196 | 1,461 | 52m 20s | 41m 52s | 31m 24s | 20m 56s | 1× Kho Lv.1 (1,500) |
| **Lv.10 → 11** | **11h** | +1h | 1,477 | 1,805 | 1h 6m | 52m 56s | 39m 42s | 26m 28s | 1× Kho Lv.2 (3,100) |
| **Lv.11 → 12** | **12h** | +1h | 1,840 | 2,248 | 1h 24m | 1h 7m | 50m 24s | 33m 36s | 1× Kho Lv.2 (3,100) |
| **Lv.12 → 13** | **13h** | +1h | 2,311 | 2,825 | 1h 47m | 1h 25m | 1h 4m | 42m 52s | 1× Kho Lv.2 (3,100) |
| **Lv.13 → 14** | **14h** | +1h | 2,929 | 3,580 | 2h 17m | 1h 50m | 1h 22m | 55m | 1× Kho Lv.3 (4,700) |
| **Lv.14 → 15** | **15h** | +1h | 3,744 | 4,577 | 2h 57m | 2h 22m | 1h 46m | 1h 11m | 1× Kho Lv.3 (4,700) |
| **Lv.15 → 16** | **16h** | +1h | 4,829 | 5,902 | 3h 50m | 3h 4m | 2h 18m | 1h 32m | 1× Kho Lv.4 (6,400) |
| **Lv.16 → 17** | **18h** | +2h | 6,282 | 7,678 | 5h 2m | 4h 1m | 3h 1m | 2h 0m | 1× Kho Lv.5 (8,200) |
| **Lv.17 → 18** | **20h** | +2h | 8,244 | 10,075 | 6h 38m | 5h 18m | 3h 59m | 2h 39m | 1× Kho Lv.7 (11,900) hoặc 2× Kho Lv.5 (16,400) |
| **Lv.18 → 19** | **22h** | +2h | 10,911 | 13,336 | 8h 49m | 7h 3m | 5h 17m | 3h 31m | 1× Kho Lv.8 (13,900) hoặc 2× Kho Lv.5 (16,400) |
| **Lv.19 → 20** | **24h** | +2h | 14,566 | 17,802 | 11h 49m | 9h 27m | 7h 5m | 4h 43m | 1× Kho Lv.10 (18,100) hoặc 2× Kho Lv.6 (20,000) |
| **TỔNG 0 → 20** | **24h MAX** | — | **63,067** | **77,078** | **49h 30m** | **39h 36m** | **29h 42m** | **19h 48m** | **Max 1 bậc: 17,802 Đá (Kho Lv.10)** |

> **Lưu ý quan trọng:** Ngục Sắt là công trình **tốn tài nguyên và xây lâu nhất toàn thành** (`63,067 Gỗ + 77,078 Đá = 140,145`, tổng `49h 30m` ở 0%). Bước **Lv.19 → 20** tốn tới **17,802 Đá**, bắt buộc phải chuẩn bị **1× Kho Lv.10 (18,100)** hoặc **2× Kho Lv.6 (20,000)** mới đủ sức chứa để bấm nâng!
