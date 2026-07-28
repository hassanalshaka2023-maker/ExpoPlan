# HOPEX EXPO

A platform for managing and organizing exhibitions — featuring a 3D interactive map, QR-based attendance tracking, real-time booking, and a full admin dashboard. Built with **NestJS** (backend) and **React + Three.js** (frontend).

---

## ✨ Key Features

- **3D Interactive Exhibition Map** — Explore the venue with Three.js; click booths for details, follow guided routes, and toggle between visitor, investor, and admin views.
- **QR-Based Attendance** — Staff scan QR codes at entry/exit gates; the system auto-detects check-in vs. check-out and logs everything in real time.
- **Real-Time Updates** — WebSocket (Socket.IO) pushes attendance events and booth status changes to all connected clients instantly.
- **Booth Booking & Reservations** — Visitors can reserve booths; admins manage availability with live status tracking.
- **Rating & Reviews** — Visitors rate booths after their visit; ratings are aggregated and displayed on the dashboard.
- **Admin Dashboard** — Full control panel for managing staff, booths, attendance logs, and generating QR cards.
- **Multi-Platform Frontend** — React web dashboard + Expo mobile app, both sharing the same API.

---

## 📁 Repository Structure

```
hakathon/
├── Expofrontend/
│   ├── expo-mobile-app/          # React Native / Expo mobile app
│   │   ├── src/
│   │   │   ├── pages/            # ScannerPage, InteractiveMap
│   │   │   ├── components/       # 3D exhibition scene, booth kits, UI
│   │   │   ├── services/         # Axios API client
│   │   │   └── App.jsx           # Router + Routes
│   │   └── package.json
│   ├── expo-web-dashboard/       # React web dashboard (admin + investor)
│   │   ├── src/
│   │   │   ├── pages/            # AdminBoothsManager, AttendanceLogs, Login, etc.
│   │   │   ├── components/       # 3D scene, UI components, booth kits
│   │   │   ├── services/         # Axios API client
│   │   │   └── App.jsx
│   │   └── package.json
│   ├── hopex-landing-page-redesigned/  # Marketing landing page
│   ├── HOPEX_FULL_DOCUMENTATION.md     # Deep technical docs
│   └── start-all.bat                  # Launch script
├── HopexBackend/
│   ├── src/
│   │   ├── main.ts                     # App entry point
│   │   ├── app.module.ts               # Root module
│   │   ├── app.controller.ts           # Root controller
│   │   ├── app.service.ts              # Root service
│   │   ├── auth/                       # Auth module (JWT, guards, DTOs)
│   │   ├── users/                      # User management + staff QR tokens
│   │   ├── booths/                     # Booth CRUD + stats + ratings
│   │   ├── attendance/                 # QR scan + check-in/check-out
│   │   ├── reservation/                # Booth reservations
│   │   ├── rating/                     # Booth ratings
│   │   ├── gateway/                    # WebSocket gateway
│   │   └── common/                     # Filters, interceptors, guards
│   ├── .env.example                    # Environment template
│   ├── package.json
│   └── README.md
├── .gitignore
└── README.md
```

---

## 📋 Prerequisites

Before you begin, make sure you have the following installed globally:

| Tool | Minimum Version | Purpose |
|------|----------------|---------|
| **Node.js** | `>= 20.12` | Runtime for both frontend and backend |
| **npm** | `>= 10.x` (comes with Node) | Package management |
| **MongoDB** | `>= 6.x` | Database server (local or Atlas) |

> **Optional:** Docker if you prefer containerized development.

---

## ⚙️ Backend Setup (HopexBackend)

### 1. Install dependencies

```bash
cd HopexBackend
npm install
```

### 2. Configure environment variables

Copy the example env file and update the values:

```bash
copy .env.example .env
```

Edit `.env` and set at minimum:

```env
PORT=3000
HOST=0.0.0.0
MONGODB_URI=mongodb://localhost:27017/expo2025_db
```

### 3. Start the database

Make sure MongoDB is running locally (or update `MONGODB_URI` to point to a remote Atlas cluster).

### 4. Run the backend

```bash
# Development (watch mode)
npm run start:dev

# Production build
npm run build
npm run start:prod
```

The API will be available at `http://localhost:3000` (or the host/port defined in `.env`).

---

## 🖥️ Frontend Setup (Expofrontend)

### 1. Install dependencies

**Web Dashboard:**

```bash
cd Expofrontend/expo-web-dashboard
npm install
```

**Mobile App:**

```bash
cd Expofrontend/expo-mobile-app
npm install
```

### 2. Run the frontend

**Web Dashboard:**

```bash
npm run dev
```

**Mobile App:**

```bash
npm run dev
```

Both are served by Vite on `http://localhost:5173` (or the next available port).

---

## 🔒 Environment Variables

> ⚠️ **Important:** Never commit `.env` files to version control. Both the backend and frontend use environment variables for configuration. Each project already includes a `.env.example` (backend) or relies on `import.meta.env` (frontend). Create your own `.env` file from the template and fill in your local values.

**Backend** — create `.env` from `.env.example`:
```bash
copy .env.example .env
```

**Frontend** — create a `.env` file in each app's root if you need to override the API URL:
```env
VITE_API_URL=http://localhost:3000
```

---

## 🛠️ Tech Stack

### Backend
| Technology | Role |
|-----------|------|
| **NestJS** | Server framework (Node.js + TypeScript) |
| **MongoDB + Mongoose** | Database + ODM |
| **JWT (jsonwebtoken)** | Authentication (QR tokens, admin login) |
| **Socket.IO** | Real-time WebSocket communication |
| **bcrypt** | Password hashing |
| **class-validator / class-transformer** | DTO validation |
| **Nodemailer** | Email notifications (booking confirmations) |
| **QRCode** | QR token generation for staff badges |

### Frontend
| Technology | Role |
|-----------|------|
| **React 19** | UI framework |
| **Three.js + @react-three/fiber** | 3D exhibition map rendering |
| **@react-three/drei** | 3D helpers (OrbitControls, Html, etc.) |
| **Tailwind CSS** | Utility-first styling |
| **html5-qrcode** | Camera-based QR scanning |
| **axios** | HTTP client for API calls |
| **Framer Motion** | UI animations and transitions |
| **React Router v7** | Client-side routing |

---

## 📄 License

UNLICENSED — proprietary software.
