# 📝 Blog Platform

A full-stack **Blog Platform** built using **HTML, CSS, JavaScript, Node.js, Express.js, MongoDB, and JWT Authentication**. This project allows users to register, log in, create blog posts, manage posts, and interact with comments securely.

---

## 🚀 Features

* 👤 User Registration
* 🔐 User Login with JWT Authentication
* ✍️ Create Blog Posts
* 📖 View All Blog Posts
* 📄 View Single Blog Post
* ✏️ Update Blog Posts
* 🗑️ Delete Blog Posts
* 💬 Add Comments
* ❌ Delete Comments
* 🔒 Protected Routes using JWT

---

## 🛠️ Technologies Used

### Frontend

* HTML5
* CSS3
* Bootstrap 5
* JavaScript (ES6)

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Authentication

* JSON Web Token (JWT)
* bcrypt.js

---

## 📁 Project Structure

```text
Blog-Platform/
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── server.js
│   └── .env
│
├── frontend/
│   ├── js/
│   ├── css/
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── createPost.html
│   └── post.html
│
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Blog-Platform.git
```

### 2. Navigate to the project

```bash
cd Blog-Platform
```

### 3. Install backend dependencies

```bash
cd backend
npm install
```

### 4. Create a `.env` file

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

### 5. Start the backend server

```bash
npm start
```

---

## 🌐 API Endpoints

| Method | Endpoint             | Description         |
| ------ | -------------------- | ------------------- |
| POST   | `/api/auth/register` | Register a new user |
| POST   | `/api/auth/login`    | Login user          |
| GET    | `/api/posts`         | Get all posts       |
| GET    | `/api/posts/:id`     | Get a single post   |
| POST   | `/api/posts`         | Create a post       |
| PUT    | `/api/posts/:id`     | Update a post       |
| DELETE | `/api/posts/:id`     | Delete a post       |
| POST   | `/api/comments/:id`  | Add a comment       |
| DELETE | `/api/comments/:id`  | Delete a comment    |

---

## 📸 Screenshots

Add screenshots of:

* Login Page
* Register Page
* Dashboard
* Create Post
* Single Post
* Comments Section

---

## 🔮 Future Enhancements

* ❤️ Like and Unlike Posts
* 🔍 Search Posts
* 📂 Category Filtering
* 👤 User Profile
* 📱 Responsive Design Improvements
* ☁️ Deploy to Render/Vercel

---

## 👩‍💻 Author

**Pooja R**

---

## 📄 License

This project is created for learning and educational purposes.
