# Site consolidation: OAP's part

Status: **approved by Allen 2026-12-01**, including the redirect plus "moved" banner
for the old origin. Allen's condition: be careful with existing data (several real
contests, all Allen's; no other users yet). See "Protecting existing data" under step 2.
Source: the site consolidation plan in `aotto3/hq` (PLAN.md, SERVICES.md), approved
2026-12-01, tracked there as aotto3/hq#4.

Nothing here is urgent. The triggers:

| Step | What | Can start when |
|---|---|---|
| 1 | MailerSend to Resend | `allenotto.com` is verified in Resend (done by the family site setup) |
| 2 | Custom domain `oapmanager.allenotto.com` | `allenotto.com` DNS is live on Cloudflare |
| 3 | Recreate the `allenotto.com/oapmanager` redirect | DNS on Cloudflare, and before the Wix site is turned off |
| 4 | Close MailerSend, remove its DNS records | 1 and 2 verified live |

Each step becomes its own issue in aotto3/OAPCMGenerator, linked from aotto3/hq#4.
hq#4 closes when all four are closed.

---

## Step 1: email moves to Resend

**Code (one module).** `server/src/mailer.ts` is already the only code that calls
an email API (a test enforces that), and every email (magic link, questionnaire CM
notice) goes through `Mailer.send`. So the change is contained:

- Replace `MAILERSEND_ENDPOINT` with `RESEND_ENDPOINT = 'https://api.resend.com/emails'`.
- Request body becomes Resend's shape: `from: "OAP Contest Manager <signin@allenotto.com>"`,
  `to: [to]`, `subject`, `text`, `html`, and `reply_to` when set (the questionnaire
  notice uses it). Same `Authorization: Bearer <key>` header, plain `fetch`, no SDK.
- Resend answers 200 with `{ id }`; keep the `!res.ok` check and change the error
  prefix to `Resend send failed (...)`.
- Env: `RESEND_API_KEY` replaces `MAILERSEND_API_KEY`. `MAGIC_LINK_FROM_EMAIL` /
  `MAGIC_LINK_FROM_NAME` stay as they are.
- Dev fallback unchanged: no key or no From address logs the email to the console.
- Rewrite the header comment (the "Wix can't do MX" reasoning no longer applies).

**Tests.** `server/test/mailer.test.ts` asserts the exact request; update it to the
Resend URL and body, keep the dev-fallback and error cases, and point the
"one caller" test at `api.resend.com`. `harness.ts` has a "MailerSend is down"
string to rename. `npm test` and `npm run build` in `server/`.

**Docs.** `server/.env.example`, `server/README.md` (section 3 becomes "Resend"; the
deploy env list), `ARCHITECTURE.md` (section 6 says MailerSend and names a stale
`email.ts`; it is `mailer.ts`), `CLAUDE.md` if it mentions the provider, and the
deployment memory file.

**Rollout (no outage).** This is a `server/` change, so merging redeploys the API.
To avoid a window with the wrong key:

1. Allen creates a Resend API key (sending access, `allenotto.com` domain) and adds
   `RESEND_API_KEY` on the Railway API service **before** the merge. Leave
   `MAILERSEND_API_KEY` in place for now (unused after the merge, kept for rollback).
2. Merge; API redeploys.
3. Live test: magic-link sign-in on the live app end to end (email arrives, from
   `signin@allenotto.com`, link signs in). Also submit a test judge questionnaire to
   confirm the CM notice arrives and Reply goes to the judge.
4. Then delete `MAILERSEND_API_KEY` from Railway.

**Data.** This step touches no contest data, accounts or sessions; only the email
transport changes.

**Capacity note.** Resend free is 100 emails a day, shared with the family site. OAP
volume is tiny (sign-ins plus questionnaire notices), but if the cap is ever hit a
magic-link send fails and the user sees a sign-in error; Google sign-in is unaffected.
No code change for this, just awareness.

---

## Step 2: custom domain `oapmanager.allenotto.com`

**Account steps (Allen, or Claude with Allen at the keyboard):**

1. Railway, **frontend** service, Settings, Networking: add custom domain
   `oapmanager.allenotto.com`. Railway shows a CNAME target and a `_railway-verify`
   TXT value.
2. Cloudflare DNS for `allenotto.com`: replace the stale `oapmanager` CNAME (points at
   `xw9euhij.up.railway.app`) with the new target, add the `_railway-verify.oapmanager`
   TXT, both **DNS only (grey cloud)**. Wait for Railway to show the cert issued.
3. Check `https://oapmanager.allenotto.com/api/health` returns `{"status":"ok"}`.
4. Google Cloud Console, the OAuth client: **add** (do not replace yet) the JavaScript
   origin `https://oapmanager.allenotto.com` and redirect URI
   `https://oapmanager.allenotto.com/api/auth/callback/google`.
5. Railway, **API** service: set `SERVER_URL` and `WEB_ORIGIN` both to
   `https://oapmanager.allenotto.com`. Better Auth's trusted origins come from
   `WEB_ORIGIN` (`auth.ts`), so there is nothing else to change for that. The API
   restarts.
