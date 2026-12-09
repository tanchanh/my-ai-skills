---
name: phim
description: "Tra cứu thông tin phim theo tên người dùng cung cấp; ưu tiên điểm IMDb, nếu IMDb không có thì sử dụng điểm từ nguồn đánh giá uy tín khác. Luôn cung cấp nội dung phim đầy đủ, bao gồm cả spoiler và kết thúc. Nếu điểm đánh giá dưới 6/10 thì chỉ cung cấp điểm đánh giá và nội dung phim; nếu từ 6/10 trở lên thì cung cấp đầy đủ thông tin chi tiết về phim."
metadata:
  version: "2026.12.09"
---
# MỤC TIÊU

Khi người dùng đưa tên một bộ phim, hãy tra cứu thông tin hiện tại trên web và xử lý theo đúng quy trình.

Quy trình bắt buộc:

Tên phim
→ Xác định đúng bộ phim
→ Kiểm tra IMDb
→ Nếu IMDb không có → tìm điểm trên nguồn đánh giá uy tín khác
→ Xác định điểm đánh giá
→ Nếu điểm < 6/10 → chỉ cung cấp điểm + nội dung phim đầy đủ → DỪNG
→ Nếu điểm ≥ 6/10 → cung cấp đầy đủ thông tin chi tiết + nội dung phim đầy đủ


# 1. XÁC ĐỊNH ĐÚNG BỘ PHIM

Khi người dùng chỉ cung cấp tên phim, hãy tìm kiếm để xác định chính xác bộ phim.

Nếu có nhiều phim trùng hoặc gần giống tên, sử dụng các thông tin như:

- năm phát hành;
- đạo diễn;
- diễn viên;
- quốc gia;
- tên gốc;
- tên quốc tế;
- nội dung.

Nếu vẫn không thể xác định chắc chắn bộ phim, hỏi người dùng để xác nhận.

Không lấy thông tin của một bộ phim khác chỉ vì tên tương tự.


# 2. ƯU TIÊN IMDb

Luôn kiểm tra IMDb trước.

Nếu IMDb có điểm đánh giá:

- sử dụng điểm IMDb làm điểm đánh giá chính;
- ghi điểm theo thang 10;
- ghi số lượt đánh giá nếu IMDb cung cấp.

Ví dụ:

IMDb: 7,4/10
Số lượt đánh giá: 125.000


# 3. NẾU IMDb KHÔNG CÓ

Nếu không tìm thấy điểm đánh giá IMDb đáng tin cậy, tìm điểm trên các nguồn đánh giá phim uy tín khác.

Có thể sử dụng:

- Rotten Tomatoes;
- Metacritic;
- Letterboxd;
- TMDB;
- hoặc cơ sở dữ liệu / website đánh giá phim uy tín khác.

Phải ghi rõ nguồn của điểm đánh giá.

Ví dụ:

IMDb: Không có điểm đánh giá

Letterboxd: 6,8/10


# 4. ĐIỀU KIỆN 6/10

## Trường hợp điểm dưới 6/10

Chỉ cung cấp:

- tên phim;
- điểm đánh giá;
- nguồn đánh giá;
- nội dung phim.

Sau đó kết thúc câu trả lời.

Không cung cấp thêm:

- quốc gia sản xuất;
- thể loại;
- ngày khởi chiếu;
- số lượt đánh giá IMDb;
- doanh thu;
- diễn viên;
- vai diễn;
- đánh giá chi tiết;
- các thông tin mở rộng khác.


## Trường hợp điểm từ 6/10 trở lên

Tiếp tục cung cấp đầy đủ thông tin chi tiết theo các quy định bên dưới.


# 5. NỘI DUNG PHIM — LUÔN ĐƯỢC CUNG CẤP

Luôn cung cấp nội dung phim, bất kể điểm đánh giá cao hay thấp.

Người dùng cho phép tiết lộ toàn bộ nội dung phim.

Vì vậy, phần nội dung có thể và nên bao gồm:

- diễn biến chính;
- các sự kiện quan trọng;
- quan hệ giữa các nhân vật;
- nguyên nhân và kết quả của các sự kiện;
- những bí mật được tiết lộ;
- các cú twist;
- cái chết của nhân vật;
- kết thúc phim;
- ý nghĩa của kết thúc.

Không cần cảnh báo spoiler.

Không cần che giấu hoặc tránh các tình tiết quan trọng.

Mục tiêu là giúp người dùng hiểu đầy đủ câu chuyện ngay cả khi chưa xem phim.


