# Project Backend

A RESTful backend for a project management application built with **Node.js**, **Express**, and **MongoDB**. It handles user authentication (registration, login, logout, email verification, password reset) and defines the core data models for projects, tasks, subtasks, project members, and notes.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js (ES Modules) |
| Framework | Express 5 |
| Database | MongoDB via Mongoose 9 |
| Auth | JWT (access + refresh tokens) |
| Password hashing | bcrypt |
| Email | Nodemailer + Mailgen |
| Validation | express-validator |
| Dev tooling | Nodemon, Prettier |

---

## Project Structure

```
src/
├── controllers/
│   ├── auth.controllers.js       # Register, login, logout, verify email, forgot password
│   └── healthcheck.controllers.js
├── db/
│   └── index.js                  # MongoDB connection
├── middlewares/
│   ├── auth.middleware.js         # JWT verification middleware
│   └── validator.middleware.js    # Request validation middleware
├── models/
│   ├── user.model.js              # User schema with token helpers
│   ├── project.models.js          # Project schema
│   ├── task.models.js             # Task schema with status and attachments
│   ├── subtask.models.js          # Subtask schema
│   ├── projectmember.models.js    # Project membership schema
│   └── note.models.js             # Notes schema
├── routers/
│   ├── auth.routes.js             # Auth routes
│   └── healthcheck.route.js
├── utils/
│   ├── api-error.js               # Custom ApiError class
│   ├── api-response.js            # Uniform API response wrapper
│   ├── asynchandler.js            # Async error handler wrapper
│   ├── constants.js               # Enums: roles, task statuses
│   └── mail.js                    # Email sending helpers
└── validators/
    └── index.js                   # express-validator rule sets
```

---

## API Endpoints

### Auth — `/api/v1/auth`

| Method | Path | Auth required | Description |
|--------|------|:---:|-------------|
| POST | `/register` | ✗ | Register a new user |
| POST | `/login` | ✗ | Login and receive access + refresh tokens |
| POST | `/logout` | ✓ | Invalidate refresh token and clear cookies |
| GET | `/verify-email/:token` | ✗ | Verify email address via token link |
| POST | `/forgot-password` | ✗ | Request a password-reset email |

### Healthcheck — `/api/v1/healthcheck`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Returns server status |

---

## Getting Started

### Prerequisites

- Node.js ≥ 18
- MongoDB instance (local or Atlas)

### Installation

```bash
git clone https://github.com/Demonslayer-114/Project-Backend.git
cd Project-Backend
npm install
```

### Environment Variables

Create a `.env` file in the root:

```env
PORT=8000
MONGODB_URI=mongodb://localhost:27017/project-backend
CORS_ORIGIN=*

ACCESS_TOKEN_SECRET=your_access_token_secret
ACCESS_TOKEN_EXPIRY=1d

REFRESH_TOKEN_SECRET=your_refresh_token_secret
REFRESH_TOKEN_EXPIRY=10d

# Nodemailer
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your@email.com
SMTP_PASS=your_password
EMAIL_FROM=your@email.com
```

### Run

```bash
# Development (with auto-reload)
npm run dev

# Production
npm start
```

---

## Authentication Flow

1. **Register** — creates a user and sends a verification email with a token link.
2. **Verify email** — clicking the link marks `isEmailVerified: true`.
3. **Login** — returns a short-lived access token (cookie + JSON) and a long-lived refresh token.
4. **Protected routes** — attach the access token; the `auth.middleware.js` validates it on every request.
5. **Logout** — clears the refresh token from the DB and expires the cookie.
6. **Forgot password** — sends a reset link; the token is hashed and stored with a 20-minute expiry.

---

## License

ISC
