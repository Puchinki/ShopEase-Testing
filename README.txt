SHOPEASE US-001 + US-002 + US-003 BACKEND (LOCAL PRACTICE)
===========================================================

Requirements: Python 3.9+ and a running MySQL server

1) Open a terminal in this folder.
2) (Recommended) Create and activate a virtual environment:
   Windows:     py -m venv .venv
                .venv\Scripts\activate
   macOS/Linux: python3 -m venv .venv
                source .venv/bin/activate
3) Install dependencies:
   py -m pip install -r requirements.txt
4) Ensure the MySQL database exists:
   CREATE DATABASE IF NOT EXISTS shopease
     CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
5) Start the API:
   py app.py
6) Keep the terminal open. Base URL: http://127.0.0.1:5000
7) Health check: http://127.0.0.1:5000/api/health


FRONTEND PAGES (all served by Flask)
------------------------------------
Public pages:
  /                    → index.html        (US-001 registration)
  /index.html          → index.html
  /signin.html         → signin.html       (US-002 sign-in)
  /products            → products.html     (US-003 public catalogue)

Protected pages (require an active session):
  /dashboard.html      → dashboard.html    (landing page + account menu)
  /account/profile     → account_profile.html
  /account/orders      → account_orders.html

Protected pages redirect to /signin.html?reason=... when:
  - the user is not signed in          → reason=not_signed_in
  - the session has expired (>30 min)  → reason=expired


POSTMAN ENDPOINTS
-----------------
US-001:
GET  /api/health
POST /api/register
POST /api/verify-otp
GET  /api/users/<id>
POST /api/test/reset

US-002:
POST /api/signin
GET  /api/me                 (session cookie required)
POST /api/signout

US-003:
GET  /api/session            (public; tells if session is active/expired)
GET  /api/account/profile    (protected)
GET  /api/account/orders     (protected)


SESSION RULES (US-003)
----------------------
- Session lifetime: 30 minutes of inactivity.
- Every successful API call to a protected endpoint refreshes the activity
  timestamp (sliding window).
- Signing out clears the server-side session AND the client cookie.
- Signing out a non-authenticated user is a no-op and returns success.
- Protected API endpoints return HTTP 401 with reason:
    "not_signed_in"  → no session
    "expired"        → session existed but inactivity window exceeded
- Protected HTML pages return HTTP 302 to /signin.html?reason=...
- Public pages (/, /index.html, /signin.html, /products) never redirect
  and remain accessible before sign-in, after sign-out, and after expiry.


MANUAL TEST FLOW
----------------
1. http://127.0.0.1:5000/ → Reset all demo accounts (optional)
2. Register Asha (asha.demo@example.com / Test@1234) → verify OTP 123456
3. Sign in → land on /dashboard.html
4. Click "Orders" in the top nav → /account/orders (protected, works)
5. Open the account menu → Sign Out
   → redirected to /signin.html?reason=signed_out
6. Press browser Back (or open /account/orders directly)
   → redirected to /signin.html?reason=not_signed_in
7. Open /products → works fine (public page)
8. Sign in again, wait 30 min (or simulate expiry), revisit /account/profile
   → redirected to /signin.html?reason=expired
9. POST /api/account/orders with the expired session
   → 401 JSON with reason: "expired"


IMPORTANT DEMO LIMITATIONS
--------------------------
- OTP is fixed to 123456. No SMS/email is sent.
- Passwords use SHA-256 (demo only). Use Argon2/bcrypt/scrypt in production.
- Sessions use Flask's signed cookies. For multi-user production, use a
  server-side session store (Redis/DB) so logout truly invalidates sessions
  across devices.
- /api/users/<id> and /api/test/reset are test helpers — never expose in prod.
- Do not commit the SECRET_KEY or DB password; use environment variables.