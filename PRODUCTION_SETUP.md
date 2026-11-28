# 8SpeedyService — Production Setup Guide

This guide covers the steps to take both apps live on the Play Store: **8SpeedyService** (customer app, this repository) and **8Speedy Partner** (mechanic app, repository `8SpeedyService.Partner`). Follow the steps in order.

---

## What is built

| Area | Status |
|---|---|
| **Database** | `supabase/migrations/`: 11 migrations (schema, RLS, RPCs, mechanic app, vehicles, account deletion, voice notes, two security audits, chat, AI, payments), **all live** |
| **Security (RLS)** | Every user sees only their own data; all writes go through server functions; a mechanic never receives the Start OTP |
| **Payments** | The server creates the Razorpay order (price from the database), verifies the signature and checks the payment with the Razorpay API; a webhook acts as a backup |
| **Free credits / referrals** | 5 credits on sign-up, safe against double taps, credit returned on cancellation; +1 credit for the referrer on a friend's first job |
| **My Vehicles** | Customers save vehicles as type → brand → model → number plate; the server sets the price from the vehicle type |
| **Account deletion** | In-app "Delete my account" in both apps, plus a web page (Google Play requirement) |
| **Logo and icons** | Launcher icons for both apps (adaptive and themed), native splash, 512 px Play Store icon and feature graphic (`store/`) |
| **Design** | Poppins font, new splash and login screens, original vehicle illustrations (`assets/vehicles/`, no brand logos or photos) |
| **Legal** | `legal-site/`: privacy policy, terms, partner terms, delete-account page |
| **Partner (mechanic) app** | Separate repository: login, self-registration with admin verification, Online/Offline, nearby requests, job flow, history, account deletion |
| **Call-style job alerts** | Partner app: a new request opens a full-screen, phone-call style alert with an original ringtone, even on the lock screen |
| **Voice notes** | Customers can describe the problem by voice (up to 60 seconds); nearby mechanics can listen. Private bucket protected by RLS |
| **Test APKs (CI)** | GitHub Actions on every push: analyze, tests, obfuscated APK, security scan, emulator run → `test-build` release |
| **8Speedy Assist (AI)** | Customers describe the problem in their own words (English, Hindi or Bengali) and get likely causes, urgency, whether it is safe to ride, an estimated repair cost and what to do now. Uses a large language model API; if no key is set or the call fails, a built-in expert system answers. Helpful / Report buttons under every answer |
| **AI repair guide (Partner)** | Checklist, tools and parts, and safety notes for the active job, in English, Hindi or Bengali |
| **In-app chat** | Customer ↔ assigned mechanic with quick replies; links and UPI IDs are blocked to prevent fraud |
| **Live tracking 2.0** | Private realtime channels (only the customer and their mechanic can listen), ETA, mechanic card, **SOS** (112 / 108, trip sharing without the OTP) |
| **Bills, reviews, places** | The mechanic enters a repair bill at the end of the job → digital bill for the customer; review tags; saved Home / Work places |
| **Earnings dashboard (Partner)** | Earnings for today, this week and 30 days, a 7-day chart, completion rate and rating |
| **Payments 2.0** | Every order is recorded so no payment is lost, authorized payments are captured automatically, and cancelled or duplicate payments are **refunded automatically** (every 10 minutes) |
| **Security audit #2** | 14 attack families, all fixed and live. Report: `SECURITY_AUDIT.md` |
| **Scale** | Indexes, per-user rate limits, adaptive polling, realtime broadcast, clean-up jobs (voice notes after 30 days, chat and AI requests after 180 days) |

---

## Step 1 — Supabase database

