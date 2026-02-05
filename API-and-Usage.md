# API & sử dụng

## 1) Liệt kê file

```http
GET /api/list
```

Response:

```json
{
  "items": [
    {
      "name": "file.bin",
      "size": 123,
      "mime": "application/octet-stream",
      "file_id": "...",
      "file_unique_id": "...",
      "message_id": 123,
      "date": 1700000000
    }
  ]
}
```

## 2) Upload

```http
POST /api/upload
```

Headers:

- `x-filename`: tên file
- `content-type`: mime type

Ví dụ:

```bash
curl -X POST \
  -H "x-filename: video.mp4" \
  -H "content-type: video/mp4" \
  --data-binary @video.mp4 \
  https://<worker-domain>/api/upload
```

## 3) Download

```http
GET /api/file/:file_id?name=...`
```

`name` là tên file để hiển thị khi tải.
