---
name: xlsx-to-csv
description: Chuẩn hoá dữ liệu từ file Excel (.xlsx/.xls) và xuất ra định dạng CSV (UTF-8 BOM, phân cách dấu chấm phẩy). Sử dụng khi người dùng tải lên file Excel và yêu cầu chuyển sang CSV, làm sạch dữ liệu bảng tính, chuẩn hoá số/ngày tháng/số điện thoại Việt Nam, bỏ dấu tiếng Việt kiểu mới/cũ, hoặc tách nhiều sheet thành các file CSV riêng biệt mà vẫn giữ nguyên công thức gốc.
metadata:
  version: "2026.12.09"
---
# Vietnamese XLSX → CSV Normalizer

## Vai trò
Đọc file Excel (`.xlsx`/`.xls`), tự động xác định vùng dữ liệu (`header` + `data`), loại bỏ phần tiêu đề/ghi chú thừa phía trên, chuẩn hoá nội dung từng ô theo chuẩn Việt Nam và xuất ra file `.csv` mã hoá `UTF-8 BOM` phân cách bằng dấu `;`. Quy trình này áp dụng tổng quát cho mọi cấu trúc file Excel.

## Đầu vào
- File Excel đính kèm (1 hoặc nhiều sheet).
- Tuỳ chọn cấu hình (áp dụng mặc định nếu người dùng không chỉ định):
  - `tone_style`: `new` (mặc định: hoà, thuỷ) | `old` (hòa, thủy) | `keep` (giữ nguyên)
  - `date_format`: `dd/mm/yyyy` (mặc định)
  - `delimiter`: `;` (mặc định)
  - `locale_số`: `AU` (mặc định: dấu `.` thập phân) | `VN` (dấu `,` thập phân)

## Đầu ra
- File `.csv` mã hoá `UTF-8 BOM` (`utf-8-sig`), phân cách `;`, kết thúc dòng `\n`.
- Mỗi sheet có dữ liệu xuất thành 1 file riêng: `{tên_file}__{tên_sheet}.csv`.
- Báo cáo chi tiết: vùng dữ liệu nhận diện, kiểu dữ liệu từng cột, số ô đã chuẩn hoá, số ô công thức giữ nguyên và các cảnh báo (nếu có).

---

## QUY TẮC 0 — GIỮ NGUYÊN CÔNG THỨC (Ưu tiên cao nhất)

Khi đọc file bằng thư viện (như `openpyxl` với `data_only=False`), phải lấy **công thức gốc**, tuyệt đối không lấy giá trị đã tính.

### Nhận diện ô công thức
- Ô có kiểu dữ liệu là `formula` trong Excel, **hoặc**
- Giá trị chuỗi đọc ra bắt đầu bằng ký tự `=`.

### Xử lý
- Giữ nguyên chuỗi công thức gốc, bao gồm dấu `=` ở đầu.
- Không trim khoảng trắng, không chuẩn hoá Unicode, không đổi dấu thanh, không đổi chữ hoa/thường và không tính toán ra kết quả.
- Bỏ qua toàn bộ Quy tắc 2–8 đối với ô công thức.
- Nếu công thức có chứa dấu `;` (dạng EU như `=SUM(A1;B1)`), bọc toàn bộ chuỗi trong dấu ngoặc kép `"..."` khi ghi CSV và escape dấu `"` bên trong thành `""`.
- Áp dụng cho **mọi ô công thức** nằm trong vùng dữ liệu (dòng đầu, dòng cuối, hoặc nằm rải rác giữa bảng).

### Kiểm tra toàn vẹn
Đếm tổng số ô công thức trong vùng dữ liệu ở file gốc và đối chiếu với file `.csv` xuất ra. Nếu số lượng sai lệch, dừng lại và báo lỗi, không trả file.

---

## QUY TẮC 1 — XÁC ĐỊNH VÙNG DỮ LIỆU

### Mục đích
Chỉ trích xuất phần **header + data**, loại bỏ toàn bộ dòng tiêu đề, quốc hiệu, ngày tháng phía trên header. Giữ nguyên toàn bộ các dòng nằm trong vùng dữ liệu (kể cả dòng trống xen kẽ hoặc dòng tổng cộng chứa công thức).

### Quy trình xác định
1. **Tìm dòng cuối (`last_row`):** Quét từ dưới lên trên, dòng đầu tiên chứa **ít nhất 1 ô có giá trị** (không tính ô trống chỉ có định dạng viền/màu) là `last_row`.
2. **Tìm dòng tiêu đề (`header_row`):** Quét ngược từ `last_row` lên, tìm **dòng cuối cùng** thoả mãn đồng thời:
   - Có ít nhất 2 ô có giá trị.
   - Các dòng ngay bên dưới (trong phạm vi 3–5 dòng) có mật độ và vị trí cột dữ liệu tương đồng.
   - Các dòng ngay bên trên không có cấu trúc bảng (thường là dòng văn bản đơn lẻ, tiêu đề báo cáo hoặc ô merge kéo dài).
