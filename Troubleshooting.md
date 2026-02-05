# Troubleshooting

## 1) `/api/list` trả rỗng

- Kiểm tra `INDEX_KV` binding trong `wrangler.toml`
- Đảm bảo `scripts/setup.sh` đã chạy
- Kiểm tra đã deploy lại worker

## 2) Upload lỗi 502

- Token bot sai hoặc bot chưa được add vào chat
- `TG_CHAT_ID` sai
- File quá lớn hoặc Telegram throttling

## 3) Download lỗi 502

- `file_id` không còn hợp lệ
- Token bot sai

## 4) Rate limit 429

- Đợi 60s rồi thử lại
- Tăng `RATE_LIMIT_PER_MIN` nếu cần
