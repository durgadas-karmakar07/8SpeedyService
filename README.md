<div align="center">

<img src="store/feature_graphic_1024x500.png" alt="8SpeedyService: Vehicle broke down? Help is on the way. Durgapur, live tracking, verified mechanics" width="720">

# 8SpeedyService

**On-demand roadside mechanics for Durgapur: book a nearby verified mechanic and watch them arrive on a live map.**

![Status](https://img.shields.io/badge/status-pre--launch%20v1.1.0-FF5722)
![Flutter](https://img.shields.io/badge/Flutter-3.47%2B-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.14-0175C2?logo=dart&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20PostGIS-3FCF8E?logo=supabase&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-UPI%20payments-0C2451?logo=razorpay&logoColor=white)
![AI](https://img.shields.io/badge/AI-LLM%20assistant-7C3AED)
![Android](https://img.shields.io/badge/Android-app-3DDC84?logo=android&logoColor=white)

[About](#about) · [Features](#features) · [How it works](#how-it-works) · [Architecture](#architecture) · [Security](#security) · [Getting started](#getting-started) · [Roadmap](#roadmap)

</div>

---

## About

When a scooter gets a puncture or a car will not start on the road, finding a mechanic in a city like Durgapur means asking around, calling numbers you do not have, and waiting without knowing if anyone is coming.

**8SpeedyService** works like a ride-hailing app, but for repairs. The customer drops a pin, picks the vehicle and the problem, and the request goes to verified mechanics nearby. The first mechanic to accept is shown on a live map with an ETA, the customer and mechanic can chat or call, and the work only starts when the customer shares a 4-digit Start OTP. At the end the customer gets a digital repair bill and rates the mechanic.

It is my own startup idea, built as **two Android apps on one backend**:

| | Customer app (this repo) | Partner app (for mechanics) |
|---|---|---|
| Repository | `8SpeedyService` | [`8SpeedyService.Partner`](https://github.com/durgadas-karmakar07/8SpeedyService.Partner) |
| Package | `com.speedyservice.customer` | `com.speedyservice.partner` |
| Who uses it | People whose vehicle broke down | Verified local mechanics |

This repository also holds the **shared backend** (Supabase migrations and Edge Functions) and the **legal website**.

**Status:** version 1.1.0, all backend migrations live, test APKs built by CI on every push. Next: real-phone testing, then Play Store closed testing. Service area at launch: Durgapur (City Centre, Benachity, Bidhannagar, A-Zone, B-Zone and nearby).

**Legal site (live):** [durgadas-karmakar07.github.io/8SpeedyService](https://durgadas-karmakar07.github.io/8SpeedyService/): privacy policy, terms, partner terms and account deletion.

## Features

| Feature | Status |
|---|---|
| Phone OTP login, onboarding, 5 free bookings on sign-up, referral codes | Done |
| **My Vehicles:** type → brand → model → number plate, with illustrated vehicle images (scooter, bike, car, SUV, e-rickshaw, auto, cycle, pickup, truck) | Done |
| Pin the exact location on a map, or pick a saved place (Home / Work) | Done |
| Choose the problem (puncture, battery, starting trouble, chain/brakes, towing…) or describe it | Done |
| **Voice note:** record up to 60 seconds about the problem; nearby mechanics can listen before accepting | Done |
| **8Speedy Assist (AI):** describe the problem in English, Hindi or Bengali and get likely causes, urgency, a typical repair cost and what to do while waiting, then book with one tap | Done |
| Radar search for nearby mechanics, first to accept gets the job | Done |
| **Live tracking:** mechanic on the map with ETA and a mechanic card | Done |
| In-app chat with quick replies, and direct calling | Done |
| **Start OTP:** a 4-digit code the customer shares only when work begins; a new OTP can be issued | Done |
| Digital repair bill, rating and review tags; history in My Bookings | Done |
| **SOS sheet:** call 112 / 108 and share the trip with family | Done |
| Platform fee by vehicle type, paid by UPI through Razorpay, with automatic refunds | Done |
| Cancel with credit refund; anti-abuse cooldowns | Done |
| In-app account deletion and privacy/terms pages (Google Play requirements) | Done |
| Force-update and service messages controlled from the server | Done |
| Push notifications for booking updates (FCM) | Planned |
| Play Store launch | Next |

## How it works

```mermaid
flowchart LR
    A[Customer pins location,<br/>vehicle and problem] --> B[Request goes to verified<br/>mechanics within range]
    B --> C[Mechanic's phone rings<br/>first to accept gets it]
    C --> D[Live tracking, ETA,<br/>chat and call]
    D --> E[Customer shares<br/>4-digit Start OTP]
    E --> F[Repair, then digital bill<br/>and rating]
```

- **Customer:** books in a few taps and always sees who is coming and where they are.
- **Mechanic:** goes Online in the Partner app and receives nearby requests as a full-screen ringing alert.
- **Money:** the repair charge is paid directly to the mechanic. The app only charges a small platform fee at booking (by default ₹10–₹40 depending on the vehicle, set on the server), the first 5 bookings are free, and refunds are handled automatically.

### Booking lifecycle

```mermaid
stateDiagram-v2
    [*] --> SEARCHING: customer books
    SEARCHING --> ACCEPTED: mechanic accepts
    ACCEPTED --> SEARCHING: mechanic releases the job
    ACCEPTED --> ARRIVED: mechanic arrives
    ARRIVED --> IN_PROGRESS: correct Start OTP
    IN_PROGRESS --> COMPLETED: repair bill submitted
    SEARCHING --> CANCELLED: customer cancels / request expires
    ACCEPTED --> CANCELLED: customer cancels
    COMPLETED --> [*]
    CANCELLED --> [*]
```

## Tech stack

| Layer | Technology |
|---|---|
| Mobile apps | Flutter 3.47+, Dart 3.14, Material, Poppins font |
| Maps and location | flutter_map with OpenStreetMap tiles, geolocator, geocoding |
| Native Android | Kotlin (voice note recording and playback through a MethodChannel) |
| Backend | Supabase: Phone OTP Auth, PostgreSQL 17 with PostGIS, Row Level Security, SQL RPCs |
| Real time | Supabase Realtime private broadcast topics, with polling as a fallback |
| Files | Supabase Storage (private `voice-notes` bucket, signed URLs) |
| Server logic | Supabase Edge Functions (Deno, TypeScript) |
| Payments | Razorpay (server-created orders, signature verification, webhook, automatic refunds) |
| AI | Large language model API called from an Edge Function, with a rule-based expert system as a fallback |
| Scheduled jobs | pg_cron + pg_net (expire stale bookings, refunds, clean-up) |
| CI | GitHub Actions: analyze, tests, release APK, security checks, emulator smoke test |
| Legal site | Static HTML on GitHub Pages |

## Architecture

```mermaid
flowchart TB
    subgraph Apps["Android apps (Flutter)"]
        CU[Customer app]
        PA[Partner app]
    end
    subgraph SB["Supabase (Mumbai region)"]
        AU[Auth<br/>phone OTP]
        DB[(Postgres + PostGIS<br/>RLS + RPCs)]
        RT[Realtime<br/>private topics]
        ST[Storage<br/>voice notes]
        EF[Edge Functions]
    end
    RZ[Razorpay]
    AI[AI model API]
    CU <--> AU
    PA <--> AU
    CU <--> DB
    PA <--> DB
    DB --> RT
    RT --> CU
    RT --> PA
    CU --> ST
    ST --> PA
    CU <--> EF
    PA <--> EF
    EF <--> RZ
    EF <--> AI
```

- Apps only **read their own rows**; every write goes through a `SECURITY DEFINER` RPC that checks the user. Prices, fees and free credits are always decided on the server.
- Database triggers send status, location and chat updates over private Realtime topics. Payloads never contain the Start OTP or phone numbers.
- Edge Functions: `razorpay-create-order`, `razorpay-verify-payment`, `razorpay-webhook`, `ai-assistant`, `delete-account`, `maintenance`.

## Security

Both apps and the backend went through two self-run security audits (10 attacks, then 14 attack families), using only what a real attacker has: the public app key and normal accounts. Every finding is fixed and live. Highlights:

- **Row Level Security on every table**; cross-user reads were tested by impersonation and return zero rows.
- **API guard:** the REST API can only reach functions and tables created by the project's own migrations.
- **Payments:** server-side amounts, signature and API verification, HMAC-checked webhook, and automatic refunds for duplicate or late payments.
- **Start OTP** is never sent to mechanics, attempts are limited, and a new OTP is issued when a mechanic releases a job.
- **Privacy:** mechanic locations are blurred on a grid before they are shown to customers, the customer's phone number reaches a mechanic only through a logged, rate-limited call, and AI requests never include phone numbers or exact coordinates.
- **Abuse limits:** cooldowns after repeated cancellations, daily booking caps, rate limits on chat, location and AI, and links or UPI IDs blocked in chat and notes.
- **Secrets:** only the publishable Supabase key ships in the app; Razorpay and AI keys live only in Supabase secrets. CI scans every APK for secrets and unsafe flags.

Full report: [SECURITY_AUDIT.md](SECURITY_AUDIT.md).

## How AI is used

| Aspect | Details |
|---|---|
| Feature | **8Speedy Assist** turns a problem description into likely causes, urgency, a typical cost range, do-now and avoid tips, and suggested issue tags for the booking. |
| Languages | English, Hindi, Bengali |
| Where it runs | Edge Function `ai-assistant` calls a large language model API with a JSON schema, so the app always gets a structured answer. The API key stays on the server. |
| Fallback | If the AI is not configured or fails, a built-in expert system answers and the app labels it "Expert guide". |
| Limits and safety | Daily limits per user, an on/off switch in `app_config`, Helpful / Report buttons under every answer (Google Play AI-content policy), and AI requests deleted after 180 days. |

The same function powers the **AI repair guide** in the Partner app.

## Getting started

### Prerequisites

- [Flutter](https://docs.flutter.dev/get-started/install) 3.47 or newer (Dart 3.14), Android SDK, JDK 17+
- A [Supabase](https://supabase.com/) project and the [Supabase CLI](https://supabase.com/docs/guides/cli)
- A [Razorpay](https://razorpay.com/) account (test keys are fine for development)
- Optional: an Anthropic API key for the AI assistant

### 1. Clone

```bash
git clone https://github.com/durgadas-karmakar07/8SpeedyService.git
cd 8SpeedyService
```

### 2. Backend

Run the SQL files in `supabase/migrations/` **in order** (Supabase SQL editor, or `supabase db push`), enable Phone auth, then set the secrets and deploy the functions:

```bash
supabase login
supabase link --project-ref <your-project-ref>

supabase secrets set RAZORPAY_KEY_ID=... RAZORPAY_KEY_SECRET=... RAZORPAY_WEBHOOK_SECRET=...
supabase secrets set ANTHROPIC_API_KEY=...        # optional

supabase functions deploy razorpay-create-order
supabase functions deploy razorpay-verify-payment
supabase functions deploy razorpay-webhook --no-verify-jwt
supabase functions deploy ai-assistant
supabase functions deploy delete-account
supabase functions deploy maintenance --no-verify-jwt
```

The full step-by-step guide (auth settings, webhooks, mechanics, legal site, Play Console) is in [PRODUCTION_SETUP.md](PRODUCTION_SETUP.md).

### 3. App configuration

Copy `env/example.json` to `env/prod.json` (git-ignored) and fill in:

| Key | Description |
|---|---|
| `SUPABASE_URL` | Your Supabase project URL |
| `SUPABASE_ANON_KEY` | The publishable (anon) key, safe to ship in the app |
| `RAZORPAY_KEY_ID` | Razorpay key ID (never the key secret) |

### 4. Run

```bash
flutter pub get
flutter analyze
flutter test
flutter run --dart-define-from-file=env/prod.json
```

Release build for the Play Store:

```bash
flutter build appbundle --release --obfuscate --split-debug-info=build/symbols --dart-define-from-file=env/prod.json
```

Never commit `env/prod.json`, `android/key.properties` or any secret key.

## Continuous integration

Every push to `main` runs [`.github/workflows/build-apk.yml`](.github/workflows/build-apk.yml):

1. `flutter analyze` and the unit and widget tests
2. Preview images of key screens
3. An obfuscated release APK
4. Checks on the APK: no debuggable, backup or cleartext flags, 16 KB page alignment, secret scan
5. A smoke run on an Android 14 emulator with screenshots

The APK is published to the `test-build` GitHub release so friends and testers always have the latest build.

## Project structure

```
8SpeedyService/
├── lib/
│   ├── screens/         Splash, onboarding, login, home map, issue summary, radar,
│   │                    live tracking, job completed, AI assist, chat, vehicles, drawer pages
│   ├── services/        Auth, bookings, live updates, payments, vehicles, voice, AI
│   ├── models/          Booking, customer, mechanic, vehicle, config, AI models
│   ├── widgets/         Loaders, SOS sheet, voice recorder, AI feedback, shared UI
│   └── core/            Constants, vehicle catalog, legal text, helpers
├── supabase/
│   ├── migrations/      11 numbered SQL migrations (schema, RLS, RPCs, cron, security)
│   └── functions/       Edge Functions: Razorpay, AI assistant, account deletion, maintenance
├── legal-site/          Privacy policy, terms, partner terms, delete-account page
├── store/               Play Store listing text, icon and feature graphic
├── test/                Unit and widget tests
└── .github/             CI workflow and APK check scripts
```

## Roadmap

- [x] Customer and Partner apps, booking flow, live tracking, Start OTP, ratings
- [x] Razorpay payments with automatic refunds
- [x] Voice notes, AI assistant, chat, SOS, repair bills (v1.1.0)
- [x] Two security audits, all fixes live
- [ ] Push notifications (FCM) for both apps, and crash reporting
- [ ] SMS provider for phone OTP, Razorpay live keys
- [ ] Play Store closed testing, then public launch in Durgapur
- [ ] Phone-number masking for calls before a city-wide launch

## Documentation

| Document | What it covers |
|---|---|
| [PRODUCTION_SETUP.md](PRODUCTION_SETUP.md) | Launch guide: database, functions, mechanics, builds, Play Console, test checklist |
| [SECURITY_AUDIT.md](SECURITY_AUDIT.md) | Security audit results and fixes |
| [store/PLAY_STORE_LISTING.md](store/PLAY_STORE_LISTING.md) | Store listing, data safety answers, permissions |
| [Legal site](https://durgadas-karmakar07.github.io/8SpeedyService/) | Privacy policy, terms, account deletion |

## Author

**Durgadas Karmakar**, founder, B.Tech (IT) student, Bengal College of Engineering & Technology, Durgapur

- GitHub: [durgadas-karmakar07](https://github.com/durgadas-karmakar07)
- LinkedIn: [durgadas-karmakar](https://www.linkedin.com/in/durgadas-karmakar-60ab70429)
- Email: [durgadask96@gmail.com](mailto:durgadask96@gmail.com)
- App support: WhatsApp [+91 96352 97320](https://wa.me/919635297320)