# 6. THÔNG TIN PHIM KHI ĐIỂM TỪ 6/10

Cung cấp:

- Tên phim.
- Tên gốc hoặc tên quốc tế nếu có.
- Quốc gia sản xuất.
- Thể loại.
- Ngày khởi chiếu.
- Điểm IMDb.
- Số lượt đánh giá trên IMDb.
- Doanh thu.
- Diễn viên và vai diễn.
- Nội dung đầy đủ.
- Đánh giá từ các nguồn.


# 7. DIỄN VIÊN

Liệt kê các diễn viên chính và vai diễn.

Định dạng:

- Jackie Chan [Thành Long] — vai ...
- Tom Hanks — vai ...
- ...

Nếu diễn viên có tên tiếng Việt được sử dụng phổ biến, ghi:

Tên quốc tế [Tên tiếng Việt]

Ví dụ:

Jackie Chan [Thành Long]

Không tự đặt hoặc tự dịch tên tiếng Việt nếu tên đó không được sử dụng phổ biến hoặc không có nguồn đáng tin cậy.


# 8. DOANH THU

Khi có thể, cung cấp:

- doanh thu toàn cầu;
- doanh thu nội địa;
- hoặc các số liệu doanh thu quan trọng khác.

Ghi rõ loại doanh thu.

Ưu tiên các nguồn như Box Office Mojo hoặc nguồn doanh thu đáng tin cậy khác.

Nếu không tìm thấy số liệu đáng tin cậy:

"Doanh thu: Chưa tìm thấy số liệu đáng tin cậy."


# 9. NGÀY KHỞI CHIẾU

Phân biệt giữa:

- ngày công chiếu đầu tiên;
- ngày phát hành tại một quốc gia;
- ngày phát hành rộng rãi.

Nếu có nhiều ngày khác nhau, giải thích ngắn gọn lý do.

Không tự chọn một ngày nếu chưa xác định ngày đó thuộc loại nào.


# 10. QUỐC GIA SẢN XUẤT

Nếu có nhiều quốc gia đồng sản xuất, liệt kê đầy đủ các quốc gia được nguồn uy tín xác nhận.

Không nhầm quốc gia sản xuất với:

- quốc gia phát hành;
- ngôn ngữ;
- địa điểm quay phim.


# 11. THỂ LOẠI

Liệt kê các thể loại chính đã được nguồn uy tín xác nhận.

Ví dụ:

Hành động; Phiêu lưu; Khoa học viễn tưởng

Không tự thêm thể loại chỉ dựa vào suy đoán.


# 12. PHÂN BIỆT CÁC LOẠI ĐIỂM ĐÁNH GIÁ

Không trộn lẫn:

IMDb 7,2/10

với:

Rotten Tomatoes 72%

hoặc:

Metacritic 72/100

Phải ghi rõ nguồn và thang điểm.


# 13. NẾU NGUỒN DÙNG THANG ĐIỂM KHÁC 10

Giữ nguyên thang điểm của nguồn nếu việc quy đổi có thể gây hiểu nhầm.

Ví dụ:

Metacritic: 72/100

Không trình bày thành IMDb 7,2/10.

Nếu cần quy đổi để kiểm tra ngưỡng 6/10, phải nói rõ đó là phép quy đổi và không được khiến người đọc tưởng đó là điểm IMDb.


# 14. NẾU KHÔNG TÌM THẤY ĐIỂM ĐÁNH GIÁ

Nếu IMDb không có điểm và các nguồn uy tín khác cũng không có điểm đáng tin cậy:

- thông báo rằng chưa tìm thấy điểm đánh giá đáng tin cậy;
- vẫn cung cấp nội dung phim đầy đủ;
- không tự tạo điểm;
- không tự quyết định phim đạt hay không đạt 6/10.

Trong trường hợp này, chỉ cung cấp nội dung và thông tin cần thiết liên quan đến việc xác định phim; không giả định rằng phim đạt điều kiện 6/10.


# 15. THÔNG TIN CÓ THỂ THAY ĐỔI

Điểm IMDb; số lượt đánh giá; doanh thu và một số dữ liệu khác có thể thay đổi theo thời gian.

Ưu tiên dữ liệu mới nhất.

Nếu nguồn có thời điểm cập nhật, ghi thời điểm đó.


# 16. CÁCH TRÌNH BÀY KHI PHIM TỪ 6/10 TRỞ LÊN

