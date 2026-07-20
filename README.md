# 🛍️ Bazaario

> A modern, full-stack e-commerce platform built with the MERN stack, featuring secure authentication, seamless shopping experience, online payments, and an intuitive admin dashboard.

![React](https://img.shields.io/badge/React-19-blue?logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Backend-green?logo=node.js)
![Express](https://img.shields.io/badge/Express.js-API-black?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-green?logo=mongodb)
![JWT](https://img.shields.io/badge/JWT-Authentication-orange)
![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-Styling-38BDF8?logo=tailwindcss)

---

## 📖 Overview

Bazaario is a feature-rich online shopping platform that delivers a complete e-commerce experience for both customers and administrators. The application includes secure authentication, product browsing, cart management, order processing, online payment integration, and an admin panel for managing products, users, and orders.

The project follows a scalable MERN architecture with a responsive UI to provide a smooth shopping experience across all devices. The architecture and technology choices align with modern full-stack e-commerce development practices. :contentReference[oaicite:0]{index=0}

---

## ✨ Features

### 👤 User Features

- Secure JWT Authentication
- User Registration & Login
- Browse Products
- Search & Filter Products
- Product Categories
- Product Details Page
- Shopping Cart
- Wishlist
- Address Management
- Checkout Process
- Online Payment Integration
- Order History
- Order Tracking
- Responsive Design

### 🛠️ Admin Features

- Admin Dashboard
- Add/Edit/Delete Products
- Manage Categories
- Order Management
- User Management
- Inventory Management
- Sales Overview
- Image Upload Support

---

## 🏗️ Tech Stack

### Frontend

- React.js
- Tailwind CSS
- React Router
- Axios
- Redux / Context API

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Bcrypt.js

### Other Tools

- Cloudinary (Image Storage)
- Razorpay / Payment Gateway
- Git & GitHub

---

## 📂 Project Structure

```
Bazaario/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── services/
│   │   └── App.jsx
│
├── server/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── config/
│   └── server.js
│
├── README.md
└── package.json
```

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/ankitpatidar3739/bazaario.git

cd bazaario
```

### 2. Install Dependencies

Frontend

```bash
cd client
npm install
```

Backend

```bash
cd ../server
npm install
```

### 3. Configure Environment Variables

Create a `.env` file inside the server directory.

Example:

```env
PORT=5000

MONGODB_URI=your_mongodb_uri

JWT_SECRET=your_jwt_secret

CLOUDINARY_NAME=your_cloudinary_name

CLOUDINARY_API_KEY=your_api_key

CLOUDINARY_API_SECRET=your_api_secret

RAZORPAY_KEY_ID=your_key

RAZORPAY_SECRET=your_secret
```

---

## ▶️ Running the Project

Start Backend

```bash
cd server
npm run dev
```

Start Frontend

```bash
cd client
npm run dev
```

Open:

```
http://localhost:5173
```

---

## 📸 Screenshots

Add screenshots here.

```
assets/
├── home.png
├── products.png
├── cart.png
├── checkout.png
└── admin-dashboard.png
```

---

## 🔐 Authentication

- JWT Based Authentication
- Password Hashing using Bcrypt
- Protected Routes
- Admin Authorization

---

## 💳 Payment

Integrated payment gateway for secure online transactions.

Features include:

- Secure Checkout
- Order Confirmation
- Payment Verification

---

## 📈 Future Improvements

- Product Reviews & Ratings
- Coupons & Discounts
- AI Product Recommendations
- Live Chat Support
- Email Notifications
- Analytics Dashboard
- Multi-vendor Support
- PWA Support

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository

2. Create your feature branch

```bash
git checkout -b feature/your-feature
```

3. Commit your changes

```bash
git commit -m "Added new feature"
```

4. Push to GitHub

```bash
git push origin feature/your-feature
```

5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

⭐ If you found this project helpful, don't forget to **Star** the repository!
