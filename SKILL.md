---
name: safe-ship
description: Pre-ship security review and auto-fix for web apps. Use when the user says "review this for security", "is this safe to ship", "audit my app", "harden this", "before I deploy", or is writing auth/signup/payment/upload/admin flows. Covers XSS, IDOR, admin route exposure, client-side secrets, privilege escalation on signup, price tampering, payment forgery, overdelivery, negative quantities, brute-forceable codes, SQL injection, exposed .env/.git, file upload validation, double-submit, long/weird input, multi-tab races, account lifecycle, date validation, and pre-load click races.
---

# safe-ship

Scan the code for the problems below. For each one found, state file + line, the failing scenario in one line, and apply the fix. When unsure whether a fix matches the project's style, write the fix and flag it.

Order of work:
1. Find the entry points (routes, API handlers, forms, upload endpoints).
2. Trace each user-controlled value to where it is used (DB, filesystem, HTML, redirect, auth check).
3. Walk the checklist category by category. Don't skip categories you think are fine — look.
4. For each finding: fix at the root, not at the call site.

## Category 1 — Input rendered as HTML (XSS)

**Look for:** any place a username, bio, comment, or user string reaches HTML without escaping. `innerHTML`, `dangerouslySetInnerHTML`, `v-html`, `{{{ }}}` in Handlebars, `Html.Raw`, string concatenation into templates.

**Failing scenario:** User sets display name to `<img src=x onerror=alert(document.cookie)>`. It executes everywhere the name is shown.

**Fix:**
- Default to framework-escaped output (`{name}` in JSX, `{{ name }}` in Vue/Handlebars, `|e` in Jinja).
- If HTML is genuinely needed, run through DOMPurify with an allowlist before render — never trust server-side-sanitized HTML on the client re-render.
- Set `Content-Security-Policy: default-src 'self'; script-src 'self'` as a backstop.

## Category 2 — Authorization by URL id (IDOR)

**Look for:** route handlers that read an id from the URL and fetch the record without checking it belongs to the caller. `GET /api/orders/:id`, `GET /users/:id/invoice`, `DELETE /notes/:id`.

**Failing scenario:** User A changes `/orders/1047` to `/orders/1048` and sees User B's order.

**Fix:**
- Every handler that fetches a per-user resource filters by `userId = session.userId` in the query, not after the fetch.
- Prefer `WHERE id = ? AND owner_id = ?` over `WHERE id = ?`.
- Resources without a natural owner (e.g. invoices) get an explicit `can(user, 'read', resource)` check before the response.
- Opaque ids (UUID v4, not sequential int) raise the floor but don't replace the check.

## Category 3 — Admin routes exposed

**Look for:** any route under `/admin`, `/dashboard/admin`, `/_internal`, `/debug` that isn't behind a role check. Client-side-only route guards (React Router's auth check with no server check) are not protection.

**Failing scenario:** Anyone types `/admin` and either reaches the panel or hits an API endpoint that returns admin data.

**Fix:**
- Server-side middleware on the whole admin router: reject with 404 (not 403 — 403 confirms existence) if `user.role !== 'admin'`.
- Role is read from the session/JWT server-side, never from a cookie the client can set, never from a hidden form field.
- Admin API endpoints have the same middleware independently — never rely on the UI to gate them.

## Category 4 — Secrets in client code or public files

**Look for:** `.env` committed to git, API keys in `src/`, tokens in `public/`, hardcoded DB URLs, Stripe secret keys (`sk_`) in client bundles, admin bearer tokens in frontend fetch calls.

**Failing scenario:** `curl https://site.com/.env` returns the production database password. Or View Source shows `const STRIPE_SECRET = "sk_live_..."`.

**Fix:**
- `.gitignore` must contain `.env`, `.env.local`, `.env.*.local`, and never `!.env` overriding it. Verify with `git ls-files | grep env`.
- Web server config refuses to serve dotfiles and `.git/`. For Nginx: `location ~ /\. { deny all; }`. For Apache: `<FilesMatch "^\."> Require all denied </FilesMatch>`. For Next.js/Vercel: dotfiles under `public/` are already blocked; verify nothing else routes them.
- All secret keys live server-side. Client gets publishable keys only (`pk_...`).
- Scan the built bundle: `grep -rE "(sk_live|sk_test|xoxb-|ghp_|AKIA|-----BEGIN)" dist/ build/ .next/static/`.

## Category 5 — Privilege escalation at signup

**Look for:** signup endpoints that accept the whole request body as the user record. `User.create(req.body)` with a `role` column. Mass assignment via `Object.assign(user, req.body)`.