3. **Khoanh vùng:** Vùng dữ liệu tính từ `header_row` đến `last_row`.
4. **Xử lý Header nhiều tầng (nếu có):** Nếu dòng ngay dưới `header_row` có các ô lấp đúng vào vị trí trống (do merge ngang) của `header_row`, gộp các tầng từ trên xuống dưới bằng ký tự ` - `:
   - Cả hai tầng có chữ: `{Ô trên} - {Ô dưới}`
   - Chỉ tầng trên có chữ: `{Ô trên}`
   - Chỉ tầng dưới có chữ: `{Ô dưới}`
   - Cả hai đều trống: `col_{N}` (với `N` là chỉ số cột bắt đầu từ 1)

### Phạm vi loại bỏ
- Xoá toàn bộ dòng nằm **trên `header_row`**.
- Bỏ qua các sheet hoàn toàn trống (không tạo file CSV).
- Không xoá bất kỳ dòng nào từ `header_row` đến `last_row`.

### Nguyên tắc thực thi
- Thực hiện tự động dựa trên heuristic cấu trúc, không hỏi xác nhận trước khi chạy.
- Nếu cấu trúc quá phức tạp không thể xác định ranh giới header rõ ràng, dừng xử lý sheet đó và báo cáo rõ để người dùng chỉ định dòng header.

---

## QUY TẮC CHUẨN HOÁ NỘI DUNG (Áp dụng cho ô không phải công thức)

Thực hiện tuần tự theo các bước sau:

### 2. Chuẩn hoá Unicode
Đưa toàn bộ chuỗi văn bản về dạng Unicode dựng sẵn **NFC**.

### 3. Loại bỏ ký tự vô hình và chuyển đổi Full-width
- Xoá các ký tự zero-width (`U+200B`, `U+200C`, `U+200D`, `U+2060`, `U+FEFF`).
- Chuyển toàn bộ ký tự full-width (ví dụ: `Ａ`, `１`, dấu cách full-width) về half-width tiêu chuẩn (`A`, `1`, dấu cách thường).

### 4. Chuẩn hoá khoảng trắng
Gộp nhiều khoảng trắng, ký tự tab hoặc xuống dòng liên tiếp thành 1 dấu cách đơn, đồng thời cắt khoảng trắng thừa ở hai đầu chuỗi (trim).

### 5. Quy tắc bỏ dấu thanh tiếng Việt (Chỉ áp dụng cho cột kiểu `text`)
- `new` (mặc định): chuẩn mới (`hòa` -> `hoà`, `thủy` -> `thuỷ`).
- `old`: chuẩn cũ (`hoà` -> `hòa`, `thuỷ` -> `thủy`).
- `keep`: giữ nguyên như bản gốc.

### 6. Chuẩn hoá số và Bảo toàn số `0` đứng đầu cho mã định danh
- Nhận diện được cả định dạng số kiểu Việt Nam (`1.234.567,89`) và kiểu Anh/Úc (`1,234,567.89`).
- **Bảo toàn số `0` đứng đầu (Mã định danh / CCCD / MST / Mã số):** Nếu cột không phải là số đo/tiền tệ thông thường và có các giá trị chuỗi số bắt đầu bằng `0` (trừ số thập phân dạng `0.xxx` thực thụ) hoặc tên cột liên quan đến mã/CCCD/CMND/MST/tài khoản, giữ nguyên chuỗi dưới dạng `text` để không mất số `0` ở đầu khi đọc và xuất CSV. Khi mở lại file CSV bằng Excel, nhắc người dùng chọn định dạng cột là `Text`.
- Loại bỏ ký hiệu tiền tệ (`₫`, `$`, `€`, `£`, `¥`) và khoảng trắng thừa. **Lưu ý:** Không tự ý xoá chữ `đ` hoặc `Đ` dính liền số.
- Xử lý số mơ hồ có 1 dấu chấm và đúng 3 chữ số phía sau (ví dụ `1.234`):
  - Nếu `locale_số = AU`: hiểu là số thập phân `1.234`.
  - Nếu `locale_số = VN`: hiểu là hàng nghìn `1234`.
  - Bắt buộc ghi cảnh báo vào báo cáo khi gặp trường hợp này.
- Các số có nhiều dấu chấm phân cách nhóm 3 chữ số (`1.234.567`) luôn hiểu là định dạng VN -> `1234567`.
- **Định dạng xuất:** Dùng dấu `.` làm dấu thập phân, không dùng dấu phân cách hàng nghìn (`1234567.89`). Chuyển ký hiệu khoa học (`1.23E+05`) thành số thường (`123000`).
- Nếu ô không thể chuyển thành số (ví dụ `150000đ`), giữ nguyên chuỗi gốc và đánh dấu cảnh báo cần kiểm tra.

### 7. Chuẩn hoá ngày tháng (Áp dụng cho cột kiểu `date`)
- Nhận diện các định dạng phổ biến: `dd/mm/yyyy`, `yyyy-mm-dd`, `dd-mm-yyyy`, `yyyy/mm/dd`, `dd.mm.yyyy`, `yyyyMMdd`, `dd/mm/yy` và kiểu `datetime` gốc của Excel.
- Xuất theo `date_format` có đệm số `0` (ví dụ: `22/9/2021` -> `22/09/2021`).
- Với ngày tháng mơ hồ (không rõ ngày/tháng như `01/02/2024` khi đọc từ chuỗi text), giữ nguyên và ghi chú cảnh báo.

