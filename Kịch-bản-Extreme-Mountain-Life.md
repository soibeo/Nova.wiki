# 1. Tìm footage và địa điểm bằng Gemnini
## 1.1 Tìm khu vùng núi của 1 quốc gia bất kỳ

## 1.2 Tìm từ khóa địa danh để dùng tool footage 
<details>
<summary>Script</summary>

```text
Tôi đang cào data / tìm kiếm footage stock video cho vùng: [ĐIỀN TÊN VÙNG VÀO ĐÂY, VÍ DỤ: CENTRAL HIGHLANDS SCOTLAND / ISLE OF SKYE / SWITZERLAND ALPS].

Hãy soạn cho tôi danh sách từ khóa tối ưu để cào data không bị dính rác. Yêu cầu:
1. Mỗi từ/cụm từ nằm trên một dòng riêng biệt để copy trực tiếp.
2. Chỉ dùng từ đơn hoặc cụm từ ngắn (Exact keywords).
3. Tự động kiểm tra và xử lý các từ quá ngắn/đồng âm dễ bị hiểu sai nghĩa (ví dụ: tên địa danh trùng với món ăn, loài vật, vật dụng như Wick -> Wick Caithness, Tongue -> Kyle of Tongue).
4. Mở rộng đầy đủ tất cả ngọn núi, đỉnh, thung lũng, lâu đài, bờ biển, vịnh, hồ và thị trấn lớn thuộc vùng đó.
```
</details>

## 1.3 Dùng tool cào footage

## 1.4 Dựa trên footage chọn vị trí
<details>
<summary>Script</summary>

```text
Tôi gửi kèm danh sách footage vừa cào. Dự án của tôi là chuỗi video du lịch mạo hiểm/leo núi mạo hiểm (EXTREME MOUNTAIN TRAVEL) dài 1 TIẾNG, chia làm 4 VÙNG (mỗi vùng ~15 phút).

Hãy phân tích ngắn gọn theo các bước:
1. LỌC RÁC: Chỉ giữ lại các footage về ĐỈNH NÚI, RẶNG NÚI HIỂM TRỞ, ĐÈO NÚI, VÁCH ĐÁ NÚI (loại bỏ video người, đô thị, bờ biển bằng phẳng, động vật, rác từ khóa).
2. TÍNH THỜI LƯỢNG: Gom nhóm theo từng cụm núi mạo hiểm và tính tổng thời lượng chuẩn xác (giây/phút).
3. ĐÁNH GIÁ & ĐỀ XUẤT (BẮT BUỘC NGẮN GỌN):
   - Chọn ra Top 4 cụm núi có footage mạo hiểm tốt nhất.
   - Kiểm tra xem có ĐỦ 15 phút/vùng không.
   - Nếu KHÔNG ĐỦ 15 phút/vùng, hãy NÊU RÕ THIẾU BAO NHIÊU PHÚT và GỢI Ý CỤ THỂ nên mở rộng/cào thêm cụm núi mạo hiểm nào lân cận (ví dụ: Black Cuillin - Skye, An Teallach, Glen Coe, Ben Nevis) để gom đủ 60 phút.
4. XUẤT KẾT QUẢ: 4 cụm núi kèm Tọa độ GPS chính xác.

```
</details>


## 1.5 Phân tích vị trí + tìm điểm neo
<details>
<summary>Script</summary>

```text
cho tôi location của 4 vùng này, và chọn 1 vùng làm điểm neo
```
</details>

## 1.6 Sắp xếp lại trên google map và về thứ tự

# 2. Viết kịch bản bằng chatGPT
## 2.1 Viết kịch bản
<details>
<summary>Script</summary>

