# GoSafe

**Go easy, arrive safe.** GoSafe listens during a GoRide or GoCar trip, spots harassment or a threat right on the phone, and brings in Gojek's safety team without the passenger pressing anything.

![GoSafe on the phone and on the safety team's dashboard](docs/images/gosafe-overview.jpg)

GoTo Hackathon 2026 · Team *We are just interns*: Rahardi Salim, Nur Adi Kusuma, Fadhil Muhammad, Akmal Ramadhan

## What is GoSafe?

Every safety button in a ride-hailing app waits for the passenger to press it, and in the worst minutes she can't. GoSafe is a safety layer for riders, drivers and Gojek's safety team. It replaces "report it afterwards, from memory" with help during the ride and evidence of what was said.

## Key features

- **AI that runs on the phone:** it understands Indonesian speech offline, and nothing is sent to a server to be judged ([how](#the-core-edge-ai-on-the-phone)).
- **Help without a tap:** harassment or a threat alerts the safety team at once; no answer in 60 s and the ride goes Live.
- **A kind nudge first:** uncomfortable questions get a gentle check on the phone, and nothing is sent.
- **Hands-free SOS:** a secret safe phrase or a shout for help raises an SOS; with no signal, SOS offers 112.
- **Evidence for both sides:** the agent hears the flagged moment, so riders are believed and innocent drivers cleared.
- **Private by default:** a normal ride never leaves the phone, and is encrypted and deleted after 7 days.

## What it looks like

Every screen, numbered in the order a ride goes: the rider's phone on top, the safety team's dashboard below.

![GoSafe feature map: five phone screens and the dashboard case page, numbered 1 to 10](docs/images/gosafe-feature-map.jpg)

## Installation

Needs Java 21, Node.js 20+, Firebase CLI and uv ([Prerequisites](#prerequisites)).

```bash
git clone git@source.golabs.io:hackathon-2026/we-are-just-interns/gosafe.git
cd gosafe
npm ci --prefix dashboard && uv sync --directory backend
scripts/demo.sh
```

You should see:

```
GoSafe is running on this laptop (192.168.x.x).
  Dashboard:  http://localhost:3000   (agent login: agent1@gosafe.test, password = SEED_PASSWORD in backend/.env.example)
  Backend:    http://192.168.x.x:8000/health
  Phone app:  cd mobile && flutter run --dart-define=EMULATOR_HOST=... --dart-define=API_URL=...
```

Open http://localhost:3000 and sign in as the agent. Ctrl+C stops everything. To run the phone app, plug in an Android phone (or start an emulator) and run the `flutter run` line it printed.

## The core: edge AI on the phone

Other apps record and wait for a report, or listen only for screams. GoSafe **understands what is said**, in Indonesian, **on the phone itself**:

```
microphone
  → voice detection          Silero, 0.9 MB
  → speech to text           Whisper, Indonesian, 82 MB
  → harassment classifier    IndoBERT-lite, 35 MB
  → rules, last 15 seconds   nudge · alert the safety team · go Live
```

| Why on the phone | What it means |
|---|---|
| **Private** | No audio goes to a server to be judged. A normal ride never leaves the phone. |
| **Works offline** | Danger is detected with no signal, in a tunnel or on a back road. |
| **Free per ride** | No GPU server per trip, which matters under the 8% platform fee cap. |
| **Fast** | 23.7 s of speech transcribed and judged in 6.1 s. |
| **Two judges** | Keywords catch exact phrases; the model catches meaning. Either can raise a flag. |
| **A person decides** | The AI only flags. A safety agent listens and makes the call. |

**Tested on Android phones** with recorded ride conversations in Indonesian: **15 of 16** dangerous lines caught, **2 false alarms in 42** normal lines, and **no made-up text** on 264 s of silence and road noise. The models ship inside the app: 174 MB in total, under Google Play's 200 MB limit.

## Usage: one ride, end to end

1. Start everything with `scripts/demo.sh` and open the dashboard.
2. On the phone app, tap **Yes, record** to start a ride.
3. Say something uncomfortable ("Udah punya pacar? Tinggal sendirian?"): the phone shows a kind nudge.
4. Say a threat or harassment: the phone asks **"Are you okay?"** and the case appears **Live** at the top of the dashboard.
5. On the dashboard, open the case, click a flag on the waveform to hear that moment, and record a decision. Rider and driver both get an email.

No phone at hand? The live demo dashboard is at https://we-are-just-interns-be.vercel.app/ (ask the team for an agent login).

## Prerequisites

| Tool | Version | Check | For |
|---|---|---|---|
| Java | 21 | `java -version` | Firebase emulators |
| Node.js | 20+ | `node -v` | Dashboard, Firebase CLI |
| Firebase CLI | latest | `firebase --version` | Emulators (`npm install -g firebase-tools`) |
| uv | latest | `uv --version` | Backend (Python 3.12) |
| Flutter | 3.50+ | `flutter --version` | Phone app only, with the Android SDK |

On macOS: `brew install openjdk@21 node uv`, then put `/opt/homebrew/opt/openjdk@21/bin` on your `PATH`.

## How it works

```
Rider & driver phones (Flutter, Android)
  mic → voice detection (Silero) → speech to text (Whisper, Indonesian) → classifier (IndoBERT-lite) → rules
  normal ride: stays on the phone, AES-256-GCM, deleted after 7 days
        │  only a flag + audio, after a serious flag, a report or an SOS
        ▼
FastAPI backend ── Firestore (cases, read live) ── Cloudflare R2 (audio, 10-minute signed links)
        │                    │
        │                    └── Safety team dashboard (Next.js): queue, evidence, AI review, decision
        └── Sahabat-AI review (advises only) · outcome emails
```

| In the car | What GoSafe does |
|---|---|
| Normal talk | Nothing leaves the phone. |
| Uncomfortable questions | A kind nudge: "I'm fine" or "Report". |
| Harassment or a threat | Safety team alerted; "Are you okay?"; Live at 60 s, alarm at 120 s. |
| Can't touch the phone | Safe phrase or a shout for help raises an SOS. |

**Security:** both sides consent (rider says yes, driver turns on Safe Ride), no location data, each audio piece is encrypted with an Android Keystore key, audio opens only through 10-minute links, every playback is logged, and only the API can write data.

## Configuration

Local runs need no secrets: `scripts/demo.sh` uses the Firebase emulators and `backend/.env.example`. For a real deployment, set these.

| Setting | Where | Default | What it changes |
|---|---|---|---|
| `API_URL` | phone app (`--dart-define`) | emulator backend | Backend the app talks to |
| `USE_EMULATORS` | phone app | `true` | Use the local Firebase emulators or a real project |
| `FIREBASE_API_KEY`, `FIREBASE_PROJECT_ID`, `FIREBASE_APP_ID`, `FIREBASE_SENDER_ID` | phone app | `demo-gosafe` | Real Firebase project |
| `DEMO_SCRIPT` | phone app | empty | Play a scripted conversation instead of the microphone |
| `GCP_PROJECT` | backend | `demo-gosafe` | Firebase project the backend writes to |
| `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET` | backend | empty (Firebase Storage) | Store ride audio in Cloudflare R2 |
| `LLM_BASE_URL`, `LLM_API_KEY` | backend | empty (rule-based review) | Model for the AI review |
| `RESEND_API_KEY`, `RESEND_FROM` | backend | empty (no email) | Outcome emails |
| `ENABLE_DEV_ROUTES` | backend | `true` locally | Demo-only routes; set `false` in production |
| `NEXT_PUBLIC_FIREBASE_*`, `NEXT_PUBLIC_API_URL` | dashboard | emulators | Firebase project and backend for the dashboard |

Full list and where each secret comes from: [LOCAL_SETUP.md](LOCAL_SETUP.md).

## Repository

| Folder | What it is |
|---|---|
| [`mobile/`](mobile/README.md) | Flutter app for riders and drivers, with the on-phone AI models in `assets/models/` |
| [`backend/`](backend/CLAUDE.md) | FastAPI service: incidents, recordings, AI review, emails |
| [`dashboard/`](dashboard/CLAUDE.md) | Next.js dashboard for Gojek's safety team |
| [`stt/`](stt/README.md) | Speech-to-text pipeline, evaluation and classifier training |
| [`contracts/`](contracts/ARCHITECTURE.md) | Architecture, API contract, Firestore schema, design tokens |
| `firebase/` | Firestore rules and indexes |
| `scripts/` | `demo.sh`: everything on one laptop |

## Examples

Run the phone app with a scripted conversation, no speaking needed:

```bash
cd mobile && flutter run --dart-define=DEMO_SCRIPT=demo --dart-define=API_URL=http://10.0.2.2:8000
```

Try the secret safe phrase, a silent SOS that goes Live at once:

```bash
cd mobile && flutter run --dart-define=DEMO_SCRIPT=safe_phrase --dart-define=API_URL=http://10.0.2.2:8000
```

Build a release APK for the deployed backend: Actions → **mobile** → Run workflow, then download it from the run's artifacts.

## Troubleshooting

| You see | Fix |
|---|---|
| `No network IP found` from `demo.sh` | Join Wi-Fi or a hotspot, or run `IP=192.168.1.10 scripts/demo.sh`. |
| The Android emulator freezes when the ride starts recording | Start it with `-no-audio` (macOS microphone prompt). It records silence, so test speech on a real phone. |
| "Could not load the recording: Failed to fetch" on the dashboard | Add a CORS policy to the R2 bucket allowing `GET`, `HEAD`, `PUT` from the dashboard's address (see [LOCAL_SETUP.md](LOCAL_SETUP.md)). |

## Roadmap

- One-tap police report pack (audio, transcript, flags, audit log) with the victim's consent
- Safe Ride badge in booking, so riders can prefer Safe Ride drivers at night
- Helmet microphone for GoRide, so the safe phrase works on a motorbike
- The same on-phone model for GoSend and GoFood handovers, and GoCorp duty-of-care reports

## Contributing

Run the checks before opening a merge request to `main`:

```bash
(cd backend && uv run pytest -q)
(cd mobile && flutter analyze && flutter test)
(cd dashboard && npm run lint && npm run build)
```

Read [CLAUDE.md](CLAUDE.md) for the architecture rules (clients only read; every write goes through the API).

## License

No open-source license yet: © 2026 the GoSafe team (We are just interns), built for GoTo Hackathon 2026.
