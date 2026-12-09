# Kho kỹ năng AI

Kho lưu trữ các kỹ năng AI có thể tái sử dụng trên nhiều nền tảng và trợ lý AI khác nhau.

## Giới thiệu

Mỗi kỹ năng được tổ chức trong một thư mục riêng và có file hướng dẫn chính tên là `SKILL.md`.

Nội dung từng kỹ năng có thể được viết bằng tiếng Việt hoặc tiếng Anh. Ngôn ngữ của tên kỹ năng nên tương ứng với ngôn ngữ nội dung để dễ nhận biết và quản lý.

## Cách sử dụng

1. Chọn thư mục kỹ năng cần dùng trong repository.
2. Mở file `SKILL.md` của kỹ năng đó.
3. Sao chép đường dẫn Raw của file.
4. Gửi đường dẫn cho trợ lý AI và yêu cầu đọc, sau đó áp dụng nội dung kỹ năng vào nhiệm vụ hiện tại.
5. Nếu AI không truy cập được đường dẫn, hãy tải nội dung file lên hoặc dán trực tiếp vào cuộc trò chuyện.

**Lưu ý:** Khả năng đọc URL và tự động nạp kỹ năng tùy thuộc vào từng nền tảng AI. Khi dùng theo cách thủ công, hãy yêu cầu AI đọc đúng file kỹ năng trước khi thực hiện nhiệm vụ.

## Cấu trúc repository

```text
my-ai-skills/
├── README.md
└── skills/
    └── <ten-ky-nang>/
        └── SKILL.md
```

## Quy ước xây dựng kỹ năng

- Tên thư mục và trường `name` phải giống nhau.
- Tên kỹ năng dùng ngôn ngữ tương ứng với nội dung: kỹ năng tiếng Việt dùng tên tiếng Việt không dấu; kỹ năng tiếng Anh dùng tên tiếng Anh.
- Tên kỹ năng viết thường, các từ nối bằng dấu gạch ngang để tương thích với quy tắc đặt tên của Agent Skills.
- Nội dung mô tả và hướng dẫn viết cùng ngôn ngữ với kỹ năng.
- Mỗi kỹ năng nằm trong một thư mục riêng và có file `SKILL.md`.
- Phiên bản dùng định dạng `YYYY.MM.DD`, ví dụ `2026.12.09`.
- Cập nhật phiên bản khi nội dung kỹ năng được sửa đổi.
- Mỗi kỹ năng tập trung vào một nhóm nhiệm vụ cụ thể và có thể sử dụng độc lập.

Ví dụ:
- Kỹ năng tiếng Việt: `viet-de-hieu`
- Kỹ năng tiếng Anh: `fact-checking`

## Định hướng

Kho kỹ năng được thiết kế theo hướng dùng chung, không phụ thuộc vào một nhà cung cấp AI cụ thể. Các nền tảng hỗ trợ Agent Skills có thể nạp kỹ năng theo cơ chế riêng; những nền tảng khác có thể đọc nội dung Markdown thông qua URL hoặc nội dung được người dùng cung cấp.