1. Create a project at https://supabase.com (region **Mumbai**) and open the **SQL Editor**.
2. Paste and **run** each migration **one at a time, in this order**:
   1. `supabase/migrations/20261117000001_init_8speedyservice.sql`
   2. `supabase/migrations/20261117000002_mechanic_partner_app.sql`
   3. `supabase/migrations/20261118000003_vehicles_and_account_deletion.sql`
   4. `supabase/migrations/20261120000004_voice_notes.sql`: voice notes (bucket, policies, RPCs)
   5. `supabase/migrations/20261120000005_security_hardening.sql`: fixes from the first security audit
   6. `supabase/migrations/20261121000006_security_scale_features.sql`: audit #2 fixes, scale indexes, chat, saved places, AI storage, refund-safe payments, private realtime topics, clean-up cron
   7. `supabase/migrations/20261121000007_api_guard.sql`: API guard, so the REST API only exposes the functions and tables created by these migrations (PostGIS helper functions return 404). **Emergency off switch** (if an app call ever returns 404): `ALTER ROLE authenticator RESET pgrst.db_pre_request; NOTIFY pgrst, 'reload config';`
   8. `supabase/migrations/20261121000008_maintenance_cron.sql`: calls the `maintenance` Edge Function every 10 minutes (automatic refunds, voice-note clean-up), authenticated with a one-time nonce so no secret has to be shared
   9. `supabase/migrations/20261121000009_partner_history_v3.sql`: repair bill and review tags in the partner history
   10. `supabase/migrations/20261121000010_ai_feedback_retention.sql`: Helpful / Report for AI answers, 180-day retention for chat and AI requests
   11. `supabase/migrations/20261121000011_fk_indexes.sql`: two indexes recommended by the performance advisor

   All migrations are re-runnable: they contain no `DROP` of data. All 11 are applied to the production project.
3. **Database → Extensions**: enable `pg_cron`, then run the "AUTO-EXPIRE" `DO $$ … $$;` block from the first migration again.
4. Copy the **Project URL** and the **anon / publishable key** from **Project Settings → API** into `env/prod.json` (in both repositories).

> Quick way to copy a file on Windows (PowerShell):
> `Get-Content .\supabase\migrations\20261118000003_vehicles_and_account_deletion.sql -Raw | Set-Clipboard`

### Phone OTP (required, not free)

Enable **Authentication → Sign In / Providers → Phone** and connect an SMS provider (Twilio, MessageBird, Vonage or Textlocal). India also requires DLT registration. For testing and for the Play Store reviewer, add a **Test OTP** (for example `919999999999=123456`).

### Auth security settings (production)

- **Authentication → Rate Limits → SMS OTPs sent per hour:** start with **30** to limit SMS fraud costs; raise it when needed. The default for token verifications is fine.
- **Authentication → Providers → Phone:** OTP expiry **300 seconds**, OTP length **6**.
- **Authentication → Sign In / Providers → Email:** **turn it off**. The apps only use phone login, and accounts created by e-mail get no data anyway, so there is no reason to allow them.
- **Authentication → Attack Protection:** turn on **CAPTCHA** (hCaptcha or Turnstile) to protect against OTP floods. Both apps must send a captcha token first (planned); until then keep the SMS limit at 30 per hour.
- **Realtime → Settings → Allow public access:** turn it **off** once every user is on app version **1.1.0 or later** (1.1.0 uses only private channels; old 1.0.x installs still use public channels).

## Step 2 — Edge Functions (Razorpay, AI, refunds, account deletion)

1. In the Razorpay dashboard, complete KYC, create live keys under **Settings → API Keys**, and turn **Payment Capture → Automatic** on.
2. Deploy with the Supabase CLI (Windows: `scoop install supabase` or `npx supabase`):

```bash
cd 8SpeedyService
supabase login
supabase link --project-ref YOUR-PROJECT-REF

supabase secrets set RAZORPAY_KEY_ID=rzp_live_xxx RAZORPAY_KEY_SECRET=xxx RAZORPAY_WEBHOOK_SECRET=your_random_secret

supabase functions deploy razorpay-create-order
supabase functions deploy razorpay-verify-payment
supabase functions deploy razorpay-webhook --no-verify-jwt
supabase functions deploy delete-account
supabase functions deploy ai-assistant
supabase functions deploy maintenance --no-verify-jwt
```

Always deploy functions from a local checkout with these commands. Redeploy a function after every change to its code.

**AI assistant:** create an API key at https://console.anthropic.com and add it under Supabase → **Edge Functions → Secrets** as `ANTHROPIC_API_KEY` (optional: `AI_MODEL` to choose the model, `AI_EFFORT`, default `low`). Without the key, the built-in expert system answers and the app labels it "Expert guide". The key lives only in Supabase secrets, never in the app or in git. Cost control: `app_config.ai_daily_limit_customer` (15 per day) and `app_config.ai_daily_limit_mechanic` (40 per day); switch AI off completely with `app_config.ai_enabled = false`.