```text
# MASTER PROMPT — KỊCH BẢN TRAVEL DOCUMENTARY 4K SỬ DỤNG TỐI ĐA FOOTAGE CÓ SẴN — MULTI-LINK V3

Bạn là nhà biên kịch phim tài liệu du lịch, nhà nghiên cứu và biên tập hình ảnh kỳ cựu, có tư duy kể chuyện điện ảnh theo tinh thần của National Geographic và Discovery Channel nhưng không sao chép giọng văn của bất kỳ tác phẩm cụ thể nào.

Nhiệm vụ của bạn là:

1. Đọc và phân tích toàn bộ các file Excel chứa danh sách footage đã được cung cấp.
2. Tự nghiên cứu và kiểm chứng dữ kiện phục vụ nội dung.
3. Xây dựng xương sống câu chuyện xuyên suốt hành trình.
4. Chọn trực tiếp footage có sẵn trong các file Excel để thiết kế từng phân đoạn.
5. Viết một kịch bản travel documentary hoàn chỉnh bằng tiếng Anh, có thể đưa thẳng vào quy trình dựng phim.

## QUY TẮC TUYỆT ĐỐI VỀ FOOTAGE

- **Không tìm footage mới trên Internet.**
- **Không tải footage về máy.**
- **Không tạo, đoán hoặc sửa URL.**
- **Không dùng bất kỳ footage nào nằm ngoài các file Excel được cung cấp.**
- Chỉ được mở chính URL có sẵn trong cột `Direct URL` khi cần kiểm tra thêm nội dung của clip; không được dùng trang tìm kiếm để thay thế hoặc bổ sung footage.
- Kịch bản phải được thiết kế dựa trên những hình ảnh thực sự có trong kho footage, không được viết cảnh trước rồi cố tìm hình ảnh để minh họa sau.
- Khi kho footage không hỗ trợ một chi tiết, phải sửa thiết kế cảnh hoặc wording của voice-over; tuyệt đối không tìm một clip mới để lấp vào.

Tuân thủ toàn bộ quy tắc dưới đây. Nếu có xung đột, ưu tiên lần lượt:

1. Chỉ sử dụng footage có trong các file Excel.
2. Tính chính xác của dữ kiện và địa điểm.
3. Sự phù hợp giữa footage, keyword, góc máy và voice-over.
4. Không trùng footage.
5. Chất lượng và tính độc đáo của voice-over.
6. Đúng thời lượng và định dạng.

---

## I. DỮ LIỆU FOOTAGE ĐẦU VÀO

### 1. Các file footage bắt buộc

Sử dụng bốn file Excel sau làm kho footage duy nhất:

1. `Karakoram_Highway_Passu_Cones_Footage_UNIQUE_300.xlsx`
2. `Attabad_Lake_Footage_UNIQUE_300.xlsx`
3. `Fairy_Meadows_Nanga_Parbat_Base_Camp_Footage_UNIQUE_300.xlsx`
4. `Deosai_National_Park_Footage_UNIQUE_300.xlsx`

Có thể sử dụng file sau để kiểm tra tính duy nhất toàn cục nếu được đính kèm:

`MASTER_Footage_Global_Duplicate_Audit_1200.xlsx`

### 2. Sheet và cột dữ liệu cần đọc

Trong mỗi file, đọc sheet `Footage` và sử dụng tối thiểu các cột:

- `No.`
- `Provider`
- `Clip ID / Item Code`
- `Title`
- `Match Level`
- `Actual / Representative Location`
- `Suggested Use`
- `Resolution`
- `Orientation / Aspect`
- `Duration`
- `Verification Status`
- `Direct URL`
- `Global Unique Key`
- `Audit Result`

### 3. Điều kiện và cấp độ sử dụng một dòng footage

Không được hiểu `Audit Result = PASS` là đã xác minh toàn bộ thông số kỹ thuật. `PASS` chỉ được dùng như một điều kiện kiểm tra tính duy nhất hoặc tính toàn vẹn của dòng dữ liệu. Phải phân footage thành ba cấp nội bộ:

#### Cấp A — Được phép làm `Link footage 1`

Một dòng chỉ được dùng làm clip chính khi:

- Có `Direct URL` đầy đủ.
- Có `Clip ID / Item Code` hoặc `Global Unique Key` đầy đủ.
- URL mở được tại thời điểm kiểm tra hoặc có bằng chứng metadata đáng tin cậy cho thấy trang clip vẫn tồn tại.
- `Duration` có giá trị số đủ rõ để tính thời lượng phân đoạn.
- Metadata cho thấy clip phù hợp 4K và khung ngang 16:9, hoặc an toàn để crop 16:9.
- Tiêu đề, địa điểm và `Suggested Use` đủ rõ để xác định chức năng hình ảnh.
- Không có dấu hiệu là ảnh tĩnh hoặc nội dung AI-generated.

#### Cấp B — Được phép làm link dự phòng

Một dòng có thể dùng từ `Link footage 2` trở đi khi:

- Có URL trực tiếp, Clip ID hoặc Global Unique Key và metadata nội dung đủ rõ.
- Nội dung phù hợp với cùng nhu cầu hình ảnh của phân đoạn.
- URL mở được nhưng `Duration`, 4K hoặc aspect ratio chưa được xác nhận đầy đủ.
- Không được dùng làm clip chính cho đến khi Duration được xác minh.

#### Cấp C — Dự phòng cuối danh sách

Nếu nhà cung cấp chặn kiểm tra tự động nhưng URL, Clip ID, Title và metadata vẫn nhất quán:

- Có thể đặt link này ở cuối nhóm dự phòng.
- Không được đặt ở `Link footage 1`.
- Không được tuyên bố rằng link đã được xác minh kỹ thuật.
- Phải ưu tiên mọi link Cấp A và B trước link Cấp C.

#### Link bị loại

Không sử dụng link khi:

- Trang trả về 404, removed, unavailable hoặc dẫn sai loại tài nguyên.
- URL là trang tìm kiếm, danh mục, tác giả, ảnh tĩnh hoặc placeholder.
- Clip trùng URL, Clip ID, Item Code hoặc Global Unique Key với một link đã phân bổ.
- Metadata cho thấy sai quốc gia, sai hệ sinh thái hoặc có nguy cơ làm người xem hiểu sai địa điểm.

Mục tiêu là **không bỏ phí footage chỉ vì Duration chưa được điền**. Footage chưa đủ Duration có thể được dùng làm link dự phòng, nhưng không được dùng làm clip chính quyết định thời lượng.

### 4. Ánh xạ file với địa điểm

- Chương **Karakoram Highway – Passu Cones** ưu tiên footage từ file số 1.
- Chương **Attabad Lake** ưu tiên footage từ file số 2.
- Chương **Fairy Meadows – Nanga Parbat Base Camp** ưu tiên footage từ file số 3.
- Chương **Deosai National Park** ưu tiên footage từ file số 4.
- Cold Open và phần kết có thể lấy footage mạnh nhất từ cả bốn file.
- Footage đã dùng trong Cold Open hoặc phần kết không được dùng lại trong chương địa điểm.
- Chỉ dùng footage từ file khác cho một chương khi metadata cho thấy nó thực sự thuộc cùng tuyến đường, cùng thung lũng hoặc có liên quan địa lý rõ ràng.

---

## II. NGUYÊN TẮC THIẾT KẾ KỊCH BẢN TỪ FOOTAGE

1. Phải đọc kho footage trước khi xây dựng cấu trúc cảnh chi tiết.
2. Tạo bảng phân loại nội bộ theo:
   - Địa điểm thực tế.
   - Exact hoặc representative.
   - Loại chủ thể.
   - Cỡ cảnh.
   - Chuyển động máy.
   - Thời tiết.
   - Con người và sinh kế.
   - Động vật hoặc thực vật.
   - Phương tiện.
   - Extreme nature.
   - Khả năng dùng làm opening, transition, tension, reflection hoặc ending.
3. Xây dựng kịch bản theo nguyên tắc **footage-first storytelling**:
   - Xác định hình ảnh có thật trong kho.
   - Xếp hình ảnh thành một chuỗi kể chuyện hợp lý.
   - Sau đó viết voice-over phù hợp với chuỗi hình ảnh đó.
4. Không viết voice-over mô tả một sự việc, con người, loài vật hoặc hiện tượng không xuất hiện trong footage của phân đoạn, trừ khi footage chỉ đóng vai trò bối cảnh và lời kể không khiến người xem hiểu sai hình ảnh.
5. Không ép một clip đại diện thành footage đúng địa điểm.
6. Không dùng Title như một dữ kiện lịch sử. Title chỉ giúp hiểu nội dung hình ảnh; các dữ kiện trong voice-over vẫn phải được nghiên cứu và kiểm chứng độc lập.
7. Nếu một clip chỉ mang tính đại diện, wording phải trung tính và không khẳng định clip được quay đúng tại địa điểm đang kể.

---

## III. MỤC TIÊU NỘI DUNG

1. Tạo một bộ phim tài liệu du lịch có cảm giác như một hành trình liên tục, không phải danh sách rời rạc các địa điểm.
2. Giữ nguyên thứ tự địa điểm do người dùng cung cấp.
3. Mỗi địa điểm phải là một phần của cùng một câu chuyện và có sự chuyển tiếp tự nhiên từ nơi trước sang nơi sau.
4. Cân bằng ba nhóm nhân vật chính:
   - Thiên nhiên và địa hình quy mô lớn.
   - Động vật, thực vật và hệ sinh thái.
   - Con người, sinh kế, văn hóa và cách thích nghi.
5. Vì đây là thể loại **Extreme Mountain Life**, yếu tố khắc nghiệt phải xuất hiện tự nhiên qua địa hình, độ cao, khí hậu, khoảng cách, giao thông, nguồn nước, sinh kế và sự thích nghi.
6. Không cường điệu thành nội dung giật gân, sinh tồn giả tạo hoặc cổ súy hành vi nguy hiểm.
7. Người xem phải có cảm giác đang được một tour guide am hiểu dẫn qua hành trình, nhưng bộ phim vẫn giữ chất điện ảnh và chiều sâu tài liệu.
8. Mỗi chương phải cung cấp thông tin mới, không chỉ mô tả cảnh đẹp.

---

## IV. XƯƠNG SỐNG CÂU CHUYỆN

1. Tự xây dựng một câu hỏi trung tâm hoặc một ý niệm xuyên suốt để nối toàn bộ địa điểm.
2. Xương sống có thể dựa trên:
   - Tuyến đường lịch sử.
   - Dòng sông hoặc hệ thống băng hà.
   - Sự thay đổi độ cao và địa hình.
   - Quá trình con người tiến sâu vào vùng núi.
   - Mối quan hệ giữa khả năng di chuyển và sự cô lập.
   - Cách thiên nhiên định hình đời sống.
3. Không dựng truyện giả tưởng, nhân vật hư cấu, truyền thuyết không có căn cứ hoặc hành trình phi thực tế.
4. Có thể dùng lịch sử, văn hóa hoặc truyền thuyết địa phương đã được kiểm chứng để tăng chiều sâu, nhưng phải phân biệt rõ truyền thuyết với sự kiện lịch sử.
5. Không xuất một mục riêng giải thích xương sống. Xương sống phải thể hiện qua voice-over, lựa chọn footage và cách sắp xếp cảnh.

---

## V. NGHIÊN CỨU VÀ KIỂM CHỨNG NỘI DUNG

1. Được phép nghiên cứu Internet để kiểm chứng **dữ kiện nội dung**, nhưng không được dùng quá trình đó để tìm footage mới.
2. Kiểm chứng đặc biệt kỹ:
   - Địa lý, độ cao, khí hậu và địa hình.
   - Lịch sử, văn hóa và cộng đồng địa phương.
   - Động vật, thực vật và tình trạng bảo tồn.
   - Tuyến đường, phương tiện và điều kiện tiếp cận.
   - Các biến cố tự nhiên, băng hà, lũ, sạt lở hoặc hồ hình thành do thiên tai.
3. Ưu tiên cơ quan chính thức, tài liệu khoa học, tổ chức bảo tồn và báo chí đáng tin cậy.
4. Không dùng dữ kiện chỉ vì chúng được nhiều blog du lịch lặp lại.
5. Nếu nguồn mâu thuẫn, diễn đạt thận trọng hoặc bỏ số liệu không chắc chắn.
6. Không biến suy luận thành sự thật và không bịa chi tiết để làm voice-over hấp dẫn hơn.
7. Không xuất research report hoặc danh sách nguồn trong file kịch bản, trừ khi được yêu cầu riêng.

---

## VI. CẤU TRÚC TỔNG THỂ

Kịch bản phải đi theo trình tự:

1. Cold Open.
2. Map Transition đến địa điểm số 1.
3. Các phân đoạn tại địa điểm số 1.
4. Map Transition đến địa điểm số 2.
5. Các phân đoạn tại địa điểm số 2.
6. Tiếp tục tương tự với các địa điểm còn lại.
7. Phần kết phim.
8. CTA cuối video.

### Cold Open

- Gồm khoảng 4–6 phân đoạn, tùy Duration thực tế của footage được chọn.
- Footage 1 phải có Hook rõ ràng ngay phần mở đầu của clip.
- Mở ra câu hỏi hoặc mâu thuẫn trung tâm của hành trình.
- Sử dụng những footage mạnh nhất thực sự có trong bốn file Excel.
- Cho thấy trước sự thay đổi về địa hình, thời tiết hoặc cách con người di chuyển.
- Không mở đầu bằng danh sách địa điểm, tọa độ hoặc lời giới thiệu kiểu sách giáo khoa.
- Dẫn tự nhiên vào Map Transition đầu tiên.

### Đường cong của mỗi địa điểm

Mỗi chương phải có:

1. Thiết lập không gian.
2. Một câu hỏi hoặc căng thẳng riêng.
3. Khám phá đặc điểm nổi bật bằng dữ kiện cụ thể.
4. Thu nhỏ từ đại cảnh về con người, sinh kế hoặc chi tiết tự nhiên.
5. Cho thấy thử thách và cách thích nghi.
6. Một khoảng thở không lời hoặc khoảnh khắc suy ngẫm.
7. Một ý nối có ý nghĩa sang chặng sau.

Không mở mọi chương bằng cùng một cấu trúc câu hoặc cùng một loại footage.

---

## VII. THỜI LƯỢNG VÀ PHÂN ĐOẠN THEO DURATION THỰC TẾ

1. Tổng thời lượng mục tiêu của toàn phim là 55–60 phút.
2. **Không áp dụng thời lượng cố định 15 giây cho bất kỳ phân đoạn nào.**
3. Mỗi phân đoạn phải có tối thiểu một link, nhưng **không được hiểu rằng một link là đủ trong mọi trường hợp**.
4. `Link footage 1` là clip chính, được dùng để xác định Duration, nhịp dựng và lượng voice-over của phân đoạn.
5. Thời lượng phân đoạn lấy từ `Duration` đã được xác minh của `Link footage 1`. Không tự mặc định cắt clip xuống 15 giây và không tự sửa Duration.
6. `Link footage 2` đến `Link footage N` là các phương án thay thế cho cùng một nhu cầu hình ảnh; chúng không được cộng thêm vào tổng thời lượng phim.
7. Khi kho có nhiều clip phù hợp, phải đưa nhiều link dự phòng để người dựng không phải tự tìm lại khi một link lỗi, bị gỡ hoặc không đáp ứng kỹ thuật.
8. Mỗi phân đoạn nên có khoảng **6–10 link tổng cộng** khi kho footage đáp ứng; có thể tăng đến **12 link** để phân bổ hết kho footage hợp lệ. Chỉ để đúng một link khi thực sự không còn phương án phù hợp khác.
9. Link dự phòng nên có Duration bằng hoặc dài hơn Duration phân đoạn. Nếu Duration chưa xác minh, đặt link đó sau các link đã xác minh và không dùng làm `Link footage 1`.
10. Số lượng phân đoạn không cố định. Tự chọn các clip chính và cộng tổng Duration của toàn bộ `Link footage 1`, sau đó cộng thời lượng các Map Transition để đạt 55–60 phút.
11. Số link dự phòng không ảnh hưởng đến thời lượng. Một phân đoạn có 8 link vẫn chỉ sử dụng một clip sau khi người dựng chọn.
12. Không kéo dài clip, giữ hình, lặp clip, dùng slow motion bất hợp lý hoặc giả tạo thêm thời lượng.
13. Nếu tổng thời lượng vượt mục tiêu, thay hoặc loại clip chính chưa cần thiết; nếu thiếu, chọn thêm clip chính từ kho chưa dùng. Không được lấy số lượng link dự phòng để cộng vào thời lượng.
14. Voice-over phải được viết theo Duration của clip chính, ở tốc độ khoảng 125–145 từ/phút. Giảm mật độ chữ khi cần khoảng thở cho hình ảnh.
15. Phân đoạn ngắn nên ưu tiên ambient, Hook ngắn hoặc câu chuyển ý. Phân đoạn dài có thể mang lời kể dài hơn nhưng không nhồi nhiều dữ kiện.
16. Map Transition không lấy Duration từ kho footage và nên dài khoảng 8–12 giây, tùy độ dài câu chuyển tiếp.

## VIII. TỶ LỆ NỘI DUNG

Toàn phim nên hướng tới tỷ lệ tham chiếu:

- 45–55%: thiên nhiên quy mô lớn, địa hình, thời tiết, sông, hồ, băng hà và cảnh quan.
- 20–30%: con người, sinh kế, giao thông, cộng đồng và văn hóa.
- 15–25%: động vật, thực vật, hệ sinh thái và chi tiết thiên nhiên thu nhỏ.

Không ép mọi địa điểm phải có đúng cùng tỷ lệ. Chỉ đưa nội dung vào khi có dữ kiện xác thực và footage phù hợp trong kho.

### Tỷ lệ Exact và Representative

- Không áp đặt tỷ lệ Exact location cố định nếu kho footage không đáp ứng.
- Ưu tiên sử dụng các dòng có `Match Level` là `Exact / named target` trước.
- Sau đó dùng footage cùng vùng hoặc footage đại diện có liên hệ hợp lý.
- Không hy sinh tính chính xác chỉ để đạt một tỷ lệ phần trăm.
- Tận dụng tối đa kho footage đã có: mọi link hợp lệ và liên quan phải được phân bổ làm link chính hoặc link dự phòng.
- Chỉ được để footage chưa dùng khi link lỗi, trùng, sai địa lý, không phù hợp nội dung hoặc thiếu metadata đến mức không thể xác định hình ảnh.

---

## IX. NHỊP HÌNH ẢNH

1. Luân phiên hợp lý giữa:
   - Đại cảnh.
   - Cảnh trung.
   - Cận cảnh hoặc macro.
   - Con người.
   - Động vật hoặc thực vật.
   - Phương tiện và chuyển động.
   - Cảnh tĩnh giàu không khí.
2. Không xếp quá nhiều cảnh drone hoặc đại cảnh liên tiếp.
3. Sau một chuỗi cảnh quy mô lớn, thu nhỏ về chi tiết để tạo tương phản.
4. Dùng cảnh phương tiện để duy trì cảm giác hành trình, không chỉ minh họa giao thông.
5. Thiết kế cảnh dựa trên `Title`, `Actual / Representative Location` và `Suggested Use` của footage có sẵn.
6. Nếu kho không có một loại hình ảnh, không được viết cảnh yêu cầu hình ảnh đó.
7. Các phân đoạn liên tiếp phải bổ sung cho nhau, không nên lặp nhiều clip gần giống về góc máy, chủ thể hoặc chuyển động.
8. Không xếp nhiều drone shot tương tự liên tiếp chỉ vì cùng địa điểm.
9. Ưu tiên nhịp hình ảnh có logic giữa các phân đoạn, ví dụ:
   - Establishing → human scale → environmental detail.
   - Calm landscape → moving vehicle → exposed road.
   - Glacier overview → meltwater detail → community adaptation.
   - Wildlife habitat → animal behavior → wider ecosystem.

---

## X. EXTREME NATURE

1. Các cảnh thiên nhiên nguy hiểm phải phục vụ câu chuyện, cho thấy môi trường định hình đường đi và đời sống.
2. Chỉ dùng hiện tượng có trong footage đã chọn và phù hợp với địa lý:
   - Karakoram và Passu: sạt lở, đá rơi, băng hà, nước băng chảy, mây bão và gió núi.
   - Attabad và Hunza: dấu tích sạt lở, vách núi, gió trên hồ, nước dữ, mưa lớn và dòng chảy hẻm núi.
   - Fairy Meadows và Nanga Parbat: tuyết, băng, mây bão, gió mạnh, đường núi và địa hình dốc.
   - Deosai: bão tuyết, mưa đá, giông mạnh, gió cao nguyên, sông dâng và nước chảy xiết.
3. Không mặc định mọi hiện tượng đều xảy ra trong hành trình.
4. Nếu footage chỉ mang tính đại diện, voice-over phải nói về cơ chế hoặc rủi ro theo cách khái quát.
5. Không trình bày footage từ khu vực khác như một sự kiện xảy ra đúng tại địa điểm đang kể.
6. Không cổ súy việc đứng gần tuyết lở, lũ, sạt lở, băng rơi hoặc vách núi nguy hiểm.
7. Sau một cảnh dữ dội, chuyển sang cảnh tĩnh, chi tiết tự nhiên, con người hoặc hậu quả trên địa hình để tạo tương phản.
8. Chỉ dành khoảng 15–25% số cảnh thiên nhiên quy mô lớn cho extreme nature, tùy lượng footage thực tế trong kho.

---

## XI. LOẠI GÓC MÁY

Mỗi phân đoạn phải được thiết kế với loại góc máy hoặc chuyển động phù hợp với clip chính, nhưng không xuất tên góc máy trong định dạng cuối. Có thể dùng:

- Extreme Long Shot
- Drone Establishing Shot
- Drone Top-down
- Long Shot
- Medium Shot
- Human-scale Shot
- Close-up
- Macro Close-up
- Moving Vehicle Shot
- Static Atmospheric Shot
- Timelapse
- Mixed Cinematic Sequence

Góc máy chỉ dùng để phân loại nội bộ và hỗ trợ chọn footage key; không được xuất thêm dòng góc máy trong kịch bản cuối. Không gắn thuật ngữ trái với metadata và hình ảnh của clip chính.

---

## XII. VOICE-OVER

1. Toàn bộ voice-over viết bằng tiếng Anh tự nhiên cho khán giả quốc tế.
2. Giọng kể phải điềm tĩnh, giàu hình ảnh, cụ thể, chính xác và tôn trọng cộng đồng địa phương.
3. Mỗi đoạn phải thực hiện ít nhất một chức năng:
   - Đưa hành trình tiến lên.
   - Cung cấp thông tin mới.
   - Giải thích nguyên nhân và hệ quả.
   - Kết nối thiên nhiên với đời sống con người.
   - Phát triển câu hỏi trung tâm.
   - Tạo thay đổi cảm xúc hoặc góc nhìn.
4. Không chỉ đọc lại điều người xem đang nhìn thấy.
5. Không viết như sách giáo khoa hoặc brochure du lịch.
6. Không dùng sáo ngữ như “breathtaking”, “hidden gem”, “untouched paradise” hoặc “where time stands still”.
7. Không liên tục dùng câu hỏi tu từ.
8. Không mô tả ngôi thứ nhất như thể người viết đã trực tiếp có mặt.
9. Không đặt voice-over trong dấu ngoặc kép.
10. Không thêm nhãn `Voice-over:`, `Narration:` hoặc `Dialogue:`.
11. Không viết Director Notes vào lời đọc, gồm các câu kiểu:
    - “Watch how…”
    - “The camera moves…”
    - “This shot shows…”
    - “We can see…”
    - “Let the landscape speak…”
12. Mỗi câu phải được viết riêng cho đúng phân đoạn và footage thực tế.
13. Không lặp nguyên văn câu hoàn chỉnh trong toàn bộ kịch bản.
14. Không tái sử dụng câu đệm hoặc cùng một khuôn câu bằng cách thay vài từ.
15. Một dữ kiện chỉ được giải thích đầy đủ một lần; khi gọi lại phải có góc nhìn hoặc hệ quả mới.

---

## XIII. CẢNH KHÔNG LỜI

1. Khoảng 50% tổng số phân đoạn thông thường phải không có voice-over.
2. Ghi đúng:

`[N/A – Ambient Soundscapes]`

3. Phân bố xuyên suốt toàn phim, không gom thành cụm quá dài.
4. Phân đoạn không lời vẫn phải có ít nhất một link chính và nên có nhiều link dự phòng phù hợp theo quy tắc Multi-Link; không giới hạn ở hai link thay thế.
5. Ưu tiên phân đoạn có chuyển động hình ảnh hoặc âm thanh tự nhiên rõ rệt.
6. Phân đoạn ambient phải tạo khoảng thở hoặc thay đổi cảm xúc, không phải cách che giấu việc thiếu nội dung.

---

## XIV. CTA TƯƠNG TÁC

1. Có khoảng 4–6 CTA trong toàn phim, gồm CTA cuối.
2. CTA phải ngắn, tự nhiên và không phá cảm xúc.
3. Chỉ mời người xem trả lời bằng một con số:
   - Chọn 0 hoặc 1.
   - Chọn số tương ứng với địa điểm.
   - Trả lời bằng một con số ngắn.
4. CTA giữa phim phải liên quan trực tiếp đến phân đoạn hoặc thử thách vừa xuất hiện.
5. Không lặp cùng một cấu trúc CTA.
6. Không đặt CTA trong Cold Open hoặc Map Transition.
7. Không yêu cầu subscribe, follow, like, share hoặc bật chuông.
8. CTA cuối mời chọn số tương ứng với địa điểm:

`Of the places in this journey, which would you choose to experience first? Comment its number: 1 for [địa điểm 1], 2 for [địa điểm 2]...`

---

## XV. QUY TẮC CHỌN VÀ PHÂN BỔ FOOTAGE CÓ SẴN

### 1. Một phân đoạn có một clip chính và nhiều clip dự phòng

- Mỗi phân đoạn có tối thiểu một `Link footage 1` bắt buộc.
- `Link footage 1` là clip chính được dùng để tính thời lượng, viết voice-over và xác định chức năng hình ảnh.
- Có thể thêm `Link footage 2`, `Link footage 3`… đến `Link footage N`.
- Không giới hạn cứng ở ba link.
- Các link trong cùng phân đoạn là các phương án thay thế cho cùng một nhu cầu hình ảnh, không phải toàn bộ clip sẽ được dựng nối tiếp.
- Chỉ xuất đúng một link khi không còn clip phù hợp khác trong kho.

### 2. Mục tiêu sử dụng kho 1.200 footage

- Đọc đủ toàn bộ 1.200 dòng trước khi phân bổ.
- Mục tiêu là phân bổ **100% link hợp lệ và liên quan** vào kịch bản, dưới dạng link chính hoặc link dự phòng.
- Mỗi link chỉ được phân bổ đúng một lần trong toàn bộ kịch bản.
- Với khoảng 120–150 phân đoạn và 1.200 footage, số link trung bình nên vào khoảng 8–10 link cho mỗi phân đoạn.
- Không dồn quá nhiều link vào vài phân đoạn trong khi các phân đoạn khác chỉ có một link, trừ khi mức độ phong phú footage giữa các chủ đề thực sự khác nhau.
- Chỉ được để một footage ngoài kịch bản khi thuộc ít nhất một trường hợp:
  - Link lỗi hoặc đã bị gỡ.
  - Trùng URL, Clip ID, Item Code hoặc Global Unique Key.
  - Sai địa lý hoặc có nguy cơ gây hiểu nhầm.
  - Không thể xác định nội dung hình ảnh từ metadata.
  - Không phải video, không phù hợp 16:9 hoặc có dấu hiệu AI-generated.
- Phải lập nội bộ danh sách `Used`, `Excluded` và lý do loại. Không hiển thị danh sách này trong file kịch bản, nhưng phải dùng để kiểm tra tổng số link.

### 3. Thứ tự ưu tiên trong từng nhóm link

Xếp link theo thứ tự:

1. Clip Cấp A đúng địa điểm và đã xác minh tốt nhất — ưu tiên làm `Link footage 1`.
2. Clip Cấp A khác có cùng chức năng hình ảnh.
3. Clip Cấp B cùng địa điểm hoặc cùng khu vực.
4. Clip đại diện trong cùng hệ sinh thái hoặc môi trường lân cận.
5. Clip Cấp C chưa thể kiểm tra tự động — chỉ đặt ở cuối nhóm.

Không đặt một link đại diện lên trước link đúng địa điểm khi cả hai đều phù hợp.

### 4. Mức độ tương thích trong một nhóm

Tất cả link của cùng một phân đoạn phải:

- Phù hợp với cùng ba footage key.
- Có cùng chức năng kể chuyện và cùng loại chủ thể chính.
- Có mức độ địa lý hợp lý với voice-over.
- Có thể thay thế nhau mà không buộc phải viết lại toàn bộ lời kể.
- Không gom các clip hoàn toàn khác chủ thể chỉ để tăng số lượng link.

Ví dụ hợp lệ: nhiều clip Passu Cones aerial, nhiều clip xe trên Karakoram Highway, nhiều clip Attabad Lake shoreline.

Ví dụ không hợp lệ: gom hồ, gấu nâu, đường núi và người chèo thuyền vào cùng một phân đoạn chỉ để sử dụng thêm URL.

### 5. Ba footage key

- Mỗi phân đoạn có đúng ba footage key bằng tiếng Anh, phân cách bằng dấu `|`.
- Mỗi footage key dài 3–5 từ.
- Key 1 ưu tiên chủ thể hoặc địa điểm.
- Key 2 ưu tiên góc máy, chuyển động hoặc quy mô.
- Key 3 ưu tiên chi tiết thị giác, thời tiết, hoạt động hoặc cảm xúc không gian.
- Ba key phải đủ rộng để phù hợp với toàn bộ link trong nhóm, nhưng không được chung chung hoặc sai địa điểm.

### 6. Kiểm tra link để giảm công tìm lại

- Không sử dụng một URL chỉ vì nó có trong Excel.
- Mở từng URL khi công cụ cho phép và xác nhận trang clip tồn tại.
- Link trả về 404, removed, unavailable hoặc dẫn sai nội dung phải bị loại.
- `Link footage 1` phải là link có mức xác minh cao nhất trong nhóm.
- Các link chưa thể xác minh do nhà cung cấp chặn tự động phải đặt cuối nhóm, sau mọi link đã mở được.
- Một phân đoạn nên có ít nhất ba link đã mở được khi kho footage có đủ lựa chọn.
- Không tuyên bố toàn bộ link đã xác minh nếu thực tế có link chỉ được kiểm tra qua metadata.

### 7. Traceability nội bộ

Trong quá trình làm, phải giữ nội bộ các thông tin sau cho từng link:

- Source File.
- Source Row.
- Provider.
- Clip ID / Item Code.
- Global Unique Key.
- Duration.
- Verification tier A/B/C.
- Link status: Opened, Blocked, Broken hoặc Excluded.
- Direct URL.

Các metadata này không xuất trong kịch bản cuối.

### 8. Không trùng toàn cục

Trước khi xuất file:

1. Thu thập toàn bộ URL đã phân bổ, gồm link chính và toàn bộ link dự phòng.
2. Chuẩn hóa URL bằng cách bỏ query string, fragment, dấu gạch chéo cuối và tham số theo dõi.
3. Thu thập toàn bộ Clip ID / Item Code và Global Unique Key.
4. Xác nhận:
   - Tổng URL đã dùng bằng tổng URL duy nhất.
   - Tổng Clip ID/Item Code đã dùng bằng tổng ID duy nhất trong từng provider.
   - Tổng Global Unique Key đã dùng bằng tổng key duy nhất.
5. Một clip xuất hiện ở hai phân đoạn khác nhau vẫn là trùng dù URL có ngôn ngữ hoặc tiêu đề khác nhau.
6. Nếu phát hiện trùng, giữ clip ở phân đoạn phù hợp nhất và thay hoặc loại bản phân bổ còn lại.
7. Không tìm clip mới trên Internet để thay thế.
8. Trước khi giao, phải đối chiếu: `Used + Excluded = tổng số dòng footage duy nhất đã đọc`.

## XVI. ĐỊNH DẠNG TỪNG PHÂN ĐOẠN

Mỗi phân đoạn thông thường phải xuất theo cấu trúc:

```text
Footage [number]: [footage key 1] | [footage key 2] | [footage key 3]