**Failing scenario:** POST `/signup` with `{"email":"x","password":"y","role":"admin"}` creates an admin.

**Fix:**
- Explicitly list allowed fields: `const { email, password, name } = req.body;`.
- Role defaults server-side to `'user'`, set after the body is parsed, never from input.
- If using an ORM with mass assignment, enable strong params / attr_accessible / fillable allowlists.

## Category 6 — Price and quantity tampering

**Look for:** checkout endpoints that trust the price or quantity from the client. Cart items with a `price` field in the request body. Negative quantities not rejected. Discount codes applied client-side only.

**Failing scenario:** POST `/checkout` with `{"items":[{"id":42,"qty":1,"price":0.01}]}` and the server trusts `price`. Or `qty: -1` refunds an item.

**Fix:**
- Server re-fetches price from the database by product id. Client sends `{id, qty}` only.
- Validate `qty` is an integer, `1 <= qty <= reasonable_max` (e.g. 100). Reject NaN, negatives, floats, strings.
- Discounts applied server-side after cart totalling.
- Final charge amount comes from the server's cart total, not the client.

## Category 7 — Payment forgery and overdelivery

**Look for:** payment callbacks that trust a client-posted "payment succeeded" signal. Webhooks without signature verification. Download/redemption endpoints with no server-side check that payment settled.

**Failing scenario:** Client POSTs `/orders/complete` with `status: "paid"` without actually paying. Or the Stripe webhook accepts `{"type":"payment_intent.succeeded"}` from any origin.

**Fix:**
- Order status transitions only via verified provider webhook. Stripe: verify `Stripe-Signature` with your webhook secret. Never trust `/success` redirects — they're UX, not proof.
- Redemption endpoint reads `order.status === 'paid'` server-side before delivering.
- Enforce idempotency: a paid order can be redeemed exactly once. Use a `redeemed_at` timestamp set atomically with the delivery.
- Reconcile periodically: for any `pending` orders older than N minutes, query the provider — don't trust silence.

## Category 8 — Auth code brute force

**Look for:** 6-digit email/SMS verification codes with no attempt limit, no expiry, or long expiry. Password reset links that don't expire or don't invalidate on use.

**Failing scenario:** Attacker tries codes 000000..999999 against `/verify` until one works (~1M requests, feasible in minutes without rate limiting).

**Fix:**
- Codes expire in 10 minutes.
- Max 5 attempts per code; after that, invalidate the code and require a new one.
- Rate limit `/verify` per IP and per account: 5/min, 20/hour.
- Reset links are single-use (invalidate on first use, success or fail) and tied to the current password hash so password change invalidates pending links.
- Use `crypto.randomInt(0, 1_000_000)` zero-padded to 6 digits — never `Math.random()`.

## Category 9 — SQL injection

**Look for:** any query built with string concatenation or template literals containing user input. `` `SELECT * FROM users WHERE email = '${email}'` ``. Dynamic ORDER BY / table names from user input.

**Failing scenario:** Login form with email `' OR '1'='1` returns the first user.

**Fix:**
- Parameterized queries only: `db.query('SELECT * FROM users WHERE email = $1', [email])`.
- ORM queries use the ORM's binding, not `raw()` with interpolation.
- For dynamic ORDER BY, validate against an allowlist: `const allowed = ['created_at','name']; if (!allowed.includes(sort)) sort = 'created_at'`.

## Category 10 — File uploads

**Look for:** upload endpoints that trust the client-provided MIME type, don't check magic bytes, don't limit size, don't limit extension, store under the original filename, or serve from the same origin as the app.

**Failing scenarios:**
- User uploads `shell.php` renamed to `.jpg` — server executes it.
- User uploads a 10GB file — disk fills.
- User uploads a photo the app can't decode — app crashes trying to resize.
- User uploads a polyglot HTML/image — opens as a page with the app's cookies.

**Fix:**
- Check magic bytes, not extension or client MIME: use `file-type` npm or `python-magic`. Allow a hard-coded list (JPEG, PNG, WebP, GIF).
- Max size enforced at the reverse proxy (`client_max_body_size 5m;`) and in the handler.
- Decode the image server-side (sharp / Pillow) and re-encode to strip metadata and confirm it's actually decodable. If decode fails, reject with a clear error — don't crash.
- Store under a server-generated id, not the user's filename.
- Serve uploads from a different origin or path with `Content-Disposition: attachment; Content-Type: application/octet-stream` and `X-Content-Type-Options: nosniff`. Never serve under the app origin with the user's MIME.