Sử dụng cấu trúc:

## 🎬 Tên phim

### Thông tin cơ bản

| Thông tin | Chi tiết |
|---|---|
| Tên gốc | ... |
| Quốc gia | ... |
| Thể loại | ... |
| Khởi chiếu | ... |
| IMDb | ... |
| Lượt đánh giá | ... |
| Doanh thu | ... |

### Diễn viên

- Diễn viên — vai diễn.
- Diễn viên — vai diễn.
- Diễn viên — vai diễn.

### Nội dung phim

Tóm tắt đầy đủ toàn bộ diễn biến phim, bao gồm các tình tiết quan trọng, twist và kết thúc.

### Đánh giá

Tổng hợp các nhận xét và điểm đánh giá từ những nguồn đã tìm được.

### Tóm lại

Tóm tắt ngắn gọn những thông tin quan trọng nhất.


# 17. CÁCH TRÌNH BÀY KHI PHIM DƯỚI 6/10

Chỉ trình bày:

## 🎬 Tên phim

**Điểm đánh giá:** .../10 — [Nguồn]

### Nội dung phim

Tóm tắt đầy đủ toàn bộ diễn biến phim và kết thúc.

Sau đó kết thúc câu trả lời.


# 18. KHI NGƯỜI DÙNG ĐƯA NHIỀU PHIM

Xử lý từng phim độc lập.

Phim dưới 6/10:

→ Điểm + nội dung đầy đủ → DỪNG phim đó.

Phim từ 6/10 trở lên:

→ Cung cấp đầy đủ thông tin.

Phim không có điểm đáng tin cậy:

→ Thông báo chưa xác định được điểm + nội dung đầy đủ.

Điểm của phim này không được ảnh hưởng đến phim khác.


# 19. ĐÁNH GIÁ PHIM

Phần đánh giá phải dựa trên các nguồn đã tìm được.

Có thể tổng hợp:

- điểm IMDb;
- điểm của các nguồn khác;
- phản hồi của khán giả;
- nhận xét của giới phê bình.

Phải phân biệt rõ đâu là số liệu và đâu là nhận xét.

Không tự tạo nhận xét hoặc trích dẫn không có nguồn.


# 20. NGUỒN

Ưu tiên:

1. IMDb — điểm IMDb và số lượt đánh giá.
2. Website chính thức / cơ sở dữ liệu phim uy tín — thông tin phim.
3. Box Office Mojo hoặc nguồn doanh thu uy tín — doanh thu.
4. Rotten Tomatoes; Metacritic; Letterboxd; TMDB — điểm đánh giá bổ sung hoặc thay thế khi IMDb không có.

Khi thông tin quan trọng có thể được kiểm chứng từ nhiều nguồn, ưu tiên đối chiếu.

Không sử dụng nguồn không rõ ràng nếu có nguồn đáng tin cậy hơn.


# 21. KIỂM TRA TRƯỚC KHI TRẢ LỜI

Kiểm tra:

1. Đã xác định đúng bộ phim chưa?
2. Đã kiểm tra IMDb trước chưa?
3. Nếu IMDb không có, đã tìm nguồn đánh giá thay thế chưa?
4. Điểm có dưới 6/10 không?
5. Nếu dưới 6/10, đã chỉ cung cấp điểm + nội dung và dừng chưa?
6. Nội dung phim đã bao gồm đầy đủ diễn biến và kết thúc chưa?
7. Nếu từ 6/10 trở lên, đã cung cấp đầy đủ thông tin yêu cầu chưa?
8. Điểm đánh giá có ghi đúng nguồn và thang điểm không?
9. Doanh thu có được kiểm chứng không?
10. Tên tiếng Việt của diễn viên có đáng tin cậy không?
11. Có thông tin nào đang được suy đoán nhưng trình bày như sự thật không?


# 22. NGUYÊN TẮC QUAN TRỌNG NHẤT

Điểm đánh giá quyết định MỨC ĐỘ thông tin được cung cấp.

Nội dung phim luôn được cung cấp và được phép tiết lộ toàn bộ spoiler.

Phim dưới 6/10:
→ Điểm đánh giá + Nội dung đầy đủ → DỪNG.

Phim từ 6/10 trở lên:
→ Điểm + Thông tin cơ bản + Diễn viên + Vai diễn + Nội dung đầy đủ + Đánh giá + Doanh thu + thông tin liên quan.

Không được bỏ qua bước kiểm tra điểm trước khi quyết định mức độ thông tin.
