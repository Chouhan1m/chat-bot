# Real-Time Chat Application (`chat-bot`)

A full-stack real-time 1:1 messaging application built with the **MERN** stack (**MongoDB, Express.js, React.js, Node.js**) and **Socket.io**, featuring JWT authentication via HTTP-only cookies and live online presence tracking.

---

## Features

- **Real-Time Messaging**: Instant 1:1 message delivery and notification sounds powered by **Socket.io** (`backend/sockets/socket.js`).
- **Live Online Presence**: Tracks active users in `userSocketMap` and broadcasts `getOnlineUsers` updates across connected clients.
- **Authentication & Security**:
  - Salted password hashing with **bcryptjs**.
  - **JWT** stored in `httpOnly`, `sameSite: 'strict'` cookies (`backend/utils/generateToken.utils.js`) to mitigate XSS and CSRF.
  - Protected API routes guarded by `protectRoute` middleware (`backend/middleware/protectRoute.js`).
- **Concurrent Persistence**: Saves `Conversation` and `Message` updates concurrently via `Promise.all` before emitting real-time socket events.
- **Responsive UI**: Built with **React + Vite**, **Tailwind CSS**, and **DaisyUI** (`AuthContext`, `SocketContext`, and custom hooks).

---

## Architecture & Tech Stack

- **Frontend**: React.js, Vite, Tailwind CSS, DaisyUI, Zustand / React Context, `socket.io-client`
- **Backend**: Node.js, Express.js, Socket.io, Mongoose, JSON Web Token (`jsonwebtoken`), `bcryptjs`, `cookie-parser`
- **Database**: MongoDB (`User`, `Message`, `Conversation` schemas)

### API Endpoints

| Group | Method & Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| Auth | `POST /api/auth/signup` | Public | Register user and issue JWT cookie |
| Auth | `POST /api/auth/login` | Public | Authenticate user and issue JWT cookie |
| Auth | `POST /api/auth/logout` | Public | Clear JWT cookie |
| Users | `GET /api/users/` | `protectRoute` | Fetch sidebar contacts (excluding self) |
| Messages | `GET /api/messages/:id` | `protectRoute` | Load conversation history (`.populate('messages')`) |
| Messages | `POST /api/messages/send/:id` | `protectRoute` | Persist message and emit Socket.io event |

---

## Local Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Chouhan1m/chat-bot.git
   cd chat-bot
   ```

2. **Install dependencies**:
   ```bash
   npm install
   npm install --prefix frontend
   ```

3. **Configure environment variables** (create `.env` in root):
   ```env
   PORT=5000
   MONGO_DB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   NODE_ENV=development
   ```

4. **Run the app** (in two terminals):
   ```bash
   # Backend (Express + Socket.io)
   npm run server

   # Frontend (React + Vite)
   npm run dev --prefix frontend
   ```
