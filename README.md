# Node.js Authentication System

A clean, beginner-friendly backend authentication API built with **Node.js**, **Express**, **MongoDB (Mongoose)**, **bcryptjs**, and **JWT (Access Token)** with straightforward **`if / else` validation**.

## Features

- User Sign Up (`POST /api/auth/signup`) with `name`, `email`, and `password`
- User Login (`POST /api/auth/login`) with `email` and `password`
- Protected Profile Route (`GET /api/auth/profile`) using JWT Access Token
- Input validation using simple `if / else` statements
- Password hashing with `bcryptjs`
- MongoDB database connection via `mongoose`

## Folder Structure

```text
node-auth-system/
├── config/
│   └── db.js               # MongoDB connection
├── middleware/
│   └── authMiddleware.js   # JWT access token verification
├── models/
│   └── User.js             # Mongoose User schema
├── routes/
│   └── authRoutes.js       # signup, login, and profile routes
├── .env.example            # Environment variable template
├── .gitignore
├── package.json
├── server.js               # App entry point
└── README.md
```

## Setup Instructions

1. **Install Node.js** (LTS version) from https://nodejs.org/ if not already installed.
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Create `.env` file** by copying `.env.example`:
   ```bash
   copy .env.example .env
   ```
   Update `MONGO_URI` with your local MongoDB or MongoDB Atlas connection string, and change `JWT_SECRET` to a strong secret.
4. **Run the server:**
   ```bash
   npm start
   ```
   Or for auto-reload during development:
   ```bash
   npm run dev
   ```

## API Endpoints (Test with Postman or curl)

### 1. Sign Up
- **Method:** `POST`
- **URL:** `http://localhost:5000/api/auth/signup`
- **Body (JSON):**
  ```json
  {
    "name": "Rahim Ahmed",
    "email": "rahim@example.com",
    "password": "password123"
  }
  ```

### 2. Login
- **Method:** `POST`
- **URL:** `http://localhost:5000/api/auth/login`
- **Body (JSON):**
  ```json
  {
    "email": "rahim@example.com",
    "password": "password123"
  }
  ```
- Returns an `accessToken`.

### 3. Get Profile (Protected Route)
- **Method:** `GET`
- **URL:** `http://localhost:5000/api/auth/profile`
- **Header:**
  ```text
  Authorization: Bearer <your_accessToken>
  ```