3. Razorpay → **Settings → Webhooks → Add**:
   URL `https://YOUR-PROJECT-REF.supabase.co/functions/v1/razorpay-webhook`,
   Secret = the value of `RAZORPAY_WEBHOOK_SECRET`, Events: `payment.captured`, `order.paid`, **`refund.processed`, `refund.failed`**.

> ⚠️ Never put `RAZORPAY_KEY_SECRET` in the app or in git.

### Refunds (automatic)

When a paid booking is cancelled before a mechanic takes it, or a booking is paid twice, the `maintenance` function refunds the payment through Razorpay every 10 minutes: `refund_status` goes REQUESTED → PROCESSING → REFUNDED. If a refund fails (`FAILED`), refund it manually in the Razorpay dashboard and set the status to `REFUNDED`.

To switch automatic refunds off: `app_config.auto_refunds_enabled = false`. The manual process is then: Table Editor → bookings → rows with `refund_status = REQUESTED` → refund in Razorpay → set `REFUNDED`.

### Reviewing reported AI answers (Google Play policy)

Run this in the SQL Editor once a week:

```sql
SELECT id, mode, feedback, feedback_note, output->>'summary' AS answer, feedback_at
  FROM public.ai_requests WHERE feedback IN ('wrong', 'unsafe', 'offensive')
 ORDER BY feedback_at DESC;
```

## Step 3 — Mechanics (Partner app)

- **Self-registration:** the mechanic logs in to the Partner app and fills in the form → a row with `is_verified = false`.
- **Added by the admin:** Table Editor → `mechanics` → `full_name`, `phone` (`+91…`), `vehicle_specialties`. When the mechanic logs in with that number, the account is linked automatically.
- **Verification:** set `is_verified = true` after checking the documents. Only then can the mechanic go Online.
- Force update: `app_config.min_partner_version` (Partner app) and `app_config.min_android_version` (customer app).

## Step 4 — Legal website (live)

The site is served by GitHub Pages from the `gh-pages` branch of this repository:

| Page | Link (use these in the Play Console) |
|---|---|
| Home | https://durgadas-karmakar07.github.io/8SpeedyService/ |
| Privacy policy | https://durgadas-karmakar07.github.io/8SpeedyService/privacy.html |
| Terms (customer) | https://durgadas-karmakar07.github.io/8SpeedyService/terms.html |
| Partner terms | https://durgadas-karmakar07.github.io/8SpeedyService/partner-terms.html |
| Delete account | https://durgadas-karmakar07.github.io/8SpeedyService/delete-account.html |

- To change a page, update the file in `legal-site/` (main branch) **and** in the `gh-pages` branch.
- Inside the apps, the privacy policy and terms open in the app itself, so they do not depend on the website.
- Fill in the real name and address of the Grievance Officer (IT Rules, India).
- These pages are based on a template; have them reviewed by a lawyer or chartered accountant before launch.

## Step 5 — App details (both apps)

Customer: `lib/core/constants/app_constants.dart` · Partner: `lib/core/constants.dart`

- `supportPhoneNumber`, `whatsappSupportUrl`: set to +91 96352 97320
- `legalBaseUrl`: `https://durgadas-karmakar07.github.io/8SpeedyService`
- For every release, update `version:` in `pubspec.yaml` and `appVersion` together (`1.0.1+2`, …).

## Step 6 — Build (on your computer)

```bash
flutter clean
flutter pub get
flutter analyze
flutter test
flutter run --dart-define-from-file=env/prod.json          # test on a phone
```

Create the release keystore once and keep the file and passwords safe; without them the app can never be updated:

```bash
keytool -genkey -v -keystore C:\Users\<you>\upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```

Create `android/key.properties` in both repositories (it is git-ignored):

```
storePassword=xxxx
keyPassword=xxxx
keyAlias=upload
storeFile=C:/Users/<you>/upload-keystore.jks
```

Build the Play Store bundle (obfuscated to make reverse engineering harder):

```bash
flutter build appbundle --release --obfuscate --split-debug-info=build/symbols --dart-define-from-file=env/prod.json
```

Output: `build/app/outputs/bundle/release/app-release.aab`. Keep the `build/symbols` folder; it is needed to read crash reports.

## Step 6b — Test APKs for testers (no computer needed)

