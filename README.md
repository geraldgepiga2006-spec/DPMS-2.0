# DPMS — JavaScript Edition (No Docker)

This edition uses HTML, CSS, browser JavaScript, and a Node.js/Express application server.
Docker-related deployment files have been removed. The application still requires its
Node.js server (`server.js`) to handle login, permissions, APIs, and MySQL access.

## Technology
- HTML: `public/index.html`
- CSS: `public/style1.css`, `public/style2.css`, `public/style3.css`
- Browser JavaScript: `public/app.js`
- Application server: `server.js` (Node.js / Express)
- Database: MySQL 8.4 or compatible MySQL server

## Run locally (without Docker)
1. Install Node.js 20 or newer and MySQL 8.
2. Create a MySQL database named `dpm` and a database user with permission to use it.
3. Copy `.env.example` to `.env`.
4. Set `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, and a strong unique `SECRET_KEY`.
5. Set `ADMIN_USER` to the administrator email. If creating the first admin, set `ADMIN_PASSWORD_B64` to the Base64 encoding of a strong password (12+ characters with uppercase, lowercase, number, and symbol). Leave it blank if an admin account already exists.
6. Run `npm install`.
7. Run `npm start`.
8. Open `http://localhost:8000` (or the port set in `PORT`).

## Existing database and password compatibility
The JavaScript server creates any missing tables/columns in the existing MySQL schema.
It can verify existing Werkzeug PBKDF2 and scrypt password hashes, so existing users can
continue signing in. When a password is changed or reset, the new hash is stored in a
Werkzeug-compatible PBKDF2 format. Back up your database before migrating or making changes.

## Important security notes
- Do not upload `.env`, database dumps, backups, or real credentials to GitHub.
- Use a strong, private `SECRET_KEY` and database password.
- For local development, `COOKIE_SECURE=0` is appropriate for plain HTTP on localhost.
- For HTTPS production hosting, set `COOKIE_SECURE=1`; configure `BEHIND_PROXY=1` only when the app is actually behind a trusted reverse proxy.
- `ADMIN_PASSWORD_B64`, when set, resets/updates the configured admin account on startup.
- The app stores sessions in MySQL rather than in process memory.

## Project structure

```text
DPMS-JS/
├── public/
│   ├── index.html
│   ├── app.js
│   ├── style1.css
│   ├── style2.css
│   ├── style3.css
│   └── login-reference.png
├── server.js
├── package.json
├── .env.example
└── README.md
```

The `public` files contain the browser interface. `server.js` contains the API,
authentication, role checks, MySQL queries, audit logging, receipt generation,
and two-step verification.