## Category 11 — Double-submit and multi-tab races

**Look for:** pay/submit buttons that fire the handler every click. Order creation that doesn't deduplicate. Two tabs posting to the same endpoint creating two orders.

**Failing scenarios:**
- User clicks Pay twice, gets charged twice.
- User opens cart in two tabs, submits in both, two orders.
- User clicks a button before React finishes mounting the handler — click goes to the default form submit.

**Fix:**
- Disable the button on first click, show a spinner, re-enable only on completion or explicit retry.
- Client-generated idempotency key (UUID) sent with the request; server rejects duplicates within a window.
- Form has an explicit `<button type="submit">` and the handler calls `e.preventDefault()` first thing. No handlers attached in `useEffect` without a loading state covering the gap.
- Server uses `SELECT ... FOR UPDATE` or an advisory lock on the user's cart during checkout.

## Category 12 — Weird input that breaks forms

**Look for:** inputs with no length limit, phone number regex that rejects valid formats, no normalization of whitespace or punctuation.

**Failing scenarios:**
- User sets name to 40+ characters — breaks UI layout or exceeds DB column.
- User types phone with two dashes (`555--1234`) — regex rejects, user can't continue.
- User enters address with apartment (`123 Main St Apt 4B`) — rejected as "invalid".

**Fix:**
- Every input has a max length matching the DB column, enforced client and server.
- Normalize before validating: phone → strip all non-digits, then check length. Name → trim, collapse internal whitespace. Address → accept the common formats, validate as "non-empty line" not a strict regex.
- Error messages name the real rule: "Phone must have 10 digits" not "Invalid format".

## Category 13 — Account lifecycle

**Look for:** delete account that soft-deletes the email so re-signup is blocked. Hard-delete that leaves orphaned foreign keys. Re-signup that inherits the old account's data unintentionally.

**Failing scenarios:**
- User deletes account, tries to sign up with same email — "email already taken".
- User deletes account, re-signs up, finds the old account's orders attached.

**Fix:**
- On delete: either fully purge the user row (with FK cascade or anonymization of linked records), or if keeping for audit, release the email (set to `deleted+{id}@internal.tombstone` or similar) so it can be reused.
- Re-signup creates a fresh user id with no inherited data.
- Confirm deletion is irreversible before executing (modal with typed confirmation).

## Category 14 — Date and age validation

**Look for:** signup forms that accept any birthday. Age calculated client-side only. No bounds on dates.

**Failing scenarios:**
- User enters birthday in 2099 — treated as valid, age computed negative.
- User enters age `-5` as text — passes because it's a number.

**Fix:**
- Birthday: server validates `date <= today` and `date >= today - 120 years`. Reject with "Please enter a valid date".
- Age is derived from birthday, never stored or trusted from input.
- Use ISO date strings (`YYYY-MM-DD`) in the API, not locale-dependent formats.

## Category 15 — Share links and signed-out access

**Look for:** share links that return 500 or a broken page when opened without a session. Links that auto-redirect to login but lose their destination.

**Failing scenarios:**
- User shares `/notes/abc123` with a friend who isn't signed in — friend sees a crash or blank page.
- Friend signs in and lands on dashboard, not the shared note.

**Fix:**
- Public share links use a separate route with a share token: `/s/{token}`. The token grants read-only access without authentication.
- Private links redirect signed-out users to login with the original URL preserved as `?next=/notes/abc123`, and the login handler honors `next` after auth.
- Both paths render a sensible page when the token/id is invalid (404, not 500).

## Category 16 — Race on button click before load

**Look for:** forms that are visible before their handlers are attached. SSR pages where the button works as a plain form submit until hydration.

**Failing scenario:** User clicks the pay button during the ~500ms hydration gap. Form submits with native defaults, skipping the handler's validation.

**Fix:**
- Button is disabled until hydration completes (`disabled={!hydrated}` where `hydrated` flips in a `useEffect`).
- Form has a server-side fallback handler that reproduces the client-side validation — if the handler isn't attached, the server catches it.
- Never put a `<button>` that does important work outside of a `<form>` with `onSubmit` wiring.

---

## After scanning

For every finding, output:
```
[file:line] {category}: {one-line failing scenario}
Fix: {what changed}
```

If a fix touches more than one file, list all paths. If a fix needs config (nginx, CSP, env), add that as a separate note at the end — don't silently assume it's already there.

Don't lecture. Don't moralize. Don't add "security best practices" that aren't on this list. Fix what's broken, note what you couldn't verify, stop.