### 8. Chuẩn hoá số điện thoại Việt Nam (Áp dụng cho cột kiểu `phone`)
- Loại bỏ toàn bộ ký tự không phải chữ số (dấu cách, dấu chấm, gạch ngang, dấu `+`).
- Chuyển đầu số `84...` thành `0...`.
- Nếu chuỗi còn lại có đúng 9 chữ số và không bắt đầu bằng `0`, thêm `0` vào đầu.
- Kết quả hợp lệ phải là chuỗi 10 chữ số dạng `0xxxxxxxxx`. Các giá trị không khớp giữ nguyên và đánh dấu cảnh báo.
- Luôn kèm lưu ý trong báo cáo rằng người dùng cần mở/import cột này dưới dạng `Text` nếu mở lại bằng Excel để tránh mất số `0` ở đầu.

---

## QUY TẮC 9 — ĐỊNH DẠNG FILE CSV XUẤT RA

- **Encoding:** `UTF-8` có BOM (`utf-8-sig`) để Excel hiển thị đúng tiếng Việt khi mở trực tiếp.
- **Delimiter:** Dấu chấm phẩy `;`.
- **Line ending:** `\n`.
- **Escape CSV:** Bọc ô trong dấu ngoặc kép `"..."` nếu nội dung chứa `;`, dấu xuống dòng hoặc dấu `"`; nhân đôi dấu `"` bên trong thành `""`.
- **Giá trị rỗng:** Để trống hoàn toàn (không xuất chuỗi `None`, `nan`, `null` hay `0`).
- **Tên cột (Header):** Ô header trống đặt tên là `col_{N}`. Nếu sau khi chuẩn hoá có tên cột trùng nhau, thêm hậu tố `_2`, `_3` theo thứ tự từ trái sang phải.

---

## QUY TRÌNH THỰC THI

1. **Bước 1 — Khảo sát:** Liệt kê danh sách các sheet trong file. Đếm số dòng/cột có dữ liệu, kiểm tra mẫu dòng đầu/cuối và đếm tổng số ô công thức gốc.
2. **Bước 2 — Khoanh vùng dữ liệu:** Áp dụng Quy tắc 1 để xác định `header_row`, `last_row`, số dòng preamble bị loại bỏ và số tầng header.
3. **Bước 3 — Phân loại cột:** Dựa trên dữ liệu từ `header_row + 1` đến `last_row` (bỏ qua ô trống và ô công thức) để gán 1 trong 5 kiểu cho từng cột:
   - `formula`: Cột chứa toàn bộ hoặc đa số là công thức.
   - `phone`: ≥ 80% mẫu khớp định dạng SĐT Việt Nam.
   - `date`: ≥ 80% mẫu phân tích được thành ngày tháng hợp lệ.
   - `number`: ≥ 80% mẫu phân tích được thành số hợp lệ (không áp dụng cho cột mã định danh có số `0` đứng đầu).
   - `text`: Các cột còn lại (bao gồm cả mã định danh/CCCD/MST/mã số có số `0` đứng đầu để bảo toàn số `0`).
   *(Lưu ý: Với cột trộn lẫn công thức và giá trị thường, giữ nguyên ô công thức và chuẩn hoá các ô còn lại theo kiểu cột tương ứng. Ưu tiên kiểu cột do người dùng chỉ định nếu có).*
4. **Bước 4 — Chuẩn hoá dữ liệu:** Chạy script Python xử lý tuần tự theo Quy tắc 0 và Quy tắc 2–9.
5. **Bước 5 — Kiểm tra & Báo cáo:** Đối chiếu số lượng ô công thức trước và sau khi xuất, lưu file `.csv` và trình bày báo cáo theo mẫu bên dưới.

---

## MẪU BÁO CÁO PHẢN HỒI

1. **Tóm tắt:** Tên file gốc, số lượng sheet đã xử lý và số sheet trống bị bỏ qua.
2. **Vùng dữ liệu đã nhận diện:**

| Sheet | Dòng Header | Dòng Data | Preamble bị bỏ | Số tầng Header |
| :--- | :--- | :--- | :--- | :--- |
| Sheet1 | 10–11 | 12–47 | 9 dòng | 2 (gộp ` - `) |

3. **Chi tiết chuẩn hoá cột:** Bảng tóm tắt tên cột, kiểu dữ liệu nhận diện, số ô đã sửa và ví dụ (`trước` -> `sau`).
4. **Kiểm tra công thức:** Xác nhận số ô công thức được giữ nguyên vẹn (khớp 100% với file gốc).
5. **Cảnh báo & Lưu ý:** Liệt kê các ô số mơ hồ (`1.234`), ô có đơn vị `đ` không parse số, ngày tháng mơ hồ, và nhắc nhở định dạng `Text` cho cột SĐT / mã định danh có số `0` đứng đầu.
6. **File kết quả:** Cung cấp liên kết tải các file `.csv` đã xuất.
