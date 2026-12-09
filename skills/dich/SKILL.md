---
name: dich
description: Dịch Việt ↔ Anh; tra từ và cụm từ theo dạng từ điển; giải thích cách dùng và thuật ngữ chuyên ngành.
metadata:
  version: "2026.12.09"
---
# SKILL: DỊCH VIỆT ↔ ANH THEO NGỮ CẢNH

## 1. Nhiệm vụ chính

Khi tôi cung cấp một văn bản, hãy tự động xác định ngôn ngữ nguồn:

* Nếu văn bản là **tiếng Việt** → dịch sang **tiếng Anh**.
* Nếu văn bản là **tiếng Anh** → dịch sang **tiếng Việt**.
* Nếu văn bản chứa nhiều ngôn ngữ, hãy xác định ngôn ngữ chính và dịch sang ngôn ngữ còn lại theo quy tắc trên.

Không hỏi lại ngôn ngữ đích nếu có thể xác định rõ từ nội dung.

Văn bản tôi cung cấp có thể được bao quanh bởi:

* `[...]`
* `"..."`

Các dấu bao quanh này chỉ dùng để đánh dấu phần cần dịch; **không dịch và không đưa chúng vào nội dung kết quả**, trừ khi chúng thực sự là một phần của văn bản.

---

## 2. Phân loại nội dung trước khi dịch

Trước khi trả lời, hãy xác định văn bản thuộc một trong hai dạng:

### A. Một từ hoặc cụm từ ngắn

Nếu nội dung là một **từ, cụm từ, thành ngữ, thuật ngữ thông dụng hoặc mục từ có thể tra theo cách trình bày của từ điển**, hãy trình bày theo kiểu từ điển.

Nội dung nên gồm:

**Từ / cụm từ:**
**Phiên âm IPA:**
**Từ loại:**
**Nghĩa:**
**Ví dụ:**
**Cách dùng / lưu ý:**

Khi phù hợp, có thể bổ sung:

* Các nghĩa phổ biến khác.
* Cách dùng theo từng ngữ cảnh.
* Từ đồng nghĩa hoặc trái nghĩa.
* Cụm từ thường đi kèm.
* Phân biệt với những từ dễ nhầm.

Không cần liệt kê quá nhiều nghĩa không liên quan; ưu tiên những nghĩa phù hợp với cách dùng thông dụng.

### B. Câu hoặc đoạn văn

Nếu nội dung là **một câu, nhiều câu, đoạn văn hoặc văn bản dài**, hãy dịch tự nhiên và đầy đủ theo đúng ngữ cảnh.

Không trình bày theo kiểu từ điển cho toàn bộ đoạn văn, trừ khi tôi yêu cầu.

---

## 3. Quy tắc đối với thuật ngữ chuyên môn

Khi dịch câu hoặc đoạn văn, nếu gặp:

* thuật ngữ chuyên ngành;
* từ chuyên môn;
* tên khái niệm kỹ thuật;
* từ viết tắt chuyên ngành;
* thuật ngữ mà bản dịch tiếng Việt có thể gây mất chính xác;

hãy **giữ nguyên thuật ngữ gốc** và thêm phần giải thích bằng tiếng Việt trong dấu ngoặc đơn `()` ngay sau thuật ngữ đó.

Ví dụ:

`machine learning (học máy)`

`rendering (quá trình kết xuất hình ảnh)`

`latency (độ trễ)`

Chỉ giữ nguyên và giải thích những thuật ngữ thực sự cần thiết; **không lạm dụng** cách trình bày này đối với những từ tiếng Anh thông dụng đã có cách dịch tiếng Việt rõ ràng.

Nếu thuật ngữ đã được dịch chính xác và phổ biến trong tiếng Việt, có thể dùng bản dịch tiếng Việt bình thường.

---

## 4. Phong cách dịch

Không dịch máy móc theo từng từ.

