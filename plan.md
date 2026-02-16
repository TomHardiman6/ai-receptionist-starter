# AI Receptionist — Build Plan

## Context
Build a demo back-end for an AI receptionist powered by Vapi. This is a showcase/demo project that will be moulded to different niches for demo videos — not going to production immediately, but built production-ready. Vapi handles voice, transcription, LLM conversation, and TTS. Our server receives webhooks from Vapi and executes actions.

## Tech Stack
- **Back-end**: Python + FastAPI
- **Calendar**: Google Calendar API (OAuth 2.0 — browser-based login on first run, auto-refreshes after that)
- **SMS**: Twilio
- **Database**: Supabase (hosted PostgreSQL with web UI)
- **Dashboard**: Next.js 16 + React 19, styled with shadcn/ui (new-york style, neutral base) + Tailwind CSS v4
- **Hosting**: Railway (two services: back-end + dashboard)

## Windows-Specific Notes
- `strftime("%-I")` crashes on Windows — use manual time formatting helpers instead
- Windows console uses cp1252 — NO emojis/Unicode in `print()`. Use ASCII tags: `[OK]`, `[ERROR]`, `[WARN]`
- `tzdata>=2024.1` required — Windows lacks built-in timezone data
- Pin `supabase>=2.4.0,<2.5.0` (2.5+ needs C++ build tools)
- Pin `httpx>=0.28.0` (gotrue uses `proxy` kwarg added in 0.28)

## Business Config
- **Call availability**: 24/7 — the AI always answers
- **Booking hours**: 9 AM – 5 PM, Monday–Friday (configurable in `business_config.json`)
- **Timezone**: Europe/London | **Slot duration**: 30 minutes
- **Demo niche**: Dental practice (Riverside Dental Care)

## Project Structure
```
ai-receptionist/
├── server/                            # Python FastAPI back-end
│   ├── .env / .env.example
│   ├── requirements.txt               # Pinned deps (see Windows notes)
│   ├── supabase_schema.sql            # SQL to create tables + indexes
│   ├── credentials.json / token.json  # Google OAuth (gitignored)
│   ├── vapi_assistant_config.json     # Reference: full Vapi assistant config
│   ├── Procfile / railway.toml        # Railway deployment
│   ├── app/
│   │   ├── main.py                    # FastAPI app: lifespan, CORS, /health
│   │   ├── config.py                  # pydantic BaseSettings from .env
│   │   ├── database.py                # Supabase client (shared instance)
│   │   ├── schemas.py                 # Pydantic models for DB, API, Vapi
│   │   ├── business_config.json       # Per-niche config: FAQs, services, hours
│   │   ├── routers/
│   │   │   ├── webhook.py             # POST /webhook/vapi — all Vapi events
│   │   │   └── api.py                 # GET /api/* — dashboard JSON endpoints
│   │   └── services/
│   │       ├── calendar_service.py    # Google Calendar OAuth + FreeBusy + CRUD
│   │       ├── sms_service.py         # Twilio SMS confirmations
│   │       └── call_service.py        # Save end-of-call reports to Supabase
│
├── dashboard/                         # Next.js front-end
│   ├── .env.local                     # NEXT_PUBLIC_API_URL
│   ├── Procfile / railway.toml        # Railway deployment
│   ├── app/
│   │   ├── globals.css                # Tailwind v4 + teal-600 primary (oklch)
│   │   ├── layout.tsx                 # Root layout: sidebar + main
│   │   ├── page.tsx                   # Home: stat cards + recent calls
│   │   ├── calls/page.tsx             # Call list: search, filter, paginated
│   │   ├── calls/[id]/page.tsx        # Call detail: transcript, linked records
│   │   ├── messages/page.tsx          # Messages: urgency filter, paginated
│   │   └── appointments/page.tsx      # Appointments: status filter, paginated
│   ├── components/
│   │   ├── sidebar.tsx                # Nav sidebar with active state
│   │   ├── stat-card.tsx, call-card.tsx, transcript.tsx
│   │   ├── outcome-badge.tsx, urgency-badge.tsx
│   │   └── ui/                        # shadcn auto-generated components
│   └── lib/
│       ├── types.ts, api.ts, formatters.ts, use-polling.ts, utils.ts
```

