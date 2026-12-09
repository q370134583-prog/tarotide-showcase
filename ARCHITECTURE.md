# Architecture

A short technical description of how Tarotide is put together. No credentials, internal IDs or
keys appear in this document.

## Shape

A single-page React app served from Cloudflare Pages, with the same deployment also carrying a
Worker that owns every stateful operation. There is no separate API host: the browser talks to
the same origin it was loaded from, which keeps cookies first-party and removes a CORS surface
entirely.

```
Browser (React SPA)
   │  same-origin fetch
   ▼
Cloudflare Pages ──► _worker.js  (routing, auth, AI proxy, storage)
                        │
        ┌───────────────┼────────────────┐
        ▼               ▼                ▼
   Cloudflare D1    LLM provider     Resend
   (SQLite)         (SSE stream)     (transactional mail)
```

## Frontend

- React 19 + TypeScript, built with Vite.
- Tailwind for styling; a small design-token layer for the dark/gold palette.
- All user-facing copy lives in a bilingual i18n module — no strings hardcoded in components, so
  switching language never touches UI code.
- Hash routing (`#/pricing`, `#/terms`, `#/auth?t=…`) so no server rewrite rules are needed.
- The deck is rendered from a 78-card data module plus WebP art; shuffle and draw run client-side
  and are independent of the model call.

## Backend (Cloudflare Worker)

The Worker handles a small, explicit surface:

| Area | Responsibility |
|---|---|
| Auth | magic link + 8-character fallback code, session lifecycle |
| AI | streaming proxy to the model; prompts assembled server-side |
| Credits | balance, holds, ledger, daily free allowance |
| Readings | save, list, delete |
| Messages | contact form → storage + notification email |
| Health | build stamp, binding status |

Design notes:

- **The API key never reaches the browser.** The model call happens in the Worker; the client
  only receives a stream of text deltas. Prompts are built server-side too, so the endpoint
  cannot be repurposed as a general-purpose LLM proxy.
- **Server-sent events, relayed.** The upstream stream is parsed and re-emitted as our own event
  format, which drops reasoning tokens and keeps only the answer text.
- **Origin and referer are stripped** before proxying, and the Worker only responds to same-origin
  requests.

## Auth

- No passwords. A one-time token is emailed; clicking the link (or typing the 8-character code)
  exchanges it for a session.
- Tokens are stored **hashed** (SHA-256) — the plaintext exists only in the email itself.
- Sessions are opaque random tokens, also stored hashed, delivered as `HttpOnly; Secure;
  SameSite=Lax` cookies. Revocation is a row delete, not a key rotation.
- The confirmation page requires a click before the token is redeemed, so mail-gateway link
  prefetching cannot consume a login.
- Three layers of rate limiting (per email, per IP, per token) plus deliberately identical
  responses for known and unknown addresses, so the endpoint cannot be used to enumerate accounts.

## Data

D1 (SQLite) holds: users, login tokens, sessions, credit ledger, credit holds, readings,
messages, rate-limit counters, and orders.

Two rules applied throughout:

1. **Identity comes from the session, never from the request body.** A user ID supplied by the
   client is ignored; ownership is resolved from the cookie on the server.
2. **Money-shaped data is append-only.** Credits are never overwritten — every change writes a
   ledger row, and in-flight deductions exist as holds that are either committed or released.

## Credits

Deduction is a three-phase operation:

```
consume (write a hold) ──► generation ──► commit (hold → ledger)
                              │
                              └── failure ──► release (hold deleted)
```

This is what makes "you were not charged for a failed generation" true rather than aspirational.
The daily free allowance is computed server-side from completed readings in the user's local day,
so it cannot be reset by clearing browser storage.

## Email

Transactional mail goes through Resend from the product domain, with SPF, DKIM and DMARC
(`p=reject`) published. Inbound mail to the support address is handled by the same domain so that
a reply from a customer reaches a monitored inbox.

## Failure behaviour

- Model timeout or upstream error: the stream emits an error event, the hold is released, and the
  UI offers a retry.
- Stream interruption mid-answer: the partial text is discarded rather than shown as a completed
  reading.
- Missing binding or key: the health endpoint reports it, and the AI routes fail closed instead of
  degrading into invented content.
