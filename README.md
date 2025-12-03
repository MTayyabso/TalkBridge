<h1 align="center">🌉 TalkBridge - Language Exchange Platform 🌉</h1>

<p align="center">
  <img src="https://raw.githubusercontent.com/yourusername/talkbridge/main/frontend/public/logo.png" alt="TalkBridge Logo" width="200"/>
</p>

<p align="center">
  <strong>Connect with language partners worldwide through real-time video calls and chat</strong>
</p>

<p align="center">
  Bridging conversations across the world 🌍
</p>

---

TalkBridge is a modern language exchange platform designed for language enthusiasts to find partners, practice conversations, and build meaningful connections across borders.

### ✨ Key Features:

- 💬 **Real-time Chat** - Instant messaging with typing indicators and reactions
- 📹 **HD Video Calls** - 1-on-1 and group video calls with screen sharing & recording
- 🔐 **Secure Authentication** - JWT-based auth with protected routes
- 🌍 **Smart Matching** - Find partners based on native/learning languages
- 🎨 **32 UI Themes** - Customize your experience with DaisyUI themes
- 👥 **Friend System** - Send/receive friend requests and build your network
- ⚡ **Modern Tech Stack** - React, Express, MongoDB, Stream.io, TailwindCSS
- 📱 **Responsive Design** - Works seamlessly on desktop and mobile
- 🚀 **Production Ready** - Optimized build and deployment scripts

---

## 🧪 .env Setup

### Backend (`/backend`)

```
PORT=5001
MONGO_URI=your_mongo_uri
STEAM_API_KEY=your_steam_api_key
STEAM_API_SECRET=your_steam_api_secret
JWT_SECRET_KEY=your_jwt_secret
NODE_ENV=development
```

### Frontend (`/frontend`)

```
VITE_STREAM_API_KEY=your_stream_api_key
```

---

## 🔧 Run the Backend

```bash
cd backend
npm install
npm run dev
```

## 💻 Run the Frontend

```bash
cd frontend
npm install
npm run dev
```