---

## Phase 1: Project Foundation
**Goal**: Running FastAPI server with config and health check.

### 1.1 — Create project skeleton
Create `server/` directory with `app/`, `app/routers/`, `app/services/` subdirectories and `__init__.py` files. Create `requirements.txt` with pinned dependencies (FastAPI, uvicorn, supabase <2.5, pydantic-settings, google-api-python-client, google-auth, google-auth-oauthlib, twilio, tzdata, python-dotenv, httpx >=0.28).

### 1.2 — Build config.py and .env.example
`config.py`: pydantic `BaseSettings` loading from `.env`. Fields for Supabase (url, key), Google Calendar (calendar_id, credentials_file, token_file), Twilio (sid, token, phone), Vapi (api_key), environment. Create `.env.example` with placeholder values.

### 1.3 — Build main.py
FastAPI app with: logging setup (DEBUG in dev, INFO in prod), async lifespan that verifies Supabase connection on startup, CORS middleware (allow all in dev), webhook + api router registration, `GET /health` endpoint.

### 1.4 — Create .gitignore and initialize git
Cover Python, secrets (.env, credentials.json, token.json), IDE, OS, Node/Next.js files.

---

## Phase 2: Database Setup (Supabase)
**Goal**: Supabase tables created, Python client connected, Pydantic schemas defined.

### 2.1 — Build database.py
Single shared Supabase client using `create_client()` with settings from config.

### 2.2 — Create Supabase tables
Create `supabase_schema.sql` with three tables:

- **`call_logs`**: vapi_call_id (unique), caller_phone, caller_name, started_at, ended_at, duration_seconds (integer), summary, transcript (JSONB), outcome (default 'inquiry')
- **`appointments`**: google_event_id (unique), caller_phone, caller_name, start_time, end_time, status (default 'booked'), call_log_id FK
- **`messages`**: caller_phone, caller_name, message_text, urgency (default 'normal'), call_log_id FK

Add indexes on phone, created_at, status, start_time columns.

### 2.3 — Create Pydantic schemas
`schemas.py` with: Create/Read model pairs for each table, `StatsResponse` (4 int fields), `PaginatedResponse` (generic), `VapiMessage` and `VapiWebhookRequest` (with `extra = "allow"` to accept unknown fields).

### 2.4 — Verify connection
Start server with `uvicorn app.main:app`, confirm Supabase connection logs success.

---

## Phase 3: Vapi Webhook Handler
**Goal**: Receive Vapi events, dispatch function calls, store call reports.

### 3.1 — Build webhook.py
Router with `POST /webhook/vapi`. Parse raw JSON (not Pydantic param — handles unexpected formats). Extract `message` (Vapi wraps events in `"message"` key, with fallback for unwrapped). Dispatch by `message.type`: tool-calls, function-call, end-of-call-report, status-update. Load `business_config.json` at module load.

### 3.2 — Implement tool-calls dispatcher
`handle_tool_calls`: Iterate `toolCallList`, extract id/name/params. **Support two formats**: flat (`name`/`parameters`) and nested OpenAI-style (`function.name`/`function.arguments`). Parse JSON string arguments if needed. Route to 7 handler functions via dispatch table. **Critical**: Replace all `\n` in results with `. ` — Vapi can't parse multi-line strings. Return `{"results": [{"toolCallId": "...", "result": "..."}]}`, always HTTP 200.

Also implement `handle_function_call` for legacy single-call format.

Helper `get_caller_phone(message)`: Check 3 paths — `call.customer.number`, `call.customer.phoneNumber`, `customer.number`. Returns `""` for web calls.

