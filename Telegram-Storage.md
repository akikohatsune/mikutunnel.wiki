# Lưu trữ Telegram

Worker dùng Telegram Bot API để lưu file bằng `sendDocument`.

## Chat ID

- Có thể là ID của group hoặc channel.
- Bot cần quyền gửi file vào đó.

## Giới hạn Telegram

Telegram có giới hạn tốc độ và kích thước file (phụ thuộc loại bot & API). Vì vậy worker có:

- `RATE_LIMIT_PER_MIN`: hạn chế upload theo IP để tránh bị throttling.
- `MAX_UPLOAD_BYTES`: giới hạn file size theo ý bạn.

## Vì sao dùng KV?

Telegram API không cho bot đọc lịch sử chat nên worker không thể build index từ Telegram trực tiếp. Vì vậy index được lưu riêng trong KV và cập nhật mỗi lần upload.
