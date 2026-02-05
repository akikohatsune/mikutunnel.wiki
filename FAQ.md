# FAQ

## Q: Có thể dùng Telegram làm database thật sự không?
Có thể dùng như file storage đơn giản. Telegram không cho đọc lịch sử chat nên index phải lưu ở KV hoặc DB khác.

## Q: Có cần lưu file_id không?
Có. `file_id` là khoá tải lại file từ Telegram.

## Q: Làm sao sync index nếu bị mất KV?
Hiện không thể rebuild từ Telegram bằng Bot API. Cần backup KV hoặc lưu meta ở nơi khác.

## Q: Có thể thêm auth không?
Có, ta có thể thêm token check ở `/api/upload` và `/api/file/*`.