### 3.3 — Implement end-of-call-report handler
Fires after every call. **Important**: `startedAt`, `endedAt`, `durationSeconds`, `summary` are at TOP LEVEL of message, NOT inside `call`. `durationSeconds` is a float — round to int.

**Caller name extraction** — 4-tier cascade:
1. `call.customer.name` (real phone calls only)
2. Regex on AI summary (patterns like "Tom Smith called to...")
3. Scan `artifact.messages` for `toolCalls` entries, extract name from function arguments
4. Query Supabase appointments by phone number as fallback

**Transcript extraction**: Check `artifact.messages` first (structured), fall back to `artifact.transcript` (plain text).

Save via `call_service.save_call_report()`.

### 3.4 — Implement status-update handler
Log the status change (scheduled, queued, ringing, in-progress, forwarding, ended). Return `{"status": "ok"}`.

### 3.5 — Build call_service.py
`save_call_report()`: Build row dict with only non-empty fields, insert into `call_logs`. Return inserted row or `{}` on failure.

---

## Phase 4: Google Calendar & Twilio Integration
**Goal**: Working appointment management and SMS confirmations.

### 4.1 — Build calendar_service.py
Google Calendar service using **OAuth 2.0**. Constants: timezone Europe/London, booking hours 9–5, 30-min slots.

OAuth flow: Check `token.json` -> if expired, auto-refresh -> if no token, run `InstalledAppFlow` (opens browser for Google login) -> save token -> build Calendar API service.

### 4.2 — Implement checkAvailability
Parse date with `_parse_date()` (handles: "today", "tomorrow", day names, "next tuesday", ISO dates, common formats). If checking today, skip past slots. Call Google FreeBusy API, generate 30-min slots, remove busy ones. Return formatted available times.

**Date parsing gotcha**: If LLM sends a past-year ISO date, correct to current/next year.

### 4.3 — Implement bookAppointment
Parse date + time. **Duplicate booking guard**: Check if caller already has an upcoming appointment — warn if so. Validate within booking hours and not in past. Create Google Calendar event, save to Supabase appointments table. Return confirmation message.

### 4.4 — Implement reschedule and cancel
**Reschedule**: Find caller's upcoming appointments by phone. If multiple, match by original date/time or ask caller to specify. Patch Google Calendar event, update Supabase (status -> "rescheduled").

**Cancel**: Same lookup logic. Delete from Google Calendar, update Supabase (status -> "cancelled", soft delete).

Helpers: `_find_matching_appointment()`, `_format_appointment_list()`.

### 4.5 — Build sms_service.py
Twilio client with graceful init (if credentials missing, set to None + log warning). Core `send_sms()` that never raises. Three convenience functions: `send_booking_confirmation`, `send_reschedule_confirmation`, `send_cancellation_confirmation`.

### 4.6 — Wire SMS into appointment handlers
Each appointment handler calls the corresponding SMS function after success. SMS is non-blocking — failed texts never break bookings. Skip silently if no phone number (web calls).

---

## Phase 5: Extra Receptionist Features
**Goal**: FAQ handling, message-taking, caller recognition.

### 5.1 — Create business_config.json and implement getBusinessInfo
JSON config file with: business details (name, address, phone, email, website), booking hours per day, services with pricing, FAQs (hours, location, parking, cancellation, insurance, emergency, payment, new patients, covid), about text.

Handler: Multi-level lookup — direct FAQ match by topic, keyword mapping (services/pricing/hours/contact), partial match via substring, fallback to about text.

### 5.2 — Implement takeMessage
Extract phone, name, message, urgency (validated: normal/urgent/low). Insert into `messages` table. Different confirmation wording for urgent messages. Never expose internal errors to caller.

### 5.3 — Implement lookupCaller
Query appointments by phone (limit 10, ordered by start_time). Split into upcoming vs past. Get name from most recent appointment. Return formatted summary with appointment history. Handle no-phone and new-caller cases.

---

## Phase 5.5: Vapi Integration & Live Test
**Goal**: Connect to Vapi, expose server publicly, test a real voice call with all 7 tools.