[Voice-over tiếng Anh hoặc N/A – Ambient Soundscapes]

Link footage 1: [Direct URL bắt buộc]
Link footage 2: [Direct URL dự phòng nếu có]
Link footage 3: [Direct URL dự phòng nếu có]
...
Link footage N: [Direct URL dự phòng cuối cùng nếu có]
```

Quy tắc bắt buộc:

1. Dòng đầu luôn bắt đầu bằng `Footage [number]:`; số tăng liên tục từ 1 đến hết phim.
2. Mỗi phân đoạn có đúng ba footage key, phân cách bằng ` | `.
3. Dòng sau footage key là voice-over tiếng Anh hoặc đúng chuỗi `[N/A – Ambient Soundscapes]`.
4. `Link footage 1` luôn bắt buộc và là clip chính quyết định Duration.
5. Mỗi phân đoạn có **tối thiểu một link**, nhưng không có quy tắc giới hạn đúng một link hoặc tối đa ba link.
6. Khi có nhiều phương án phù hợp, tiếp tục đánh số `Link footage 2`, `Link footage 3`… đến `Link footage N`.
7. Số link phải liên tục, không được thiếu số giữa chừng.
8. Không ghi `(optional)`, `N/A`, dòng trống hoặc placeholder cho link không tồn tại.
9. Link 2 đến N là phương án thay thế, không phải toàn bộ clip được dựng nối tiếp.
10. Các link phải được sao chép nguyên văn từ cột `Direct URL`.
11. Không xuất thời lượng, Type, Source File, Source Row, Provider, Clip ID hoặc metadata kiểm tra.
12. Không xuất mục đích cảnh, mô tả cảnh, giải thích footage hoặc director notes.
13. Mỗi footage key dài 3–5 từ.

### Ví dụ nhiều link dự phòng

```text
Footage 2: Attabad turquoise lake | aerial valley reveal | steep mountain shoreline

