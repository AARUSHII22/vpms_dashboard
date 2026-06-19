<div align="center">

# VPMS — Visitor Pass Management System

A full-stack digital visitor management platform built with the MERN stack.  
Register visitors, issue QR passes, track check-ins in real time, and maintain a full audit trail.

![Node.js](https://img.shields.io/badge/Node.js-22.x-339933?style=flat-square&logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?style=flat-square&logo=socket.io&logoColor=white)

</div>

---

## What it does

```
Invite → Pre-register → Approve → Issue QR Pass → Check-in → Check-out → Analytics
```

- **Visitor registration** — add manually or send a pre-registration email link
- **Approval workflow** — employees and admins approve or reject requests
- **QR passes** — unique UUID-backed passes with optional PDF badge (Cloudinary)
- **Check-in / out** — scan QR via camera or enter the pass code manually
- **Real-time dashboard** — live stats, 7-day trend chart, purpose breakdown (Socket.IO)
- **Analytics** — peak hours, average visit duration, CSV export
- **Audit logs** — every action logged with actor, IP, and timestamp
- **4 roles** — Admin, Security, Employee, Visitor with location-based scoping

---

## Tech Stack

**Frontend** — React 19, Vite, Tailwind CSS v4, TanStack Query v5, React Router v7, Recharts, Socket.IO Client, html5-qrcode

**Backend** — Node.js, Express 5, MongoDB + Mongoose, JWT, Socket.IO, PDFKit, Cloudinary, Nodemailer, Twilio (optional)

---

## Getting Started

### Prerequisites
- Node.js v18+, MongoDB running locally (or Atlas URI)

### Setup

```bash
# 1. Clone and install
git clone https://github.com/dvmmisAfk/vpms_dashboard.git
cd vpms_dashboard
npm run install:all

# 2. Configure environment
cp backend/.env.example backend/.env
# Edit backend/.env — at minimum set MONGO_URI and JWT_SECRET

# 3. Seed test data
cd backend && npm run seed

# 4. Run both servers
cd .. && npm run dev
```

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:5000 |

---

## Environment Variables

```env
MONGO_URI=mongodb://localhost:27017/vpms   # required
JWT_SECRET=your_long_random_secret         # required
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173

# Optional — app works without these
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
EMAIL_USER=
EMAIL_PASS=
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=
PORT=5000
```

---

## Test Accounts

All passwords: `password123`

| Role | Email | Access |
|---|---|---|
| Admin | admin@vpms.com | Full access, analytics, audit logs |
| Security | security@vpms.com | Issue passes, scan QR, check-in/out |
| Employee | employee@vpms.com | Invite visitors, manage appointments |
| Visitor | visitor@vpms.com | View own pass |

---

## Project Structure

```
vpms_dashboard/
├── backend/
│   ├── controllers/     # Route logic
│   ├── models/          # User, Visitor, Appointment, Pass, CheckLog, AuditLog
│   ├── routes/          # Express routers
│   ├── middleware/       # JWT auth, role check, file upload
│   ├── utils/           # QR gen, PDF gen, email, SMS, audit helpers
│   └── scripts/seed.js  # Test data
└── frontend/src/
    ├── api/             # Axios clients per resource
    ├── components/      # UI primitives, layout, forms
    ├── context/         # AuthContext, ThemeContext
    ├── hooks/           # TanStack Query hooks
    └── pages/           # admin/ security/ employee/ visitor/ shared/
```

---

## Known Limitations

- **Email / SMS** — requires Gmail App Passwords and Twilio credentials; silently skips if not set
- **PDF badges** — requires Cloudinary; QR check-in still works without it
- **JWT in localStorage** — fine for development, use httpOnly cookies in production
- **No audit log pagination** — can be slow with large datasets
- **QR scanner** — needs camera permission; manual code entry available as fallback
