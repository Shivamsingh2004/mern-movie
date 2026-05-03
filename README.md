# Full Stack MERN Movies App

A professional, production-ready movies application built with the MERN stack (MongoDB, Express, React, Node.js). This project is optimized for deployment on **Render** (Backend) and **Vercel** (Frontend).

## 📁 Project Structure

This project follows a clean, decoupled architecture:
- `backend/`: Node.js/Express API with MongoDB connection and JWT authentication.
- `frontend/`: React + Vite application with Redux Toolkit for state management.

## 🚀 Features

- **User Authentication**: Secure signup, login, and profile management using JWT stored in HTTP-only cookies.
- **Movie Browsing**: Filter movies by genre, year, and popularity.
- **Search**: Real-time movie search functionality.
- **Admin Dashboard**: Manage movies, categories, and users.
- **Responsive Design**: Styled with Tailwind CSS for a premium look on all devices.
- **File Uploads**: Supports movie posters/images via Multer.

## 🛠️ Local Development

### 1. Backend Setup
```bash
cd backend
npm install
# Configure your .env file
npm run dev
```

### 2. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

## 🌐 Deployment

### Backend (Render)
1. Set the root directory to `backend`.
2. Connect your MongoDB Atlas string to the `MONGO_URI` environment variable.
3. Set `NODE_ENV` to `production`.
4. Set `FRONTEND_URL` to your Vercel deployment URL.

### Frontend (Vercel)
1. Set the root directory to `frontend`.
2. Add `VITE_BACKEND_URL` environment variable pointing to your Render backend URL.

## 📄 License
MIT