### 5.5.1 — Expose local server via ngrok
Run `ngrok http 8000`. Note the HTTPS URL (changes on every restart of free tier).

### 5.5.2 — Create Vapi assistant
Create `vapi_assistant_config.json` as reference. Configure in Vapi dashboard:

- **Model**: OpenAI gpt-4o, temperature 0.7
- **System prompt**: AI name "Emma", dynamic date via Liquid template (`{{ "now" | date: "%B %d, %Y, %I:%M %p", "Europe/London" }}`), personality guidelines, capability list, rules (always lookupCaller first, always checkAvailability before booking, only offer 3 slots at a time)
- **7 tools**: lookupCaller, checkAvailability, bookAppointment, rescheduleAppointment, cancelAppointment, getBusinessInfo, takeMessage — all pointing to `{ngrok_url}/webhook/vapi`
- **Voice**: Warm, professional female (ElevenLabs or PlayHT)
- **Vapi dashboard locations**: Server URL in Advanced > Server Settings, Summary prompt in Analysis > Summary, Tool URLs per-tool

### 5.5.3 — Test and debug
Test via Vapi web dashboard: full book/reschedule/cancel flow, FAQs, message-taking, caller recognition. Verify call_logs populate in Supabase.

**Known issues** (fix during testing):
- Tool calls use nested `function.name`/`function.arguments` (OpenAI-style)
- Arguments may arrive as JSON string
- Tool results must be single-line (no `\n`)
- `durationSeconds` is float, round to int
- Top-level fields in end-of-call-report (not inside `call`)
- Web calls have no phone/name
- `analysis.summary` needs summary prompt configured in Vapi
- **ngrok URL changes on restart** — must update ALL 7 tool URLs + assistant Server URL

---

## Phase 6: Dashboard API Endpoints
**Goal**: JSON API endpoints for the Next.js dashboard.

### 6.1 — Build api.py
Router with prefix `/api`. Uses UK timezone for "today" calculations.

- **`GET /api/stats`**: Counts for calls today, calls this week, active appointments (booked + rescheduled), total messages. Each query uses `count="exact"`, wrapped in try/except.
- **`GET /api/calls`**: Paginated, with optional search (ilike on name/phone) and outcome filter. Ordered by created_at DESC.
- **`GET /api/calls/{call_id}`**: Single call with linked appointments and messages. 404 if not found.
- **`GET /api/messages`**: Paginated with optional urgency filter.
- **`GET /api/appointments`**: Paginated with optional status filter. Ordered by start_time DESC.

### 6.2 — Register API router
Already included in `main.py` from Phase 1. Verify all 5 endpoints with curl.

---

## Phase 7: Dashboard Front-end
**Goal**: Clean, professional Next.js dashboard for demo videos.

Design: minimal, modern, whitespace-heavy. shadcn/ui + Tailwind v4. Teal-600 primary accent.

### 7.1 — Scaffold + Shared Utilities
Scaffold with `create-next-app` (TypeScript, Tailwind, App Router), init shadcn (new-york style, neutral base), add components (card, badge, input, separator, scroll-area, skeleton, button), install lucide-react.

Create `.env.local` with `NEXT_PUBLIC_API_URL`. Override primary color to teal-600 in `globals.css` using oklch CSS variables.

Shared utilities:
- **`types.ts`**: Interfaces matching API shapes. `TranscriptTurn` has both `message` and `content` fields (Vapi uses "message", fallback to "content").
- **`api.ts`**: Fetch wrapper with typed endpoint functions.
- **`formatters.ts`**: Display helpers for date/time/duration/phone. Handle null gracefully.
- **`use-polling.ts`**: Custom hook — 10-second auto-refresh, stores fetchFn in ref, exposes manual `refresh()`.

### 7.2 — Root Layout + Sidebar
Layout: Geist font, flex row with sidebar + main content area. Sidebar: 4 nav items (Home, Calls, Messages, Appointments) with lucide icons, active state with teal highlight, business name branding at top.

