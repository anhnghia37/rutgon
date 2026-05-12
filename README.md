# 🔗 ZipLink — URL Shortener

Ứng dụng rút gọn link miễn phí, tự host, với QR code, mật khẩu bảo vệ và thống kê click.

## ✨ Tính năng

- **Rút gọn link** — Tạo link ngắn tức thì
- **Custom slug** — Đặt tên tuỳ chỉnh (ví dụ: `yourdomain.com/sale-tet`)
- **QR Code** — Tự động tạo QR cho mỗi link, tải về PNG
- **Mật khẩu bảo vệ** — Bảo vệ link bằng mật khẩu
- **Thống kê click** — Theo dõi lượt click theo ngày
- **Hết hạn tự động** — Đặt thời gian hết hạn cho link
- **Rate limiting** — Bảo vệ khỏi spam
- **SQLite** — Database nhẹ, không cần cấu hình thêm

## 🚀 Deploy lên Railway (Khuyến nghị)

### Bước 1 — Push code lên GitHub
```bash
git init
git add .
git commit -m "Initial commit"
gh repo create ziplink --public --push
# hoặc tạo repo trên github.com rồi push
```

### Bước 2 — Deploy Railway
1. Vào [railway.app](https://railway.app) → **New Project**
2. Chọn **Deploy from GitHub repo** → chọn repo `ziplink`
3. Railway tự detect Node.js và deploy

### Bước 3 — Cấu hình biến môi trường
Trong Railway dashboard → tab **Variables**, thêm:

| Key | Value |
|-----|-------|
| `BASE_URL` | `https://ten-app-cua-ban.up.railway.app` |
| `NODE_ENV` | `production` |

> ⚠️ `BASE_URL` phải khớp chính xác với domain Railway cấp cho bạn.

### Bước 4 — Thêm Persistent Volume (Quan trọng!)
Railway free tier dùng ephemeral storage → DB bị xoá khi redeploy.

Để giữ dữ liệu:
1. Railway dashboard → **New** → **Volume**
2. Mount path: `/app/data`
3. Thêm biến: `DATA_DIR=/app/data`

---

## 🟣 Deploy lên Render

### Cách 1 — Dùng render.yaml (tự động)
1. Push code lên GitHub
2. Vào [render.com](https://render.com) → **New** → **Blueprint**
3. Chọn repo → Render đọc `render.yaml` tự cấu hình
4. Sau deploy, vào **Environment** → sửa `BASE_URL` thành URL thật

### Cách 2 — Thủ công
1. **New Web Service** → Connect GitHub repo
2. Build Command: `npm install`
3. Start Command: `npm start`
4. Thêm biến môi trường `BASE_URL`
5. **Add Disk**: Mount `/var/data`, size 1GB
6. Thêm biến: `DATA_DIR=/var/data`

---

## 💻 Chạy local

```bash
# Clone/copy project
cd ziplink

# Cài dependencies
npm install

# Cấu hình
cp .env.example .env
# Sửa .env: đặt BASE_URL=http://localhost:3000

# Chạy
npm run dev      # development (nodemon)
npm start        # production
```

Mở trình duyệt: [http://localhost:3000](http://localhost:3000)

---

## 📁 Cấu trúc project

```
ziplink/
├── src/
│   ├── server.js          # Express app chính
│   ├── db.js              # SQLite setup
│   └── routes/
│       ├── links.js       # API CRUD links
│       └── redirect.js    # Xử lý redirect
├── public/
│   ├── index.html         # Trang chủ
│   └── password.html      # Trang nhập mật khẩu
├── data/                  # SQLite DB (auto-created, gitignored)
├── .env.example
├── railway.json
├── render.yaml
└── package.json
```

## 🔌 API Reference

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| `POST` | `/api/links` | Tạo link mới |
| `GET` | `/api/links` | Danh sách link (có phân trang) |
| `GET` | `/api/links/:slug` | Thông tin 1 link |
| `GET` | `/api/links/:slug/stats` | Thống kê click |
| `GET` | `/api/links/:slug/qr` | Lấy QR code |
| `DELETE` | `/api/links/:slug` | Xoá link |
| `POST` | `/api/links/:slug/verify` | Xác thực mật khẩu |
| `GET` | `/api/health` | Health check |

### Ví dụ tạo link:
```bash
curl -X POST https://your-app.up.railway.app/api/links \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/very-long-url",
    "slug": "my-link",
    "password": "secret123",
    "expiresIn": "7"
  }'
```

---

## 🛡️ Bảo mật

- Helmet.js cho HTTP security headers
- Rate limiting: 30 req/15min cho tạo link, 60 req/min cho truy cập
- Mật khẩu mã hoá bằng bcrypt (salt rounds: 10)
- Input validation cho URL và slug

## 📝 License

MIT — Tự do sử dụng và chỉnh sửa.
