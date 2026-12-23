# Co-working Reservation

A web app for booking co-working spaces. Users browse spaces and manage their own bookings. Admins manage the spaces and see every booking.

Final project for 2110503 Software Development Practice (CEDT, Chulalongkorn University), built by a team of two in 2025.

## Booking rules

- A user can hold up to three bookings. Admins have no limit.
- A nightly job looks for users who did not show up and bans them from booking.
- A ban ends after 30 days.

## Built with

| Part | Technology |
|---|---|
| Web | Next.js 14, TypeScript, Redux Toolkit, NextAuth, MUI |
| API | Node.js, Express, JWT, Swagger |
| Data | PostgreSQL |

The API limits request rates, cleans input against XSS and sets secure headers.

![Entity relationship diagram](docs/diagram/out/ER.png)

More diagrams are in [`docs/diagram/out`](docs/diagram/out), and the Postman tests are in [`docs`](docs).

## Run it

You need Node.js and a PostgreSQL database that accepts SSL connections. Create `backend/config/config.env`:

```env
NODE_ENV=development
PORT=5003
DATABASE_URL=postgresql://user:password@localhost:5432/coworking
JWT_SECRET=change-me
JWT_EXPIRE=30d
JWT_COOKIE_EXPIRE=30
```

Start each part in its own terminal:

```bash
cd backend && npm install && npm run dev     # API on port 5003, docs at /api-docs
cd frontend && npm install && npm run dev    # web app on port 3000
```

The web app calls a hosted API that is now offline. To use your local API, change the addresses in `frontend/src/libraries`.