GitHub Actions builds a **test APK** of both apps on every push (`.github/workflows/build-apk.yml`):

| App | Download link (open on the phone → Install) |
|---|---|
| Customer | https://github.com/durgadas-karmakar07/8SpeedyService/releases/download/test-build/8SpeedyService-test.apk |
| Partner | https://github.com/durgadas-karmakar07/8SpeedyService.Partner/releases/download/test-build/8Speedy-Partner-test.apk |

- The first time, Android asks to "Install unknown apps"; allow it for the browser or WhatsApp.
- Test APKs are signed with a CI test key, so a new build installs over the old one. If there is no build for 7 days the key can change; testers then uninstall the old app once and install the new one.
- Always build the Play Store `.aab` **on your own computer** with your upload key (Step 6). Never upload the CI APK to the Play Store.
- Logs, the security report and emulator screenshots for each build are attached to the `ci-logs-test-build` release.
- Optional: add `SUPABASE_URL` and `SUPABASE_ANON_KEY` under **Settings → Secrets and variables → Actions**. Without them the workflow uses the project's publishable key, which is public by design (it ships inside every APK; the data is protected by RLS).

## Step 7 — Play Console

1. Create a developer account at https://play.google.com/console (one-time fee of $25). New personal accounts must run **closed testing with 12 testers for 14 days** before production, so start early.
2. Create **two apps**: `8SpeedyService` and `8Speedy Partner`.
3. Listing text, icon, feature graphic, Data safety and App content answers:
   - Customer: `store/PLAY_STORE_LISTING.md` (this repository)
   - Partner: `store/PLAY_STORE_LISTING.md` (Partner repository). Fill in the **Foreground service** and **Full-screen intent** declarations (call-style alerts; answer "No" to "Is your app's core functionality calling or alarms?").
   - Customer Data safety includes **Audio → Voice or sound recordings** (optional voice note), **Messages → Other in-app messages** (chat) and AI questions (user-generated content); see the table in the listing file.
   - Partner Data safety includes **Messages** (chat) and **Financial info → Other** (repair bills and earnings).
4. Testing → Closed testing → upload the `.aab` → add the testers' Gmail addresses.

## Step 8 — Pre-launch test checklist

- [ ] Log in with a new number → `customers` row with 5 credits
- [ ] Add a vehicle: Scooter → Honda → Activa 6G → number plate → card appears on Home
- [ ] Partner: register → set `is_verified = true` → go Online → the request shows "Honda Activa 6G" (no number plate)
- [ ] Accept → live tracking in the customer app; the number plate appears on the partner's job screen
- [ ] Arrived → customer's OTP → Complete → customer rating
- [ ] Partner releases the job → customer app returns to the radar
- [ ] Customer cancels an accepted booking → "Job closed" popup in the Partner app
- [ ] With 0 credits → paid booking (Razorpay test keys) → `payment_status = PAID`
- [ ] Customer: Account & Privacy → save name → the mechanic sees the name
- [ ] Delete account (test number) → login screen; phone stored as `deleted-…` in the database; a new sign-up with the same number works
- [ ] Partner deletes account → mechanics row shows "Deleted Partner"
- [ ] App icon, splash (orange / navy) and the Android 12+ splash look correct
- [ ] `min_android_version = 9.0.0` → force-update dialog; then set it back to `1.0.0`
- [ ] Partner Online → booking from another phone → the Partner phone **rings** (app open, in the background, and with the screen locked)
- [ ] Ringing screen: Accept → job screen; Decline → request stays in the list; after 40 seconds it shows as missed
- [ ] Android 14+: "Allow full-screen alerts" banner → turn the setting on → full screen appears on the lock screen
- [ ] Customer: mic → speak for 10 seconds → play it back → book → the voice note plays on the request in the Partner app
- [ ] Customer with a voice note deletes the account → their folder in the `voice-notes` bucket is empty
- [ ] **AI (1.1.0):** Issue summary → "Not sure what's wrong? Ask 8Speedy Assist" → describe a starting problem in Hindi → causes, cost and "Do this now" appear (label "AI" with the API key, otherwise "Expert guide") → "Use these issues & book"
- [ ] Under an AI answer: 👍 / Report → Report → "Unsafe advice" → the row appears in the SQL query above
- [ ] Partner job screen → "AI repair guide: steps, tools & parts" → switch between English, Hindi and Bengali
- [ ] Chat: messages arrive on both sides within 5–6 seconds; sending a link or UPI ID shows an error
- [ ] Live tracking: ETA visible; SOS → 112 / 108 / trip share (the shared message must not contain the OTP)
- [ ] Partner enters the bill (₹ amount + note) on completion → the customer sees the repair bill, also in My Bookings
- [ ] Partner job screen 📞 button → the customer's number is fetched (in 1.1.0 the number is not in the job data; it comes from a separate, logged call)
- [ ] Customer books and cancels 3 times before a mechanic accepts → the 4th booking shows the 30-minute cooldown message
- [ ] Partner releases 3 jobs within 24 hours → 12-hour pause banner
- [ ] Partner enters 5 wrong OTPs → customer gets a "New OTP" button → the job starts with the new OTP
- [ ] Partner Earnings & Jobs: 7-day chart and completion rate

