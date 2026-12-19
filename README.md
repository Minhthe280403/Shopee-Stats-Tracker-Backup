# Shopee Creator Stats Tracker

Dashboard theo dõi thống kê phiên live Shopee Creator — nhiều tài khoản, realtime.

## Cấu trúc

```
├── server.js          # Express server + Shopee API
├── firebase-config.js # Config Firebase (local only, không commit)
├── public/
│   └── index.html     # Frontend React
└── package.json
```

## Chạy local

```bash
npm install
node server.js
# → http://localhost:3000
```

## Deploy Railway

Xem hướng dẫn deploy bên dưới. Cần set các biến môi trường Firebase trong Railway dashboard.

## MongoDB (dùng cho 2 loại cookie)

`MONGODB_URI` — connection string MongoDB (vd MongoDB Atlas), dùng cho 2
loại cookie dán tay qua UI ("Mất Đã Thích" và "Gậy Vi Phạm", xem
`cookieModels.js`). Thiếu biến này thì các route liên quan 2 tính năng đó
sẽ trả lỗi 503, các tính năng khác của server vẫn hoạt động bình thường.

> Tính năng Live Cart Monitor (giỏ hàng live, `/api/live-cart`) đã được gỡ
> bỏ khỏi dashboard để giảm băng thông — route polling 15 giây/lần không
> cache là nguồn tốn băng thông Render lớn nhất.

## Cảnh báo email khi phiên live sắp/đã quá 24h

Cứ 10 phút server tự quét toàn bộ tài khoản (qua API Shopee Creator, giống
tab "Phiên Live"), phiên nào đang LIVE liên tục quá ngưỡng thì gửi 1 email
gộp danh sách — không gửi lặp lại cho cùng 1 phiên. Cần set:

- `SMTP_HOST`, `SMTP_PORT` (vd 587), `SMTP_USER`, `SMTP_PASS` — thông tin
  SMTP để gửi mail (vd dùng Gmail thì tạo "mật khẩu ứng dụng" trong Google
  Account, không dùng mật khẩu Gmail thường).
- `ALERT_EMAIL_TO` — email nhận cảnh báo, nhiều email cách nhau bằng dấu phẩy.
- `SMTP_FROM` — tuỳ chọn, mặc định lấy theo `SMTP_USER`.
- `LIVE_ALERT_HOURS` — tuỳ chọn, ngưỡng số giờ live liên tục để báo (mặc
  định 23).

Thiếu `SMTP_HOST`/`SMTP_USER`/`SMTP_PASS`/`ALERT_EMAIL_TO` thì tính năng tự
tắt (log cảnh báo lúc khởi động), không ảnh hưởng các tính năng khác.

Test ngay không cần chờ 10 phút: `GET /api/live-alerts/test`.

## Trợ lý AI hỗ trợ người dùng mới (chatbot)

Dashboard có 1 trợ lý ảo (nút 💬 góc dưới bên phải) để giúp người mới làm
quen: trả lời tự do mọi câu hỏi về cách dùng dashboard (dùng Gemini API),
có sẵn vài câu hỏi thường gặp bấm 1 phát ra câu trả lời, và một tour giới
thiệu nhanh hiện ra 1 lần cho người dùng mới (lưu trạng thái đã xem bằng
`localStorage`, không cần server).

Cần set:

- `GEMINI_API_KEY` — API key của Google AI Studio (Gemini API), lấy **miễn
  phí** tại https://aistudio.google.com/apikey. **Lưu ý:** đây là Gemini
  API (Google AI Studio), khác với gói "Gemini Plus/Pro" (gemini.google.com)
  — gói đó không dùng để gọi API từ server được.
- `GEMINI_MODEL` — tuỳ chọn, mặc định `gemini-3.8-flash`. Nếu sau này Google
  lại đổi tên model (vd báo lỗi "model no longer available"), set biến này
  sang model mới theo thông báo lỗi mà không cần sửa code.

Thiếu `GEMINI_API_KEY` thì route `/api/assistant` trả lỗi 503 (chat báo lỗi
trong khung chat), các tính năng khác của dashboard (tour, FAQ tĩnh) vẫn
hoạt động bình thường. Hỏi/trả lời **không** gửi dữ liệu thật của tài khoản
(doanh thu, cookie...) sang Gemini — chỉ gửi đúng câu hỏi của người dùng và
hướng dẫn tĩnh về cách dùng app.

**Không commit `GEMINI_API_KEY` vào Git.** Thêm vào `.env` ở local, và vào
mục Environment Variables trên Render dashboard (xem `render.yaml`), giống
cách xử lý `MONGODB_URI`/`SMTP_*`.