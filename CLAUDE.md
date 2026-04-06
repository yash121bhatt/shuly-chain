# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AI-enabled supply chain management platform connecting **Shippers**, **Carriers**, and **Drivers** for logistics operations. Monorepo with npm workspaces.

## Project Structure

```
suply-chain-usa/
├── backend/                    # Express.js API server
│   ├── config/                 # DB connection, constants (enums)
│   ├── controllers/            # Route handlers (auth, user, shipment, carrier, driver)
│   ├── middleware/             # JWT auth, request validation
│   ├── models/                 # Mongoose schemas (User, Shipment, Vehicle, Chat, Notification, Transaction)
│   ├── routes/                 # Express route definitions
│   ├── utils/                  # JWT helpers, error handlers, async wrappers
│   ├── server.js               # Entry point — sets up Express, MongoDB, Socket.io
│   └── socketHandlers.js       # Real-time event handlers
├── frontend/                   # React + Vite SPA
│   └── src/
│       ├── App.jsx             # Router with role-based protected routes
│       ├── components/Layout   # Main layout shell
│       ├── context/AuthContext # Zustand store for auth state
│       ├── pages/              # Role-scoped pages (shipper/, carrier/, driver/)
│       ├── services/           # Axios-based API clients
│       └── utils/              # Helper utilities
└── .env.example                # Required env vars
```

## Key Architecture

- **Three role-based portals**: shipper, carrier, driver — each with their own dashboard and pages, enforced by `ProtectedRoute` in `App.jsx`
- **Role routing**: `RoleRedirect` component sends authenticated users to their role-specific dashboard
- **Backend uses `asyncHandler` wrapper** pattern for controllers to avoid try/catch repetition
- **Socket.io** is set up on the HTTP server for real-time features (tracking, notifications)
- **State management**: Zustand for frontend auth, express-session/JWT for backend auth
- **Constants file** (`backend/config/constants.js`) defines all enums: `USER_ROLES`, `SHIPMENT_STATUS`, `SHIPMENT_TYPES`, `VEHICLE_TYPES`, `PAYMENT_STATUS`, `NOTIFICATION_TYPES`

## Common Commands

### Install dependencies
```bash
npm install            # Installs all workspaces
```

### Development
```bash
npm run dev            # Start both backend (port 5000) and frontend (port 5173)
npm run dev:backend    # Backend only (nodemon)
npm run dev:frontend   # Frontend only (vite)
```

### Build
```bash
cd frontend && npm run build   # Vite production build → dist/
cd frontend && npm run preview # Preview built assets
```

### Backend API routes
- `POST /api/auth/register` — Register user
- `POST /api/auth/login` — Login
- `POST /api/auth/logout` — Logout
- `GET /api/auth/me` — Current user (protected)
- `POST /api/shipments` — Create shipment (shipper, protected)
- `GET /api/shipments/my-shipments` — Shipper's shipments
- `GET /api/shipments/available/list` — Available shipments (carrier)
- `PUT /api/shipments/:id/accept` — Accept shipment (carrier)
- `PUT /api/shipments/:id/status` — Update status (driver)
- `GET /api/carriers/vehicles` — List vehicles (carrier, protected)
- `POST /api/carriers/vehicles` — Add vehicle (carrier)
- `GET /api/carriers/dashboard` — Carrier stats
- `GET /api/drivers/dashboard` — Driver stats
- `GET /api/drivers/active-shipments` — Driver's active shipments
- `GET /api/drivers/profile` — Driver profile

### Testing / Linting
```bash
cd backend && npm test     # Jest + coverage (no tests written yet)
cd frontend && npm run lint # ESLint
```

## Environment Variables

Copy `.env.example` to `.env`. Key vars: `MONGODB_URI`, `JWT_SECRET`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `GOOGLE_MAPS_API_KEY`, `CLIENT_URL`, AWS S3 credentials, `REDIS_URL`.

## Tech Stack

- **Backend**: Express.js, Mongoose, JWT, Socket.io, Multer, Helmet, rate-limiting
- **Frontend**: React 18, Vite, React Router v6, Zustand, Tailwind CSS, react-hook-form + Zod, Lucide icons, date-fns
- **Integrations**: Razorpay (payments), Google Maps (tracking), Nodemailer (email), AWS S3 (uploads)