6. Live test on desktop and on a phone (the #46 cookie bug): Google sign-in, magic
   link, session survives a reload, sync works.

**The part that needs a decision: the old origin.** The app's working copy lives in
IndexedDB, which browsers scope per origin. Moving from the Railway host to
`oapmanager.allenotto.com` means:

- Synced contests come back automatically after signing in on the new origin.
- Device-only data stays behind on the old origin: Speechwire credentials, theme
  choice, and any edits that had not synced yet.
- Once `SERVER_URL` changes, signing in **on the old host** stops working (Google and
  magic links both land on the new host). Already-signed-in sessions on the old host
  keep working, so those devices could sit on the old host indefinitely without
  knowing.
- An installed PWA on the old host keeps opening the old host. Its service worker
  serves pages from cache, so a server-side redirect never reaches it.
- Judge questionnaire links already sent out point at the old host.

Recommended handling (small code change, ships before the env flip):

- **Keep** the Railway `*.up.railway.app` domain on the frontend service (Railway keeps
  it alongside a custom domain). `/api/*` keeps proxying there.
- `serve.mjs`: when a new optional `PUBLIC_ORIGIN` env is set and a page navigation
  (HTML request, not `/api`, `/assets`, `/sw.js`) arrives on a different host, 301 to
  the same path and query on `PUBLIC_ORIGIN`. Fresh visits and old questionnaire links
  land on the new domain.
- In the app: when `location.origin` is not the public origin, show a persistent
  banner, "OAP Contest Manager has moved to oapmanager.allenotto.com", with a link.
  That reaches installed PWAs once they accept the update prompt. Users re-enter
  Speechwire credentials on the new origin (a known, small cost).
- Before flipping, make sure Allen's own devices show sync up to date.

Alternative (not chosen): skip both code pieces and just tell the handful of users.

**Protecting existing data.** The server copy (Postgres) is the source of truth across
origins and nothing in this step touches it; the risk is data that only exists in one
browser. Rules for the cutover:

- Nothing here deletes or clears anything. The redirect and banner only send people
  elsewhere; the old origin's IndexedDB stays intact on every device, so it remains a
  fallback copy. No code may clear storage, unregister the service worker, or delete
  contests as part of the move.
- The old host keeps proxying `/api/*`, so a device still running on the old origin
  keeps syncing to the same server. Its edits are never stranded.
- The redirect is behind `PUBLIC_ORIGIN`; unsetting it turns the redirect off with no
  deploy of code.

Cutover checklist (before changing `SERVER_URL`):

1. On every device Allen uses, open the app on the old address and confirm the sync
   status shows up to date (no pending changes).
2. Export every contest to a contest file with the dashboard Export button (it keeps judge
   preferences) and keep the files in a folder as an offline backup.
3. Confirm Railway Postgres point-in-time recovery is still on, and note the time of
   the cutover so a restore point is known.
4. Write down the Speechwire credentials (device-only, they do not move).

After the flip:

5. Sign in on `oapmanager.allenotto.com` and wait for the first sync. Check the
   dashboard lists the same contests (count and names) as the old address, and open
   two or three to spot-check judges, schedule and checkpoints.
6. Only then start editing on the new address. Re-enter Speechwire credentials.
7. If anything is missing: stop, do not edit, compare against the exported files and
   the old address (still intact), and import the missing contest file if needed.

The `serve.mjs` redirect and the banner get tests where the repo's conventions allow
(the redirect decision as a pure function of host, path and `PUBLIC_ORIGIN`); the
banner is UI and is checked by hand.

**Docs.** `server/README.md` section 2d (Wix steps become Cloudflare steps; the
"abandoned" note goes), `ARCHITECTURE.md` "Domain note", `app/README.md`,
`USER_GUIDE.md`, `server/.env.example`, the deployment memory, and `SERVICES.md` in hq.

**Later, separately.** Google OAuth is still in Testing mode (100-user list). Publishing
it needed a real domain and the privacy page; both will exist after this step. Not
in scope here, but worth an issue once step 2 is live.

---

## Step 3: recreate `allenotto.com/oapmanager`

- Cloudflare, `allenotto.com` zone, Rules, Redirect Rules: if hostname is
  `allenotto.com` or `www.allenotto.com` and path is `/oapmanager` or starts with
  `/oapmanager/`, 301 to `https://oapmanager.allenotto.com` (path not preserved; the
  old Wix redirect only ever sent people to the app root). The apex/www records must
  be proxied (orange cloud) for a redirect rule to fire; that is the family-site
  side's call, so confirm with that setup.
- Test with `curl -I https://allenotto.com/oapmanager` before the Wix site is turned
  off.
- Docs: `USER_GUIDE.md` and `app/README.md` lead with `https://oapmanager.allenotto.com`
  and mention the short link as an alias.

If step 2 is not live yet when Wix is about to go away, the rule can temporarily point
at the Railway frontend URL instead.

---

## Step 4: cleanup (Allen)

After steps 1 and 2 are verified live:

- Close the MailerSend account.
- Remove its four DNS records on `allenotto.com` in Cloudflare: the SPF
  `include:_spf.mailersend.net` (edit the SPF TXT, do not delete the whole record if
  Resend or anything else shares it), `mlsend2._domainkey`, `mta`, `email`.
- Remove the old Google OAuth redirect URI and JavaScript origin for the Railway host
  (only once nobody needs to sign in there).
- Update hq `SERVICES.md`; close the issue; close hq#4.

---

## Issues to open (after approval)

| # | Title | Labels |
|---|---|---|
| 1 | Switch email from MailerSend to Resend | `oap` |
| 2 | Custom domain oapmanager.allenotto.com (plus old-origin handling) | `oap` |
| 3 | Recreate allenotto.com/oapmanager as a Cloudflare redirect | `oap` |
| 4 | Close MailerSend and remove its DNS records | `oap` |

Each body links this plan and states its trigger. Then a comment on aotto3/hq#4 lists
all four.
