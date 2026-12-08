# 💬 Conectify — Chat App

A modern MERN-based one-to-one messaging application with JWT authentication, image sharing, and a clean, responsive interface.

Conectify is a collaborative full-stack development project focused on building a reliable, scalable, and user-friendly messaging platforms.

---

## ✨ Features

- 🔐 JWT-based user authentication
- 👤 User registration and login
- 💬 One-to-one messaging
- 🖼️ Image upload support
- 🍪 Cookie-based authentication
- 📱 Responsive React interface
- 🗄️ MongoDB database integration
- ⚡ RESTful backend APIs

---

## 🛠️ Tech Stack

### Frontend
- React.js
- JavaScript
- Tailwind CSS

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- Multer

---

## 📁 Project Structure

```text
Chat-App/
│
├── chatapp/             # React Frontend
├── controllers/         # Business logic
├── middlewares/         # Authentication middleware
├── models/              # MongoDB models
├── routes/              # API routes
├── uploads/             # Uploaded images
│
├── config.js
├── index.js             # Express server
└── package.json
```

---

## 🚀 Getting Started

### 1. Clone Repository

```bash
git clone https://github.com/amritesh-ak/Chat-App.git
cd Chat-App
```

### 2. Install Backend Dependencies

```bash
npm install
```

### 3. Install Frontend Dependencies

```bash
cd chatapp
npm install
cd ..
```

### 4. Configure Environment Variables

Create a `.env` file in the project root.

```env
PORT=8005
MONGO_URI=mongodb://127.0.0.1:27017/chatapp
JWT_SECRET=your_secret_key
```

### 5. Start Backend

```bash
npm start
```

### 6. Start Frontend

Open another terminal from the project root.

```bash
cd chatapp
npm start
```

**Frontend:** `http://localhost:3000`

**Backend:** `http://localhost:8005`

---

## 🚧 Development Roadmap

- [x] User registration and authentication
- [x] JWT-based login
- [x] One-to-one messaging
- [x] Image uploads
- [x] MongoDB integration
- [x] REST API architecture
- [ ] Real-time messaging using Socket.IO
- [ ] Online/offline status
- [ ] Typing indicators
- [ ] Message reactions
- [ ] File sharing
- [ ] Message read receipts
- [ ] Dark mode
- [ ] Group chats
- [ ] Notifications
- [ ] Automated testing
- [ ] Production deployment

---

## 👥 Development Team

| Name | Role | GitHub |
|---|---|---|
| Amritesh Kumar | Creator & Lead Developer | [@amritesh-ak](https://github.com/amritesh-ak) |
| Sakshi Sonkar | Project Collaborator | [@sakshisonkar](https://github.com/sakshisonkar) |

---

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome.

Areas for contribution include:

- Frontend and backend development
- UI/UX improvements
- Real-time communication features
- Bug fixes and performance optimisation
- Security improvements
- Testing and documentation

### Contribution Workflow

1. Fork or clone the repository.
2. Create a feature branch.
3. Implement and test your changes.
4. Commit changes with a descriptive message.
5. Submit a pull request for review.

---

## 📚 Learning Goals

- MERN stack architecture
- REST API design
- Authentication and authorisation
- MongoDB data modelling
- Secure file uploads
- Real-time communication
- Collaborative software development
- Version control and code review
- Production deployment

---

## 🎯 Project Vision

The long-term goal of Conectify is to evolve into a maintainable messaging platform that serves as a practical learning resource for developers exploring full-stack development and real-time communication technologies.

---

## 📄 License

This project is currently developed for learning, experimentation, and collaborative software development. Open-source licensing is pending.

---

⭐ Suggestions, feedback, and contributions are appreciated.
