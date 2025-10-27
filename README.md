Jukebox prototype (public + admin)
==================================
Structure:
  /backend  - Node.js backend (Express + Socket.IO + SQLite)
  /frontend - React frontend (Vite)

Quickstart (local):
  # 1) Backend
  cd backend
  npm install
  cp .env.example .env
  # edit .env to set ADMIN_PASSWORD and JWT_SECRET
  node index.js

  # 2) Frontend
  cd frontend
  npm install
  npm run dev

Admin:
  Visit http://localhost:3000/admin
  Log in with the ADMIN_PASSWORD defined in backend/.env
