# 🛍️ Brothers Shopping

A premium full-stack e-commerce platform built for modern online buyers in Ethiopia.  
Browse, order, and manage fashion products with a beautiful and fast experience.

---

## 📁 Project Structure

```text
Brothers-shopping/
├── allure-frontend/          # Next.js 15 Frontend (Storefront + Admin)
│   └── allure-backend/       # Node.js + Express + Prisma Backend
```

---

## ✨ Features

- 🛒 **Product Catalog** — Browse with filters, search, and categories
- 📦 **Order Management** — Place and track orders easily
- 💳 **Manual Payment Flow** — Telebirr, CBE, Cash on Delivery
- 🎨 **Custom Pre-orders** — Request items from SHEIN or Turkey
- ❤️ **Wishlist** — Save favorites (works for guests too)
- ⭐ **Reviews** — Verified purchase reviews
- 📱 **Mobile Friendly** — Fully responsive with mobile bottom nav
- 🔐 **Admin Dashboard** — Manage products, orders, customers, content
- 🌙 **Dark/Light Mode** — Admin panel supports theme switching
- 📝 **CMS** — Edit hero, banners, and social links from the dashboard

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 15, TypeScript, Tailwind CSS v4 |
| State | Zustand (with localStorage persistence) |
| Forms | React Hook Form + Zod |
| Backend | Node.js, Express.js v5, TypeScript |
| Database | PostgreSQL + Prisma ORM |
| Auth | JWT (Access Token + Refresh Token) |
| Security | bcrypt, RBAC (CUSTOMER / ADMIN / STAFF) |

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL
- npm

### 1. Clone the repository

```bash
git clone https://github.com/aman-9496/Brothers_shopping.git
cd Brothers_shopping
```

### 2. Backend Setup

```bash
cd allure-frontend/allure-backend
npm install
```

Create `.env` file:
```env
PORT=5000
DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@localhost:5432/brothersdb?schema=public"
JWT_SECRET="your_jwt_secret"
NODE_ENV=development
```

```bash
npx prisma generate
npx prisma migrate dev
npm run seed:admin
npm run dev
```

### 3. Frontend Setup

```bash
cd allure-frontend
npm install
```

Create `.env.local` file:
```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

```bash
npm run dev
```

- Frontend: [http://localhost:3000](http://localhost:3000)
- Backend: [http://localhost:5000](http://localhost:5000)

---

## 🔐 Admin Access

Go to [http://localhost:3000/admin/login](http://localhost:3000/admin/login)

Run the seed command to create the admin user:
```bash
cd allure-frontend/allure-backend
npm run seed:admin
```

---

## 📸 Pages

| Page | URL |
|---|---|
| Home | `/` |
| Catalog | `/catalog` |
| Product Detail | `/product/[id]` |
| Cart | `/cart` |
| Checkout | `/checkout` |
| Wishlist | `/account/wishlist` |
| Track Order | `/track-order` |
| Custom Pre-order | `/custom-preorder` |
| Admin Dashboard | `/admin/dashboard` |

---

## 👨‍💻 Developer

Built with ❤️ by **Amanu Muhammed**  
GitHub: [@aman-9496](https://github.com/aman-9496)
