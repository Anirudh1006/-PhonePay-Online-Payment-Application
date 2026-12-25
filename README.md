# 💳 PhonePay – Online Payment Application

PhonePay is a MERN stack-based digital payment application designed to simulate online money transfers, user authentication, wallet management, and transaction tracking.

The project focuses on secure backend development, RESTful APIs, database management, and digital payment workflows.

## 🚀 Features

- User registration and login
- JWT-based authentication
- Password hashing using bcrypt
- Digital wallet management
- Money transfer between users
- Balance enquiry
- Transaction history
- Protected API routes
- Responsive user interface

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend |
| Node.js | Backend runtime |
| Express.js | Backend framework |
| MongoDB | Database |
| Mongoose | Database modelling |
| JWT | Authentication |
| bcrypt | Password hashing |
| Postman | API testing |
| Git & GitHub | Version control |

## 📂 Project Structure

```text
PhonePay/
├── frontend/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── server.js
│   ├── package.json
│   └── .env
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd PhonePay
```

### 2. Install backend dependencies

```bash
cd backend
npm install
```

### 3. Configure environment variables

Create a `.env` file inside the backend directory.

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

### 4. Start the backend server

```bash
npm run dev
```

### 5. Start the frontend

```bash
cd ../frontend
npm install
npm run dev
```

## 🔐 Security

- Password encryption through secure hashing
- Token-based authentication
- Protected routes
- Environment variables for sensitive credentials

## 🎯 Learning Objectives

- Building RESTful APIs
- Implementing authentication and authorization
- Managing MongoDB databases
- Understanding financial transaction workflows
- Developing scalable backend architecture

## 🔮 Future Improvements

- UPI payment integration
- QR code payments
- OTP verification
- Two-factor authentication
- Transaction notifications
- Atomic database transactions
- API rate limiting
- Swagger API documentation
- Docker deployment

## ⚠️ Disclaimer

This application is developed for educational and demonstration purposes. It does not process real financial transactions.

## 👨‍💻 Developer

**Anirudh Kumar Thakur**

- GitHub: https://github.com/Anirudh1006
- LinkedIn: https://linkedin.com/in/anirudh1010/

## ⭐ Support

If you find this project useful, consider giving the repository a star!