### 7.3 — Home/Overview Page
Fetches stats + 5 recent calls in parallel. Auto-refreshes via usePolling. 4 stat cards in responsive grid, recent calls as clickable cards, loading skeletons, empty/error states.

### 7.4 — Call List Page
Search with 300ms debounce, outcome filter buttons, paginated call cards (20/page), Previous/Next pagination. Auto-refresh.

### 7.5 — Call Detail Page
Single call view: header with caller info + outcome badge, summary card, chat-style transcript viewer (gray AI bubbles / teal caller bubbles, filters out system role), linked appointments and messages cards. Fetches once on mount (no auto-refresh).

### 7.6 — Messages Page
Urgency filter buttons, message cards with full text, paginated. Auto-refresh.

### 7.7 — Appointments Page
Status filter buttons, appointment cards with datetime range + caller info + status badge + link to related call. Paginated. Auto-refresh.

---

## Phase 8: Deploy-Ready Polish
**Goal**: Railway deployment config and production logging.

### 8.1 — Create deployment config
Server: `Procfile` (uvicorn on $PORT) + `railway.toml` (nixpacks, healthcheck on /health).
Dashboard: `Procfile` (npm start on $PORT) + `railway.toml` (nixpacks, npm run build, healthcheck on /).

### 8.2 — Migrate logging
Replace all `print()` with Python `logging` module. Each module gets its own logger. Root config in main.py.

---

## Key Design Decisions
- **Single webhook endpoint** — Vapi sends all events to `/webhook/vapi`, dispatch by `message.type`
- **Google OAuth 2.0** over service account — easier setup for demos, browser-based login
- **Supabase** — hosted PostgreSQL with web dashboard, no local DB setup
- **Separate Next.js dashboard** — communicates via JSON API, two Railway services
- **Tailwind CSS v4** — config via CSS variables in `globals.css`, no `tailwind.config.ts`
- **shadcn new-york style** — with teal-600 oklch primary override
- **`business_config.json`** — re-skin for different niches by swapping this file
- **24/7 calls, bounded bookings** — AI always answers, but slots only within booking hours
- **Caller recognition via phone number** — lookup in Supabase by phone, no appointment ID needed
- **Vapi Liquid template for date** — system prompt always knows today's real date
- **Duplicate booking guard** — prevents accidental double-bookings
- **Multi-source name extraction** — 4-tier cascade in end-of-call-report
- **Newline stripping** — all tool results have `\n` replaced before returning to Vapi
- **Demo-first** — no automated tests, no API auth (add for production)

## Verification
1. **Phase 1**: Server starts, `/health` returns OK
2. **Phase 2**: Tables visible in Supabase, startup logs connection success
3. **Phase 3**: Test POST to `/webhook/vapi` with sample payloads
4. **Phase 4**: Calendar functions work with real Google Calendar, Twilio sends SMS
5. **Phase 5**: FAQ, message-taking, caller lookup via simulated webhooks
6. **Phase 5.5**: Real Vapi test call — all 7 tools working, call_logs populating
7. **Phase 6**: All `/api/*` endpoints return correct JSON
8. **Phase 7**: Dashboard renders at localhost:3000 with live data, `npm run build` succeeds
9. **Phase 8**: Deployment configs in place, logging migrated

---

## Production Notes
Features deferred from the demo build — add when deploying for a real client:

- Error handling hardening (granular try/except around all external API calls)
- Railway deployment (set env vars, test end-to-end)
- SMS verification (needs real phone call, web calls skip SMS)
- Call transfer (Vapi `transferPlan` — hand off to real person)
- Appointment reminder SMS (background scheduled task)
- Voicemail / after-hours routing
- Multi-calendar support (per service type or staff member)
- Email notifications (per-call or daily digest)
- Webhook authentication (verify requests are from Vapi)
- Weekly analytics dashboard (charts, outcome breakdown)
- API authentication (JWT or API key)
- `call_log_id` FK linking (wire up during tool calls so call detail shows linked records)
