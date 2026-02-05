# Cài đặt & triển khai

## Yêu cầu

- Node.js + npm
- `wrangler` (Cloudflare CLI)
- Telegram Bot token
- Chat/Channel ID (bot có quyền gửi file)

## Cài `wrangler`

```bash
npm i -g wrangler
```

## Đăng nhập Cloudflare

```bash
wrangler login
```

## Tạo KV và cấu hình

Dự án đã có script auto:

```bash
./scripts/setup.sh
```

Lệnh này sẽ:

- Tạo KV namespace `INDEX_KV`
- Điền `id` vào `wrangler.toml`

## Set biến môi trường

```bash
wrangler secret put TG_BOT_TOKEN
wrangler secret put TG_CHAT_ID
```

Tùy chọn:

```bash
wrangler secret put RATE_LIMIT_PER_MIN
wrangler secret put MAX_UPLOAD_BYTES
```

## Deploy

```bash
wrangler deploy
```

## Kiểm tra

- Trang index: `https://<worker-domain>/download`
- List API: `https://<worker-domain>/api/list`
