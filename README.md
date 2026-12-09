# JWT Authentication (Access + Refresh Tokens)

A full-stack example of login with short-lived access tokens and long-lived refresh tokens, built to be copied into other projects. Users register, log in, see a protected dashboard, and log out, and the server can renew an expired session without asking for the password again.

## How the login works

```
register ──► password hashed with bcrypt and saved in MySQL
login    ──► access token (15 min) + refresh token (7 days)
              both set as httpOnly cookies; refresh token also saved against the user
request  ──► verifyJWT middleware reads the access token (cookie or Bearer header)
refresh  ──► POST /refresh checks the refresh token against the saved one,
              then issues a new pair (the old refresh token stops working)
logout   ──► clears the cookies and the saved refresh token
```

Why two tokens: the access token is short-lived, so a stolen one stops working quickly. The refresh token lives longer but is stored in the database, so it can be revoked by logging out.

## Features

- Register, login, logout and a protected "who am I" route.
- Passwords hashed with bcrypt, never stored or returned in plain text.
- Tokens delivered in `httpOnly` cookies, so page scripts cannot read them. A Bearer header also works for API clients.
- Refresh token rotation with server-side storage.
- React frontend with login, register and a dashboard behind a private route.
- Layered backend: routes, controllers, services and repositories, with shared error and response helpers.

## API

Base path `/api/v1/users`.

| Route | Auth | Purpose |
|---|---|---|
| `POST /register` | no | Create an account (username, email, password) |
| `POST /login` | no | Log in with username or email, get both tokens |
| `GET /me` | yes | The logged-in user |
| `POST /logout` | yes | Log out and invalidate the refresh token |
| `POST /refresh` | refresh token | Get a new access and refresh token |

## Quick start

You need Node.js 20+ and a MySQL server with an empty database.

**Backend**

```bash
cd backend
npm install
cp .env.sample .env      # then fill in your values
npm run dev              # http://localhost:3000
```

The `users` table is created automatically on startup.

**Frontend** (second terminal)

```bash
cd frontend
npm install
npm run dev              # http://localhost:5173
```

Vite proxies `/api` to the backend on port 3000, so no extra frontend config is needed.

## Configuration

| Variable | What it does |
|---|---|
| `PORT` | Backend port (default `3000`) |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DATABASE` | MySQL connection |
| `ACCESS_TOKEN_SECRET` | Long random string that signs access tokens |
| `REFRESH_TOKEN_SECRET` | A different long random string that signs refresh tokens |

## Tech stack

**Backend:** Node.js · Express 5 · TypeORM · MySQL · jsonwebtoken · bcrypt · cookie-parser
**Frontend:** React 19 · Vite · React Router · Axios · Bootstrap

## Project structure

```
backend/src/
├── routes/ → controllers/ → services/ → repositories/   request flow
├── middlewares/auth.middleware.js                        verifyJWT
├── models/user.model.js                                  TypeORM user entity
└── utils/                                                ApiError, ApiResponse, asyncHandler
frontend/src/
├── pages/            Register, Login, Dashboard
└── components/       PrivateRoute (redirects if not logged in)
```

## Notes and limitations

- The cookies are marked `secure`, so outside `localhost` the site must be served over HTTPS.
- The frontend does not call `/refresh` automatically yet. When the access token expires the user is sent back to log in.
- The database schema is created with TypeORM `synchronize`. Use migrations before going to production.
- No rate limiting or password rules yet, and no automated tests.
