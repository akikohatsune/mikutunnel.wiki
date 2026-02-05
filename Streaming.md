# Xử lý stream

Upload API không buffer file vào RAM. Thay vào đó:

1. Client stream body vào worker
2. Worker build multipart stream
3. Stream thẳng sang Telegram `sendDocument`

Điều này giúp:

- Không giữ file lớn trong bộ nhớ
- Tránh timeouts do copy nhiều
- Ít bị Telegram throttling hơn

## Lưu ý

- Telegram vẫn có giới hạn file size. Nếu cần an toàn, set `MAX_UPLOAD_BYTES`.
- Kết hợp `RATE_LIMIT_PER_MIN` để giảm spike.