## Security audit #2 — 21 Nov 2026 (14 attack families)

Full report: **`SECURITY_AUDIT.md`**. In short, 9 new weaknesses were found (PostGIS RPCs, phishing names, "ring bombing", fake issue tags and UPI notes, lost payments, phone-number harvesting, trilateration of a mechanic's exact location, location scraping, e-mail sign-up). All are **fixed and live**, and each attack was run again to verify the fix.

## Manual dashboard tasks

1. Supabase → Edge Functions → Secrets: `ANTHROPIC_API_KEY` (for live AI answers)
2. Supabase → Authentication: Email provider **off**, SMS rate limit 30 per hour, CAPTCHA later
3. Supabase → Realtime → Settings: "Allow public access" **off** once all users are on 1.1.0+
4. Razorpay → Webhooks: add the `refund.processed` and `refund.failed` events; live keys and KYC
5. Firebase project and `google-services.json` (for push notifications, the next major task)
6. Play Console: Data safety with the new rows (ready in the listing files)

## Security audit — 20 Nov 2026 (10 attack attempts)

| # | Attack (with the public APK key) | Result |
|---|---|---|
| 1 | Read every table without logging in (customers, bookings, mechanics) | ✅ Blocked: anon has no SELECT |
| 2 | Log in and read other users' data | ✅ Blocked: RLS; a random user saw 0 of 5 bookings |
| 3 | Direct write: mark own booking PAID or grant 999 free credits | ✅ Blocked: only the user's own name is editable; everything else goes through server RPCs |
| 4 | A mechanic reads the customer's Start OTP | ✅ Blocked: no mechanic RPC or realtime payload contains the OTP |
| 5 | Fake payment (signature, amount, or another booking's payment) | ✅ Blocked: HMAC + Razorpay API + amount + order checks |
| 6 | Delete another user's account / take a job with an unverified mechanic account | ✅ Blocked |
| 7 | **Wipe the PostGIS `spatial_ref_sys` table with the public key (takes the whole app down)** | ❌ **Was possible** → ✅ fixed and live: anonymous DELETE is now blocked (tested) |
| 8 | OTP guessing: 4 wrong tries → release the job → another mechanic gets 5 more tries on the same OTP | ⚠️ Weakness → fixed: a new OTP is issued on release |
| 9 | A mechanic sends a fake or wrong GPS location | ⚠️ Weakness → fixed: coordinates outside India or half-filled are rejected |
| 10 | Unpack the APK and look for secret keys | ✅ No secrets (CI scans every build); code obfuscated; not debuggable; backup off; cleartext HTTP blocked; 16 KB aligned; targetSdk 36 |

Extra fixes: a customer could see the mechanic's live location for 24 hours after a job (now 2 hours); the Partner app's exported lock-screen activity could be spoofed (now protected by a one-time token); the voice-note bucket is private with a limit of 3 uploads.

Still open (on Supabase's side, outside the project's control): PostGIS `st_estimatedextent` functions are public. They only reveal an approximate map extent (low risk). Supabase support can move PostGIS to the `extensions` schema.

## Note — OpenStreetMap tiles

`tile.openstreetmap.org` is fine at launch with low traffic, but heavy commercial use is not allowed. As usage grows, set `osmTileUrl` in both apps to a MapTiler or Stadia Maps URL (both have free tiers).
