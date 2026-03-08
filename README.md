# 🚀 Ceypto — Hệ Sinh Thái Phân Tích Crypto Fullstack (Real-time)

**Ceypto** là một nền tảng phân tích thị trường tiền điện tử toàn diện, kết hợp sức mạnh của **Modern Frontend** và **Scalable Backend**. Dự án giải quyết bài toán xử lý luồng dữ liệu lớn (high-throughput) từ các sàn giao dịch quốc tế và quản lý danh mục tài sản Web3 tập trung.

---

## 🏗️ Kiến Trúc Hệ Thống (Architecture)

Hệ thống được thiết kế theo mô hình **Modular Fullstack** để đảm bảo khả năng mở rộng:

* **Frontend**: Next.js 15 (App Router) tối ưu hóa Server-Side Rendering (SSR) và hiệu năng SEO.
* **Backend**: NestJS đóng vai trò API Gateway, xử lý Logic nghiệp vụ và điều phối dữ liệu.
* **Data Layer**: Sử dụng mô hình Hybrid giữa **PostgreSQL** (Dữ liệu quan hệ) và **Redis** (Caching giá real-time).
* **Real-time Engine**: Luồng dữ liệu giá được đẩy qua **WebSockets (Socket.io)** để đảm bảo độ trễ dưới 1 giây.

---

## ✨ Tính Năng Cốt Lõi

### 1. 📊 Phân Tích Thị Trường Real-time

* **Live Pricing**: Cập nhật giá liên tục từ Binance WebSocket API.
* **Fallback Mechanism**: Cơ chế tự động chuyển đổi giữa 3 nguồn API (Binance, CoinGecko, CryptoCompare) khi có lỗi hoặc bị giới hạn (Rate-limit).
* **Trading Charts**: Biểu đồ kỹ thuật chuyên nghiệp (OHLC, Volume) tích hợp **Lightweight Charts**.

### 2. 💼 Quản Lý Danh Mục Đầu Tư (Portfolio)

* **Hybrid Auth**: Hỗ trợ đăng nhập qua Email (JWT) và kết nối ví Web3 (Metamask, Trust Wallet) qua **Wagmi v2**.
* **P&L Analytics**: Tự động tính toán Lời/Lỗ dựa trên giá vốn (Entry price) lưu trong Database và giá thị trường hiện tại.
* **Watchlist**: Lưu trữ danh sách coin quan tâm cá nhân hóa theo từng người dùng.

### 3. 📰 Tin Tức & Sentiment Market

* Tổng hợp tin tức thị trường từ các nguồn uy tín (CryptoCompare, CoinCap).
* Hệ thống theo dõi tâm lý thị trường (Bullish/Bearish) hỗ trợ ra quyết định đầu tư.

---

## 🛠️ Tech Stack (Tiêu chuẩn 2026)

| Thành phần | Công nghệ sử dụng |
| --- | --- |
| **Frontend** | Next.js 15, TypeScript, Tailwind CSS, Radix UI, Zustand |
| **Backend** | NestJS, Prisma ORM, JWT, Passport.js |
| **Dữ liệu** | PostgreSQL (Neon), Redis (Caching layer) |
| **Web3** | Wagmi v2, Viem, WalletConnect |
| **Real-time** | Socket.io / WebSockets |
| **DevOps** | Docker, GitHub Actions (CI/CD) |

---

## ⚡ Tối Ưu Hiệu Năng & Bảo Mật

* **Redis Caching**: Giảm tải 80% truy vấn Database bằng cách cache dữ liệu thị trường biến động chậm.
* **Server Components (RSC)**: Giảm kích thước bundle JavaScript gửi đến Client, tăng tốc độ tải trang lần đầu.
* **Rate Limiting**: Triển khai chặn spam API bằng `@nestjs/throttler` để bảo vệ tài nguyên Server.
* **Lazy Loading**: Tách biệt module biểu đồ nặng để tối ưu điểm LCP (Largest Contentful Paint) > 90.

---

## 🚀 Cài Đặt & Chạy Thử

### Yêu cầu hệ thống

* Node.js v20 trở lên
* Cơ sở dữ liệu PostgreSQL & Redis
* API Keys từ Binance & CryptoCompare

### Các bước cài đặt

1. **Clone repository**
```bash
git clone https://github.com/yourusername/ceypto-fullstack.git
cd ceypto-fullstack

```


2. **Cài đặt Backend**
```bash
cd backend
npm install
cp .env.example .env
npm run start:dev

```


3. **Cài đặt Frontend**
```bash
cd frontend
npm install
cp .env.example .env
npm run dev

```



---

## 📈 Định Hướng Phát Triển

* [ ] Tích hợp hệ thống thông báo biến động giá qua Telegram/Email.
* [ ] Sử dụng AI để dự đoán xu hướng giá ngắn hạn.
* [ ] Xây dựng tính năng Social Trading (theo dõi danh mục của người dùng khác).
