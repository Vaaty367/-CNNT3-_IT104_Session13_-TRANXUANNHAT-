# Nhật ký làm việc với AI (giữ - sửa - loại bỏ)

Mức AI: AI-2 cho phần B (khối Liên hệ, biểu mẫu, chân trang) và phần C (Nâng cao). Mỗi đoạn mã AI viết mà bạn đưa vào trang là một dòng.
Quyết định chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Bằng chứng là thông báo của script, của trình kiểm W3C, hoặc số đo ở một bề rộng cụ thể
(ví dụ "390 px: ô nhập rộng 316 px, cao 47,6 px"). Cần ít nhất 3 dòng, trong đó ít nhất 1 dòng Sửa hoặc Loại bỏ.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| CSS khối Liên hệ: xếp dọc, từ 1024 px chia 1 : 2 | Giữ | Đúng bản vẽ, không dùng Grid hay max-width | 1280 px: thông tin rộng 332,7 px, biểu mẫu rộng 707,3 px |
| Ô nhập, vùng văn bản và nút Gửi | Sửa | AI đặt chiều cao thấp, mình tăng đệm để đủ vùng chạm 44 px | 390 px: ô Họ tên cao 47,6 px, nút Gửi cao 49,6 px |
| Màu viền ô nhập do AI chọn | Loại bỏ | Không thuộc bảng màu, mình thay bằng #7d8c88 | script báo "Mọi màu trong tệp CSS thuộc bảng màu" là Đạt |



## Câu lệnh đã gửi AI

Viết CSS thuần cho khối Liên hệ của trang Portfolio, ưu tiên điện thoại trước, chỉ dùng min-width 768px và 1024px, không dùng Grid, chỉ dùng màu trong bảng màu. Các lớp cần viết là contact, contact-layout, contact-info, contact-list, contact-form, form-hint, form-field, nhãn, ô nhập và vùng văn bản.