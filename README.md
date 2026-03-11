# MERN E-Commerce Web Application

A full-stack **E-Commerce web application** built using the **MERN Stack** (MongoDB, Express, React, Node.js).
The project includes product browsing, user authentication, order management, and payment integration.

---

## 🚀 Tech Stack

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT Authentication
* Stripe Payment API
* Cloudinary (Image Upload)

### Frontend

* React.js
* Redux
* React Router
* Material-UI
* Axios
* Chart.js

---

## 📂 Project Structure

```
MERN_Project_E-Commerce
│
├── backend
│   ├── server.js
│   ├── controllers
│   ├── routes
│   ├── models
│   ├── middleware
│   └── utils
│
├── frontend
│   ├── public
│   ├── src
│   ├── package.json
│   └── components
│
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```
git clone https://github.com/Hemanthg2656/MERN_Project_E-Commerce.git
```

### 2️⃣ Navigate to Project Folder

```
cd MERN_Project_E-Commerce
```

---

## 🔧 Backend Setup

Install backend dependencies:

```
npm install
```

Run the backend server:

```
npm run dev
```

Server runs on:

```
http://localhost:4000
```

---

## 🎨 Frontend Setup

Open another terminal.

```
cd frontend
npm install
npm start
```

Frontend runs on:

```
http://localhost:3000
```

---

## 🔐 Environment Variables

Create a `.env` file in the root folder.

Example:

```
PORT=4000
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_jwt_secret

CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_key
CLOUDINARY_API_SECRET=your_cloudinary_secret

STRIPE_API_KEY=your_stripe_api_key
```

---

## 💳 Features

* User Authentication (JWT)
* Product Listing
* Product Details
* Add to Cart
* Order Placement
* Payment Integration (Stripe)
* Admin Dashboard
* Product Management
* Order Management


