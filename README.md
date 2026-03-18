# Task Management API 🚀

A robust task management backend built with **Node.js**, **TypeScript**, and **Prisma**. It features secure authentication (JWT) and a fully validated CRUD for task management.

## 🛠️ Tech Stack
- **Node.js** + **TypeScript**
- **Express.js** (Web Server)
- **Prisma** (ORM)
- **PostgreSQL** (Neon.tech)
- **JWT** (Authentication)
- **Zod** (Validation)
- **bcrypt** (Password Hashing)

## 📦 Features
- **User Authentication**: Register, Login, Logout with Access/Refresh tokens.
- **Task CRUD**: Create, Read, Update, Delete tasks.
- **Advanced Filtering**: Search by title, filter by status (Pending/Completed), and pagination.
- **Type Safety**: Full TypeScript integration from database to routes.
- **Standardized Responses**: Consistent JSON response formatting across all endpoints.

## 🚀 Getting Started

### 1. Installation
```bash
npm install
```

### 2. Environment Setup
Create a `.env` file in the root:
```env
DATABASE_URL="postgresql://user:pass@host/db?sslmode=require"
ACCESS_TOKEN_SECRET="your_secret"
REFRESH_TOKEN_SECRET="your_secret"
PORT=5000
FRONTEND_URL="http://localhost:3000"
```

### 3. Initialize Database
```bash
npx prisma db push
```

### 4. Run Development Server
```bash
npm run dev
```

## 📜 Available Scripts
- `npm run dev`: Start development server with nodemon.
- `npm run build`: Generate Prisma client and compile TypeScript.
- `npm start`: Run the compiled production server.

## 🌐 API Endpoints

### Auth
- `POST /auth/register`: Create a new user.
- `POST /auth/login`: Authenticate user and get tokens.
- `POST /auth/refresh`: Get a new access token using a refresh token.
- `POST /auth/logout`: Invalidate the refresh token and logout.

### Tasks
- `GET /tasks`: Get paged tasks with search/filter.
- `POST /tasks`: Create a new task.
- `GET /tasks/:id`: Get a specific task.
- `PATCH /tasks/:id`: Update task details.
- `DELETE /tasks/:id`: Remove a task.
- `PATCH /tasks/:id/toggle`: Toggle status between PENDING and COMPLETED.

## ☁️ Deployment
This API is optimized for **Render** and uses **Neon** (PostgreSQL).
Ensure `DATABASE_URL` is set in your environment variables on Render.
