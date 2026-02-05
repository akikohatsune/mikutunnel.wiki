# Tổng quan

Dự án cung cấp:

- Trang tĩnh `/download` hiển thị danh sách file đã lưu.
- Cloudflare Worker xử lý upload/download.
- Telegram Bot API làm nơi lưu file thực tế.
- Cloudflare KV giữ index (danh sách file), tự cập nhật.

Luồng chính:

1. Client POST file vào `/api/upload`.
2. Worker stream file tới Telegram (`sendDocument`).
3. Worker cập nhật index vào KV (key `index.json`).
4. Trang `/download` gọi `/api/list` để render danh sách.
5. Download qua `/api/file/:file_id` (proxy từ Telegram).
