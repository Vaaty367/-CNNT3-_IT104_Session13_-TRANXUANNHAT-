# Lựa chọn kỹ thuật và lý do

Mức AI: AI-0 (tự viết, không nhờ AI viết hộ). Viết ít nhất 3 mục, mỗi mục một tiêu đề cấp hai `##`, từ 25 từ trở lên, có phần "Lý do".
Mỗi mục trả lời: bạn chọn cách nào, có cách nào khác, vì sao chọn cách này, kiểm bằng gì (số đo ở một bề rộng cụ thể).
Xóa các dòng hướng dẫn trong dấu chú thích khi viết xong.

## 1. Cách dựng lưới dự án (1, 2, 4 thẻ mỗi dòng)

Lựa chọn: `.project-list` là hộp linh hoạt, `flex-wrap: wrap`, `gap: 24px`. Thẻ có `flex-basis` 100% ở điện thoại, 40% từ 768 px, 20% từ 1024 px, hệ số giãn 1.
Lý do: hai thẻ 40% cộng một khoảng cách vẫn vừa một dòng còn ba thẻ thì không, nên ra đúng 2 thẻ; 20% cho đúng 4 thẻ. Hệ số giãn 1 chia nốt chỗ thừa nên thẻ bằng nhau, khác với `width` cố định bằng px.
Kiểm: ở 1280 px mỗi thẻ rộng [số đo] px, 4 thẻ một dòng.

## 2. Cách đặt điểm ngắt và thứ tự viết

Lựa chọn: quy tắc gốc cho điện thoại, rồi hai khối `min-width: 768px` và `min-width: 1024px` ở cuối tệp.
Lý do: viết điện thoại trước thì màn hình lớn chỉ cần thêm quy tắc, không phải gỡ bỏ như khi dùng `max-width`. Hai điểm ngắt là chỗ bố cục của bản vẽ đổi, và khối nhỏ đứng trước để 1024 px thắng 768 px.
Kiểm: ảnh giới thiệu rộng [số đo] px ở 767 px, [số đo] px ở 768 px.

## 3. Cách căn giữa vùng nội dung và giữ trang không cuộn ngang

Lựa chọn: `.container` có `max-width: 1152px`, `margin: 0 auto`, đệm trái phải 16px (32px từ 768 px); ảnh có `max-width: 100%` và `height: auto`.
Lý do: `max-width` giữ nội dung dừng ở 1152px nhưng vẫn co lại trên màn hình hẹp, lề tự động đưa nó vào giữa, ảnh co theo hộp nên không tràn.
Kiểm: ở 1280 px nội dung cách mép trái [số đo] px; kéo từ 320 px tới 1400 px cuộn ngang.
