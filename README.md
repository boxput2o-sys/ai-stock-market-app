# AI Stock Analyzer — Firebase edition

This is the same app you saw in the Claude artifact, wired up to your real
Firebase project (`ai-stock-analyzer-bc4b4`) instead of in-memory demo state.
It won't run inside the Claude.ai preview — Firebase isn't one of the
libraries the artifact sandbox allows — so run it locally instead.

## What's real now vs. still demo

| Feature | Backed by |
|---|---|
| Login / signup | Firebase Authentication (email/password) |
| Watchlist | Firestore: `users/{uid}/watchlist` |
| Analysis history | Firestore: `users/{uid}/history` |
| Premium signals | Firestore: `signals` (admin-managed) |
| Admin user directory | Firestore: `users` |
| Stock prices, indicators, charts | Still synthetic demo data (see `App.jsx`) — swap in a real market-data API when you're ready |
| Payment / checkout | Still a demo flow — connect Razorpay (or Stripe) in `confirmUpgrade()` |

## 1. Enable the pieces in the Firebase console

1. **Authentication** → Sign-in method → enable **Email/Password**.
2. **Firestore Database** → create a database (production mode is fine).
3. Paste the contents of `firestore.rules` into Firestore → Rules, and publish.
   These rules let signed-in users manage only their own data, and only let
   accounts with `role: "admin"` write to the `signals` collection.

## 2. Create your two demo accounts

The app used to hardcode `demo@example.com` / `admin@example.com`. Now they
need to be real accounts:

1. Run the app (`npm run dev`, see below) and use **Sign up** to create
   `demo@example.com` / `demo123`. This auto-creates a Firestore profile with
   `plan: "FREE"`, `role: "user"`.
2. Sign up again with `admin@example.com` / `admin123`.
3. In the Firestore console, open `users/{that account's uid}` and change
   `role` from `"user"` to `"admin"`. That account can now see the Admin tab.

## 3. Install and run

```bash
npm install
npm run dev
```

Vite will print a local URL (usually `http://localhost:5173`).

## 4. Where to go from here

- **Real prices**: replace the `STOCKS` generator in `App.jsx` with calls to
  a market-data API (Alpha Vantage, Twelve Data, a broker API, etc.).
- **Real payments**: in `confirmUpgrade()`, swap the direct Firestore
  `plan: "PREMIUM"` write for a call to your backend after Razorpay confirms
  payment — client-side code should never be trusted to grant its own
  Premium access in production (the included rules block *direct* writes
  from the client to `plan`/`role` for exactly this reason — you'll want a
  Cloud Function with the Admin SDK to make that change instead).
- **Admin claims**: the `role: "admin"` field on the Firestore user doc is a
  simple approach for a prototype. For production, use
  [custom claims](https://firebase.google.com/docs/auth/admin/custom-claims)
  set via the Admin SDK so the role can't be edited from the client at all.
