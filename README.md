
# 🛒 MERN E-Commerce Website

A full-stack E-Commerce platform built using the **MERN** stack with separate folders for `frontend`, `backend`, and `admin` panel.  
Styled with **Tailwind CSS** and fully integrated with payment gateways (Stripe & Razorpay), image uploads, and authentication.

---

## 📁 Project Structure

```
root/
│
├── backend/         # Express API with MongoDB, JWT, Cloudinary, Stripe/Razorpay
│
├── frontend/        # Customer-facing website (React + Vite + Tailwind CSS)
│
└── admin/           # Admin dashboard (React + Vite + Tailwind CSS)
```

---

## ⚙️ Tech Stack

### Backend:
- **Express.js**
- **MongoDB + Mongoose**
- **JWT Authentication**
- **Cloudinary (for image uploads)**
- **Multer**
- **Stripe + Razorpay**
- **dotenv**

### Frontend & Admin (React + Vite):
- **Axios**
- **React Router DOM**
- **React Toastify**
- **Tailwind CSS**

---

## 🧑‍💻 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/EKANSHAMAN/MERN-E-commerce.git
cd your-repo
```

---

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install express cors dotenv mongoose cloudinary jsonwebtoken multer validator bcrypt nodemon razorpay stripe

# Create .env file
touch .env
```

#### `.env` sample:
```env
MONGODB_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret
ADMIN_EMAIL=your_admin_email
ADMIN_PASSWORD=your_admin_password
```

#### Start backend server:
```bash
npm nodemon server.js
```

> Ensure `server.js` or `app.js` is correctly configured to use routers, middleware, error handlers, DB connection, etc.

---

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install axios react-router-dom react-toastify

# Install Tailwind CSS
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

#### `tailwind.config.js`
```js
content: [
  "./index.html",
  "./src/**/*.{js,ts,jsx,tsx}",
]
```

#### `src/index.css`
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

#### Run frontend
```bash
npm run dev
```

---

### 4. Admin Panel Setup

```bash
cd admin

# Install dependencies
npm install axios react-router-dom react-toastify

# Install Tailwind CSS
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

#### Use the same Tailwind setup steps as frontend.

#### Run admin dashboard
```bash
npm run dev
```

---

## 🧩 Features

- 🔐 Authentication & Role-based access
- 🛒 Add to cart, wishlist, checkout
- 💳 Stripe & Razorpay payments
- 🖼️ Image uploads via Cloudinary
- 🧑‍🏫 Admin dashboard for products/orders/users
- 📦 Product filtering, sorting, and pagination
- 📱 Responsive UI using Tailwind CSS
- ✅ Toast notifications & form validations

---

## 🧪 Coming Soon

- Review & rating system  
- Order tracking  
- Email notifications  
- PWA Support

---

## 💡 Tips

- Ensure MongoDB URI includes a valid DB name.
- Don’t forget to add `.env` to `.gitignore`.
- Use HTTPS for production.

---

## 📝 License

This project is licensed under the MIT License.

---

## 🔗 Author

**Ekansh Narayan Mishra**  
[GitHub](https://github.com/EKANSHAMAN) • [LinkedIn](https://www.linkedin.com/in/ekansh-narayan-mishra-9b1121219/)
