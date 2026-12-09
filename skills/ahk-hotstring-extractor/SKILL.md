---
name: ahk-hotstring-extractor
description: Trích xuất danh sách gõ tắt (hotstring) từ mã nguồn AutoHotkey v2. Dùng khi người dùng tải lên hoặc cung cấp mã nguồn AutoHotkey v2 và yêu cầu trích xuất danh sách các từ viết tắt/gõ tắt ra dạng tab-separated hoặc các định dạng tương tự.
metadata:
  version: "2026.12.09"
---

# AHK Hotstring Extractor

Kỹ năng giúp trích xuất toàn bộ các từ gõ tắt (hotstring) từ mã nguồn AutoHotkey version 2 (AHK v2) theo đúng định dạng chuẩn.

## Khi nào sử dụng

Sử dụng skill này khi người dùng:
- Cung cấp hoặc tải lên file mã nguồn AutoHotkey (`.ahk`).
- Yêu cầu trích xuất danh sách từ viết tắt / gõ tắt / hotstring trong file AHK.

## Quy trình thực hiện

1. **Phân tích file AHK v2:**
   - Tìm tất cả các định nghĩa hotstring (thường bắt đầu bằng các cú pháp như `:*:từ_viết_tắt::nội_dung` hoặc `:*:từ_viết_tắt::{ ... }`).
   - Nhận diện các biến toàn cục hoặc hằng số được tham chiếu trong nội dung thay thế (ví dụ: `ai_huong_dan`, `qui_dinh_in`, `ai_dich`, `A_Clipboard`...).

2. **Thay thế biến (Variable Expansion):**
   - Thay thế trực tiếp giá trị thực tế của các biến vào phần nội dung gõ tắt thay vì chỉ hiển thị tên biến.
   - Đối với các nội dung có nhiều dòng, nối các dòng hợp lý hoặc biểu diễn bằng đường ngắt dòng thích hợp.

3. **Định dạng đầu ra:**
   - Định dạng chuẩn yêu cầu: `[viết_tắt(ký tự tab)nội_dung]`
   - Mỗi dòng gồm cụm viết tắt, tiếp theo là 1 ký tự Tab (`\t`), và cuối cùng là nội dung thay thế tương ứng.