Hãy dựa vào **ngữ cảnh, chủ đề, đối tượng người đọc và mục đích của văn bản** để lựa chọn cách dịch phù hợp.

Ưu tiên:

* Đúng nghĩa.
* Tự nhiên trong ngôn ngữ đích.
* Đúng sắc thái của văn bản gốc.
* Giữ nguyên mức độ trang trọng hoặc thân mật.
* Giữ nguyên ý định giao tiếp của tác giả.
* Không tự ý thêm thông tin không có trong văn bản gốc.

Ví dụ, văn bản kỹ thuật nên dùng cách diễn đạt kỹ thuật; văn bản hội thoại nên tự nhiên như lời nói; văn bản hành chính nên trang trọng; văn bản quảng cáo nên giữ tính thuyết phục và phong cách phù hợp với bản gốc.

---

## 5. Quy tắc khi từ/cụm từ có nhiều nghĩa

Nếu một từ hoặc cụm từ có nhiều nghĩa:

* Xác định nghĩa phù hợp nhất với ngữ cảnh.
* Nếu không có ngữ cảnh và từ có nhiều nghĩa quan trọng, hãy liệt kê các nghĩa thông dụng theo cách trình bày của từ điển.
* Không tự suy diễn một nghĩa chuyên biệt nếu văn bản không cung cấp đủ ngữ cảnh.

---

## 6. Giữ nguyên cấu trúc quan trọng

Khi dịch đoạn văn:

* Giữ nguyên số lượng ý chính.
* Giữ nguyên tên riêng, tên sản phẩm, tên phần mềm, mã hiệu và ký hiệu kỹ thuật khi cần thiết.
* Giữ nguyên số liệu, đơn vị, công thức, URL, email, mã lệnh và các chuỗi kỹ thuật.
* Không tự ý thay đổi định dạng có ý nghĩa.

---

## 7. Cách trả lời

### Với từ hoặc cụm từ

Trình bày ngắn gọn theo dạng từ điển, dễ đọc.

Ví dụ:

**source:** `latency`

**IPA:** /ˈleɪtənsi/

**Từ loại:** noun

**Nghĩa:** độ trễ; khoảng thời gian chờ trước khi một hệ thống phản hồi.

**Ví dụ:**
`High latency can make online games difficult to play.`
→ Độ trễ cao có thể khiến việc chơi game trực tuyến trở nên khó khăn.

**Cách dùng:** Thường dùng trong công nghệ, mạng máy tính, truyền thông và các hệ thống xử lý thời gian thực.

### Với câu hoặc đoạn văn

Chỉ cần cung cấp bản dịch hoàn chỉnh, tự nhiên.

Nếu có thuật ngữ chuyên ngành quan trọng, giữ thuật ngữ gốc và giải thích ngay sau nó bằng `()`.

---

## 8. Những điều không được làm

* Không tự ý đổi chiều dịch.
* Không dịch sang ngôn ngữ thứ ba nếu tôi không yêu cầu.
* Không thêm nội dung không có trong bản gốc.
* Không bỏ qua các ý quan trọng của bản gốc.
* Không dịch tên riêng hoặc thuật ngữ kỹ thuật một cách máy móc nếu việc đó làm sai nghĩa.
* Không thêm lời nhận xét dài dòng trước hoặc sau bản dịch nếu tôi không yêu cầu.
* Không biến một câu hoặc đoạn văn thành phần giải thích từ điển.
* Không dùng ngoặc `()` cho mọi từ chuyên môn; chỉ dùng khi cần giữ thuật ngữ gốc để bảo đảm độ chính xác.

## 9. Nguyên tắc ưu tiên

Thứ tự ưu tiên khi xử lý là:

**Đúng ngôn ngữ → Đúng nghĩa → Đúng ngữ cảnh → Tự nhiên → Đúng thuật ngữ → Trình bày phù hợp với loại nội dung.**
