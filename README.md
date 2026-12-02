# Skill Barter

Peer-to-peer skill exchange platform where users trade skills instead of money.

## Tech Stack

- **Frontend**: HTML, CSS, Vanilla JavaScript (Fetch API, LocalStorage)
- **Backend**: Node.js, Express
- **Database**: MongoDB with Mongoose

## Project Structure

- `backend/`
  - `server.js`
  - `config/db.js`
  - `models/User.js`
  - `models/Request.js`
  - `routes/authRoutes.js`
  - `routes/userRoutes.js`
  - `routes/requestRoutes.js`
  - `routes/adminRoutes.js`
  - `middleware/authMiddleware.js`
  - `middleware/adminMiddleware.js`
- `frontend/`
  - `index.html` (login)
  - `register.html`
  - `dashboard.html`
  - `browse.html`
  - `requests.html`
  - `admin.html`
  - `css/style.css`
  - `js/main.js`

## Environment Variables

Create a `.env` file inside the `backend` folder:

```bash
PORT=5000
MONGO_URI=mongodb://localhost:27017/skill-barter
JWT_SECRET=your-very-secure-secret

# Optional: link used in notification emails (default http://localhost:5000)
APP_URL=http://localhost:5000

# Optional: Nodemailer (Gmail) — request created / accepted emails
EMAIL_USER=your@gmail.com
EMAIL_PASS=your-app-password
```

Adjust `MONGO_URI` to match your MongoDB setup. If `EMAIL_USER` / `EMAIL_PASS` are omitted, the app still runs; emails are skipped with a console warning.

For Gmail, use an [App Password](https://support.google.com/accounts/answer/185833), not your normal password.

## Install & Run

1. **Install backend dependencies**

```bash
cd backend
npm install
```

2. **Run the backend server**

```bash
# Development (auto-restart)
npm run dev

# Or production-style
npm start
```

The API and static frontend will be served from `http://localhost:5000`.

3. **Open the app**

- Visit `http://localhost:5000` in your browser for the login page.

## Initial Admin User

To log in as admin, you need a user with `role: "admin"` in MongoDB.

You can create one manually using a MongoDB client:

1. Register a normal user via the UI.
2. In MongoDB, update that user's `role` to `"admin"`:

```js
db.users.updateOne({ email: "admin@example.com" }, { $set: { role: "admin" } });
```

Then use that email and password on the login page with **"Login as admin"** checked.

## Main Routes (Backend)

- **Auth**
  - `POST /api/auth/register`
  - `POST /api/auth/login`
  - `POST /api/auth/logout`
- **User**
  - `GET /api/users/me`
  - `PUT /api/users/me`
  - `GET /api/users` (browse users)
  - `GET /api/users/match` (mutual skill matching using MongoDB `$in`)
- **Requests**
  - `POST /api/requests`
  - `GET /api/requests/sent`
  - `GET /api/requests/received`
  - `PATCH /api/requests/:id/accept`
  - `PATCH /api/requests/:id/reject`

- **Exchange Sessions (PHASE 1)**
  - `GET /api/sessions/:requestId` &mdash; retrieve session data for a given request (authorized users only)
  - `PUT /api/sessions/:id/complete` &mdash; increment completed sessions and update progress percentage
- **Admin**
  - `POST /api/admin/login`
  - `GET /api/admin/stats`
  - `GET /api/admin/users`
  - `DELETE /api/admin/users/:id`
  - `PATCH /api/admin/users/:id/block`
  - `PATCH /api/admin/users/:id/unblock`
  - `GET /api/admin/requests?status=pending|accepted|rejected`
  - `DELETE /api/admin/requests/:id`

## Security Notes

- Passwords are hashed with **bcrypt** via a Mongoose pre-save hook.
- Authentication uses **JWT** stored on the client in `localStorage`.
- Protected routes use `authMiddleware` to verify the token and block blocked users.
- Admin-only routes use `adminMiddleware` for role-based access control.
- Basic input validation and error handling are included in routes.

