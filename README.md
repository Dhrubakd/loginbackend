# Backend - Login System

Node.js + Express + MySQL backend for authentication system.

## 📋 Prerequisites

- Node.js (v14 or higher)
- MySQL Server
- npm or yarn

## 🚀 Setup Instructions

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Create a `.env` file in the backend directory (copy from `.env.example`):
```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=login_db
DB_PORT=3306
JWT_SECRET=your_secret_key
JWT_EXPIRE=7d
```

### 3. Setup MySQL Database
Run the SQL script to create the database and table:
```bash
mysql -u root -p < database.sql
```

Or manually execute the SQL commands in MySQL:
```sql
CREATE DATABASE IF NOT EXISTS login_db;
USE login_db;
-- Then run the table creation commands from database.sql
```

### 4. Start the Server

**Development mode (with auto-reload):**
```bash
npm run dev
```

**Production mode:**
```bash
npm start
```

Server will run on `http://localhost:5000`

## 📡 API Endpoints

### Authentication Routes

#### Register User
- **POST** `/api/auth/register`
- **Body:**
  ```json
  {
    "fullName": "John Doe",
    "email": "john@example.com",
    "password": "password123"
  }
  ```

#### Login User
- **POST** `/api/auth/login`
- **Body:**
  ```json
  {
    "email": "john@example.com",
    "password": "password123"
  }
  ```

#### Get User Profile (Protected)
- **GET** `/api/auth/profile`
- **Headers:**
  ```
  Authorization: Bearer <your_jwt_token>
  ```

#### Health Check
- **GET** `/api/health`

## 📁 Project Structure

```
backend/
├── config/
│   └── database.js       # MySQL connection
├── controllers/
│   └── authController.js # Authentication logic
├── middleware/
│   └── authMiddleware.js # JWT verification
├── routes/
│   └── authRoutes.js     # API routes
├── .env                  # Environment variables
├── .env.example          # Environment template
├── .gitignore
├── database.sql          # Database schema
├── package.json
└── server.js             # Main application file
```

## 🔒 Security Features

- Password hashing with bcryptjs
- JWT token authentication
- CORS enabled
- Environment variables for sensitive data
- SQL injection protection with parameterized queries

## 🛠️ Technologies Used

- **Express.js** - Web framework
- **MySQL2** - Database driver
- **bcryptjs** - Password hashing
- **jsonwebtoken** - JWT authentication
- **dotenv** - Environment configuration
- **cors** - Cross-origin resource sharing
- **nodemon** - Development auto-reload
