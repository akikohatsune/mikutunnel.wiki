# Cấu hình Worker

## `wrangler.toml`

Các binding/bí mật quan trọng:

- `ASSETS`: static assets trong `public/`
- `INDEX_KV`: Cloudflare KV để lưu index

## Env vars

Bắt buộc:

- `TG_BOT_TOKEN`: token bot Telegram
- `TG_CHAT_ID`: chat/channel ID (bot đã được add)

Tuỳ chọn:

- `RATE_LIMIT_PER_MIN` (default 8)
- `MAX_UPLOAD_BYTES` (0 = không giới hạn)

## Đường dẫn

- `/download` → render `public/index.html`
- `/api/list` → đọc index từ KV
- `/api/upload` → stream upload lên Telegram
- `/api/file/:file_id` → proxy download
