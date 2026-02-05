# Giới hạn & rate limit

Worker áp dụng rate-limit đơn giản theo IP bằng `caches.default`:

- Mặc định `RATE_LIMIT_PER_MIN = 8` request / phút / IP
- Hết quota trả `429` với header `Retry-After: 60`

Đây là lớp bảo vệ nhẹ để tránh Telegram rate-limit.

## Gợi ý nâng cấp

- Dùng KV để đếm chuẩn hơn
- Dùng Durable Object để chống bypass
