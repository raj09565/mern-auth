# MERN Auth (JWT)
Simple login/signup with protected profile.
Requirements
- Node.js 18+
- MongoDB 6+ (path below)

Start MongoDB (PowerShell)
- Create dir: `New-Item -ItemType Directory -Force -Path C:\data\db`
- Run: `& "C:\Users\obito\AppData\Local\Programs\PhpWebStudy-Data\app\mongodb-8.2.1\bin\mongod.exe" --dbpath "C:\\data\\db"`

Backend
- Path: `c:\Rajesh\mern-auth\backend`
- Env: edit `.env` (PORT, MONGODB_URI, JWT_SECRET)
- Install: `npm install`
- Run: `npm run dev` → “MongoDB connected”, “Server running on 5000”

Frontend
- Path: `c:\Rajesh\mern-auth\client`
- Env: `.env` has `VITE_API_BASE_URL=http://localhost:5000`
- Install: `npm install`
- Run: `npm run dev`, open http://localhost:5173

API Endpoints
- POST `/api/auth/register` (name, email, password)
- POST `/api/auth/login` ⇒ { token }
- GET `/api/user/profile` with `Authorization: Bearer <token>`

UI Flow
- Pages: `/register`, `/login`, `/profile`; Logout clears token
