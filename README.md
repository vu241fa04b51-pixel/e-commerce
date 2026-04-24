# E-COMMERCE — Full Stack Setup Guide

## Project Structure

```
project/
├── backend/
│   ├── server.js        ← Node.js backend (Express + MongoDB)
│   └── package.json
└── public/
    ├── index.html       ← Main shop page (with auth navbar)
    └── login.html       ← Login / Register page
```

---

## Why Data Wasn't Being Stored

The original project used an **in-memory JavaScript object** as a fake database:

```js
// OLD (data lost on every server restart ❌)
const db = { users: [], orders: [] };
```

This has been replaced with **MongoDB + Mongoose**, so all data is now
persisted to disk and survives server restarts.

---

## Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [MongoDB](https://www.mongodb.com/try/download/community) installed and running locally  
  **OR** a free [MongoDB Atlas](https://www.mongodb.com/atlas) cloud cluster

---

## 1. Start MongoDB

### Option A — Local MongoDB
```bash
# macOS (Homebrew)
brew services start mongodb-community

# Ubuntu / Debian
sudo systemctl start mongod

# Windows
net start MongoDB
```
Default URI: `mongodb://127.0.0.1:27017/ecommerce`

### Option B — MongoDB Atlas (Cloud)
1. Create a free cluster at https://cloud.mongodb.com
2. Click **Connect → Drivers** and copy your connection string
3. Pass it as an environment variable (see step 3 below)

---

## 2. Install & Run the Backend

```bash
cd backend
npm install       # installs express, mongoose, bcryptjs, jsonwebtoken, etc.
npm start         # production
# or
npm run dev       # development with auto-reload (nodemon)
```

Server starts at: **http://localhost:3000**

---

## 3. Environment Variables (optional)

Create a `.env` file in `backend/` or pass variables inline:

```bash
# Custom MongoDB URI (Atlas example)
MONGO_URI=mongodb+srv://user:pass@cluster.mongodb.net/ecommerce \
JWT_SECRET=your_super_secret_key \
node server.js
```

| Variable    | Default                                      | Description              |
|-------------|----------------------------------------------|--------------------------|
| `MONGO_URI` | `mongodb://127.0.0.1:27017/ecommerce`        | MongoDB connection string |
| `JWT_SECRET`| `ecommerce_jwt_secret_2025_change_in_prod`   | JWT signing secret        |
| `PORT`      | `3000`                                       | HTTP port                 |

---

## 4. Serve the Frontend

**Option A — Let Node.js serve it (simplest):**

Move `public/` to the same root level as `backend/` and the server will
automatically serve it at `http://localhost:3000`.

**Option B — VS Code Live Server:**

Open `public/index.html` with Live Server (default: `http://127.0.0.1:5500`).

> ⚠️ If using Option B, update `API_BASE` in `index.html` and `API` in
> `login.html` to match your backend URL (`http://localhost:3000`).

---

## API Endpoints

| Method | Endpoint             | Auth? | Description          |
|--------|----------------------|-------|----------------------|
| POST   | /api/auth/register   | ✗     | Create new account   |
| POST   | /api/auth/login      | ✗     | Login, returns JWT   |
| GET    | /api/auth/me         | ✓     | Get current user     |
| POST   | /api/orders          | ✓     | Place an order       |
| GET    | /api/orders          | ✓     | List user's orders   |
| GET    | /api/orders/:id      | ✓     | Get order by ID      |
| GET    | /api/health          | ✗     | Server health check  |

Authentication uses **JWT Bearer tokens** in the `Authorization` header.

---

## MongoDB Collections

After running the server, two collections are created in the `ecommerce` database:

| Collection | Description                              |
|------------|------------------------------------------|
| `users`    | Registered user accounts (hashed passwords) |
| `orders`   | All placed orders linked to user IDs     |

You can inspect them with:
- [MongoDB Compass](https://www.mongodb.com/products/compass) (GUI)
- `mongosh` CLI: `use ecommerce` → `db.users.find()`

---

## Production Checklist

1. **Change `JWT_SECRET`** — never use the default in production
2. **Restrict CORS** — `cors({ origin: 'https://yourdomain.com' })`
3. **Use HTTPS** — deploy behind Nginx / Caddy with SSL
4. **Use MongoDB Atlas** — managed, backed-up cloud database
5. **Add `.env` support** — install `dotenv` and load `process.env` from a file

---

## Features

- ✅ MongoDB persistence — data survives server restarts
- ✅ Mongoose schemas with validation
- ✅ Login / Register page (matching e-commerce theme)
- ✅ JWT authentication with 7-day token expiry
- ✅ Password hashing with bcrypt (12 rounds)
- ✅ Auth-aware navbar (shows user avatar + dropdown when logged in)
- ✅ Checkout requires login (redirects to login page)
- ✅ Auto-fills checkout form with logged-in user's name & email
- ✅ Orders saved to MongoDB when logged in
- ✅ Graceful fallback — shop works even if backend is offline
