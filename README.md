# QuantEdge

A minimalist daily sports betting picks site. One algorithmically selected pick per day, subscription-gated at $5/month.

## File Structure

```
quantedge/
├── index.html     # Landing + subscription page
├── picks.html     # Daily pick — members only
└── README.md
```

## Pages

### `index.html` — Landing / Subscribe
- Minimalist dark design with animated ticker
- Email + password capture form
- On submit: stores a session token in `localStorage`
- **TODO**: Replace the `handleSubscribe()` function with a real Stripe Checkout integration

### `picks.html` — Daily Pick (Gated)
- Checks `localStorage` for a `qe_token` on load
- If no token → shows full-screen gate with link back to subscribe page
- Displays a **deterministic daily pick** (same pick for everyone that day, seeded by date)
- Includes: matchup, bet, line, confidence score, signal breakdown, bet sizing, recent results table

## How to Deploy

### Option A — GitHub Pages (Free, Static)
1. Push this repo to GitHub
2. Go to **Settings → Pages → Branch: main / root**
3. Your site will be live at `https://yourusername.github.io/quantedge/`

### Option B — Netlify / Vercel (Recommended)
1. Connect your GitHub repo
2. Deploy with zero config (static HTML)

## Integrating Real Payments (Stripe)

Replace the `handleSubscribe()` function in `index.html` with a Stripe Checkout redirect:

```javascript
async function handleSubscribe() {
  const email = document.getElementById('emailInput').value.trim();
  // 1. Call your backend to create a Stripe Checkout Session
  const res = await fetch('/api/create-checkout-session', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ email, priceId: 'price_XXXXXXXXXXXXXXX' })
  });
  const { url } = await res.json();
  // 2. Redirect to Stripe hosted checkout
  window.location.href = url;
}
```

On success, Stripe redirects back to `picks.html?session_id=...` — verify the session server-side and issue a real JWT or set a cookie.

### Recommended Backend Stack
- **Stripe** — Subscriptions ($5/mo recurring)
- **Supabase** or **Firebase** — Auth + user records
- **Vercel Edge Functions** or **Netlify Functions** — Serverless API

## Token / Access Logic (Current)

Currently uses `localStorage` for demo purposes:
- `qe_token` — base64 encoded token set on subscribe
- `qe_email` — user email

**For production**, replace with server-issued JWTs verified on each page load.

## Daily Pick Rotation

Picks rotate daily via a date-seeded pseudo-random number generator — same pick for all subscribers on a given day. To use real picks, replace the `picks[]` array in `picks.html` with an API call to your backend.

## Disclaimer

For entertainment purposes only. Must be 21+. Please gamble responsibly.