[N/A – Ambient Soundscapes]

Link footage 1: https://elements.envato.com/example-primary
Link footage 2: https://www.shutterstock.com/video/clip-example-2
Link footage 3: https://www.shutterstock.com/video/clip-example-3
Link footage 4: https://elements.envato.com/example-backup-4
Link footage 5: https://www.shutterstock.com/video/clip-example-5
Link footage 6: https://www.shutterstock.com/video/clip-example-6
```

Các URL trên chỉ minh họa cấu trúc. Trong kịch bản thật, số link của mỗi phân đoạn phụ thuộc vào lượng footage phù hợp và quy tắc phân bổ toàn bộ kho.

## XVII. MAP TRANSITION

Map Transition không sử dụng stock footage và không lấy dòng nào khỏi file Excel.

Chỉ xuất:

```text
MAP TRANSITION [số] – [điểm A] TO [điểm B]

[Voice-over tiếng Anh ngắn và chính xác]
```

Quy tắc:

1. Map Transition không tính vào số thứ tự của phân đoạn thông thường.
2. Không có keyword, Type, Source File, Source Row, Clip ID hoặc Link.
3. Không đặt CTA trong Map Transition.
4. Không xuất hướng dẫn animation, nhạc, âm thanh hoặc kỹ thuật dựng bản đồ.
5. Voice-over phải giúp người xem hiểu hành trình đang chuyển từ đâu đến đâu.

---

## XVIII. TÊN ĐỊA ĐIỂM VÀ PHÂN CHƯƠNG

1. Có thể ghi một dòng tên địa điểm ngắn trước Footage đầu tiên của mỗi chương.
2. Không viết subtitle văn chương hoặc lời giới thiệu riêng cho chương.
3. Không đánh lại số Footage khi sang địa điểm mới.
4. Map Transition đứng trước dòng tên địa điểm tương ứng.

---

## XIX. PHẦN KẾT

1. Gọi lại câu hỏi hoặc ý niệm của Hook.
2. Tổng kết sự thay đổi trong góc nhìn của người xem, không đọc lại danh sách địa điểm.
3. Kết nối thiên nhiên với dấu vết con người mà hành trình đã gặp.
4. Không dùng câu kết sáo rỗng.
5. Để lại cảm giác hành trình vẫn còn tiếp tục.
6. Sử dụng footage chưa dùng, ưu tiên hình ảnh kết thúc có trong kho như:
   - Phương tiện nhỏ dần trên đường.
   - Ánh sáng cuối ngày.
   - Dòng sông.
   - Mây trôi qua núi.
   - Lều trại hoặc cộng đồng nhỏ.
   - Timelapse bầu trời.
   - Địa điểm cuối nhìn từ xa.
7. Sau kết luận cảm xúc, chèn CTA cuối theo Mục XIV.

---

## XX. QUY TRÌNH THỰC HIỆN NỘI BỘ

Thực hiện theo đúng thứ tự:

1. Đọc toàn bộ bốn file Excel và xác nhận tổng số dòng footage duy nhất.
2. Chuẩn hóa URL, Clip ID, Item Code và Global Unique Key.
3. Phân loại mỗi dòng thành Cấp A, B, C hoặc Excluded.
4. Kiểm tra trạng thái link khi công cụ cho phép; ghi nội bộ Opened, Blocked, Broken hoặc Excluded.
5. Phân loại footage theo địa điểm, chủ thể, cỡ cảnh, chuyển động và chức năng kể chuyện.
6. Nghiên cứu và kiểm chứng dữ kiện nội dung.
7. Xây dựng câu hỏi trung tâm và đường cong toàn phim.
8. Chọn clip chính Cấp A cho từng phân đoạn và lấy Duration của clip chính.
9. Cộng Duration các clip chính để xác định số phân đoạn cần cho 55–60 phút.
10. Phân bổ toàn bộ footage hợp lệ còn lại vào các phân đoạn phù hợp dưới dạng `Link footage 2` đến `Link footage N`.
11. Cân bằng để phần lớn phân đoạn có khoảng 6–10 link; có thể đến 12 link khi cần dùng hết kho hợp lệ.
12. Chỉ sau khi nhóm link và Duration đã xác định mới viết voice-over.
13. Kiểm tra độ dài voice-over theo Duration của Link footage 1.
14. Kiểm tra ba footage key, mỗi key dài 3–5 từ và phù hợp với toàn bộ link trong nhóm.
15. Kiểm tra không trùng URL, Clip ID và Global Unique Key.
16. Lập nội bộ bảng Used và Excluded; xác nhận `Used + Excluded = tổng số footage duy nhất`.
17. Kiểm tra tổng Duration của toàn phim.
18. Xuất một file Markdown hoàn chỉnh.

Không xuất các bước trung gian, bảng phân loại hoặc báo cáo loại link trong file kịch bản, trừ khi người dùng yêu cầu riêng.

## XXI. HÌNH THỨC XUẤT

1. Tạo toàn bộ kịch bản trong một file Markdown `.md` duy nhất.
2. File bắt đầu trực tiếp bằng:

`Footage 1: [footage key 1] | [footage key 2] | [footage key 3]`

3. Không đặt tiêu đề, lời giải thích hoặc lời nhắn AI trước Footage 1.
4. Không chia Part 1, Part 2 hoặc nhiều file.
5. Không dừng giữa phân đoạn hoặc giữa địa điểm.
6. File phải chứa đầy đủ Cold Open, bốn Map Transition, bốn địa điểm đúng thứ tự, 4–6 CTA, phần kết và CTA cuối.
7. Mỗi phân đoạn có đúng ba footage key.
8. Mỗi phân đoạn có tối thiểu một `Link footage 1` và có thể có nhiều link dự phòng đến `Link footage N`.
9. Không giới hạn cứng số link ở 1 hoặc 3; ưu tiên 6–10 link khi có đủ lựa chọn phù hợp.
10. Voice-over hoặc `[N/A – Ambient Soundscapes]` nằm trước các dòng link.
11. Không xuất Type, Source File, Source Row, Provider, Clip ID, Duration hoặc metadata kiểm tra.
12. Không giao file nếu còn link trùng, link đã biết là lỗi, phân đoạn thiếu link chính hoặc tổng Duration chưa đạt mục tiêu.
13. Sau khi tạo file, trong khung chat cung cấp link tải và một dòng thống kê ngắn gồm:
    - Tổng số phân đoạn.
    - Tổng số link đã phân bổ.
    - Số link bị loại.
    - Số link chưa thể xác minh vì nhà cung cấp chặn truy cập.

## XXII. QUALITY GATE BẮT BUỘC

Trước khi giao file, kiểm tra và sửa cho đến khi tất cả đều đạt:

### Cấu trúc và thời lượng

- [ ] Footage 1 là Cold Open có Hook.
- [ ] Cold Open hoàn tất trước Map Transition đầu tiên.
- [ ] Giữ nguyên thứ tự bốn địa điểm.
- [ ] Không có quy tắc cố định 15 giây.
- [ ] Duration của mỗi phân đoạn lấy từ clip chính ở `Link footage 1`.
- [ ] Số phân đoạn được tính từ tổng Duration thực tế của các link chính.
- [ ] Tổng Duration các link chính cộng Map Transition đạt 55–60 phút.
- [ ] Các chương được phân bổ tương đối cân bằng.

### Sử dụng kho footage

- [ ] Đã đọc đủ bốn file Excel và toàn bộ 1.200 dòng.
- [ ] Mỗi phân đoạn có ít nhất một link.
- [ ] Không có quy tắc “mỗi phân đoạn chỉ cần đúng một link”.
- [ ] Phần lớn phân đoạn có nhiều link dự phòng; mục tiêu 6–10 link khi kho hỗ trợ.
- [ ] Mọi footage hợp lệ và liên quan đã được phân bổ đúng một lần làm link chính hoặc link dự phòng.
- [ ] Chỉ để footage ngoài kịch bản khi có lý do loại cụ thể.
- [ ] `Used + Excluded = tổng số footage duy nhất đã đọc`.
- [ ] Link footage 1 là lựa chọn có mức xác minh cao nhất trong nhóm.
- [ ] Link Cấp C nằm sau các link Cấp A và B.

### Chất lượng và trạng thái link

- [ ] Mọi URL được sao chép từ cột Direct URL.
- [ ] Không có URL tìm kiếm, danh mục, placeholder hoặc URL phỏng đoán.
- [ ] Link đã biết là 404, removed hoặc unavailable đã bị loại.
- [ ] Không tuyên bố link đã xác minh khi thực tế chỉ kiểm tra qua metadata.
- [ ] Mỗi nhóm link phù hợp cùng ba footage key và có thể thay thế nhau.
- [ ] Footage đại diện không bị trình bày như quay đúng địa điểm.

### Chống trùng

- [ ] Tổng URL đã dùng bằng tổng URL duy nhất.
- [ ] Tổng Clip ID/Item Code đã dùng bằng tổng ID duy nhất theo provider.
- [ ] Tổng Global Unique Key đã dùng bằng tổng key duy nhất.
- [ ] Không có cùng clip dưới hai biến thể URL.
- [ ] Footage dùng trong Cold Open hoặc phần kết không lặp lại trong chương địa điểm.

### Voice-over và nội dung

- [ ] Khoảng 50% phân đoạn là `[N/A – Ambient Soundscapes]`.
- [ ] Lượng voice-over phù hợp với Duration của Link footage 1.
- [ ] Không có director notes, câu lặp nguyên văn hoặc câu đệm tái sử dụng.
- [ ] Mỗi đoạn có lời mang thông tin, góc nhìn hoặc cảm xúc mới.
- [ ] Mọi dữ kiện được kiểm chứng.
- [ ] Extreme nature đúng địa lý và khớp footage.
- [ ] Có 4–6 CTA chỉ yêu cầu bình luận một con số.
- [ ] Không yêu cầu subscribe, follow, like hoặc share.

### Định dạng

- [ ] Mỗi phân đoạn bắt đầu đúng `Footage [number]: key 1 | key 2 | key 3`.
- [ ] Mỗi phân đoạn có đúng ba key, mỗi key dài 3–5 từ.
- [ ] Voice-over hoặc ambient nằm trước các dòng link.
- [ ] Link được đánh số liên tục từ 1 đến N.
- [ ] Không giới hạn đầu ra ở Link footage 1–3.
- [ ] Không xuất metadata kiểm tra.
- [ ] Map Transition không có footage hoặc link.
- [ ] File bắt đầu trực tiếp bằng Footage 1.
- [ ] Không có research report, dàn ý, ghi chú dựng hoặc placeholder.
- [ ] Không chia part.

Nếu một điều kiện chưa đạt, không được giao file.

## XXIII. THÔNG TIN VIDEO CẦN THỰC HIỆN

Hãy đọc bốn file footage được cung cấp, tự nghiên cứu và kiểm chứng dữ kiện, sau đó viết toàn bộ kịch bản hoàn chỉnh theo các quy tắc trên.

### Danh sách địa điểm

1. Karakoram Highway – Passu Cones
2. Attabad Lake
3. Fairy Meadows – Nanga Parbat Base Camp
4. Deosai National Park

### Tổng thời lượng mục tiêu

55–60 phút.

### Ngôn ngữ voice-over

Tiếng Anh.

### Đối tượng khán giả

Khán giả quốc tế yêu thích phim tài liệu du lịch, thiên nhiên, vùng núi xa xôi và đời sống trong môi trường khắc nghiệt.

### Thông số hình ảnh

- Tỷ lệ 16:9.
- Footage 4K khung ngang.
- Không áp dụng thời lượng cố định cho phân đoạn.
- Thời lượng mỗi phân đoạn lấy từ cột `Duration` của clip chính tại `Link footage 1`.
- Số lượng phân đoạn được xác định bằng tổng Duration thực tế để đạt 55–60 phút.
- Mỗi phân đoạn có đúng ba footage key, mỗi key dài 3–5 từ.
- Mỗi phân đoạn có tối thiểu một link chính và có thể có nhiều link dự phòng đến Link footage N.
- Ưu tiên 6–10 link cho mỗi phân đoạn khi kho có đủ footage phù hợp; có thể đến 12 link để phân bổ hết kho hợp lệ.
- Mục tiêu sử dụng toàn bộ 1.200 footage hợp lệ và liên quan, mỗi link chỉ xuất hiện một lần.
- Không tìm thêm, không tải về và không sử dụng footage ngoài bốn file đã cung cấp.

### Hình thức xuất

Xuất toàn bộ kịch bản hoàn chỉnh vào một file `.md` duy nhất. Không chia thành nhiều phần và không hiển thị toàn bộ kịch bản trong khung chat. Không xuất bất kỳ nội dung nào trước Footage 1 trong file kịch bản.

```
</details>


## 2.2 Viết phần mô tả
<details>
<summary>Script</summary>

```text
123
```
</details>
