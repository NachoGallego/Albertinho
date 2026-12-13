# Technical decisions

A running log of the technical decisions behind Albertinho and why they were made.
Newest at the bottom. When a decision changes, don't delete it: mark it
**Superseded by D-NNN** and add a new entry.

Each entry: **Decision** · **Why** · **Alternatives considered** · **Status**.

---

## D-001 — Scope: voice receptionist for a dental clinic (2026-12-13)

- **Decision:** Albertinho is a virtual receptionist for a dental clinic that books,
  reschedules and cancels appointments by talking with patients.
- **Why:** A concrete, common local-business use case where most incoming contacts
  are routine scheduling requests that an assistant can fully resolve.
- **Alternatives:** A general Gmail assistant for any local business (~100 emails/day,
  configurable per business) — dropped in favour of the more concrete dental use case.
- **Status:** Accepted.

## D-002 — It's a demo: fictional clinic, fake data, our own calendar (2026-12-13)

- **Decision:** Build a demo for a fictional clinic ("Clínica Dental Sonrisa",
  Madrid) with seeded fake patients and a calendar we control.
- **Why:** No specific dentist yet; avoids real patient data (GDPR special category)
  and integrating with any particular practice-management software.
- **Alternatives:** Integrate with a real clinic's system or Google Calendar —
  deferred until there's a real customer.
- **Status:** Accepted.

## D-003 — Run all models locally (2026-12-13)

- **Decision:** Speech-to-text, the language model and text-to-speech all run on
  the developer's Mac (Apple M4, 16 GB). No paid APIs needed to run the demo.
- **Why:** Patient conversations never leave the machine (privacy), no per-minute
  cost, and the hardware can run all three together.
- **Trade-offs accepted:** Higher latency and less reliable tool use than large
  hosted models; weaker Spanish voices.
- **Mitigation:** STT, LLM and TTS each sit behind a small interface so any one
  (most likely the LLM) can be swapped for a hosted model if local quality is not
  good enough. See D-009.
- **Status:** Accepted.

## D-004 — Interaction: local mic/speakers + live calendar web page (2026-12-13)

- **Decision:** Talk to Albertinho through the Mac's microphone and speakers; a local
  web page shows the clinic's week calendar and live transcript updating as it talks.
- **Why:** Fastest to build, fully local, and watching the calendar change makes the
  demo convincing.
- **Alternatives:** (B) "Call" button in the browser — more product-like but browser
  audio streaming adds work and latency. (C) Real phone number via Twilio — most
  realistic but costs money and adds the most latency. Both deferred; the core must
  not assume a microphone so they can be added later.
- **Status:** Accepted.

## D-005 — Language: Spanish (es-ES) (2026-12-13)

- **Decision:** All speech in/out and dialogue in Spanish (Spain).
- **Why:** Target is a Spanish dental clinic.
- **Status:** Accepted (default; not explicitly confirmed).

## D-006 — Only tested code may change the calendar (2026-12-13)

- **Decision:** The LLM never writes to the database. It calls a fixed set of tools
  (`find_patient`, `register_patient`, `find_free_slots`, `book_appointment`,
  `list_appointments`, `reschedule_appointment`, `cancel_appointment`,
  `request_callback`) backed by plain Python scheduling logic that enforces opening
  hours, treatment durations, no overlaps per dentist and no past bookings.
- **Why:** Small local models make mistakes; double-booking or confirming a booking
  that doesn't exist is the worst possible failure. Validation in code makes that
  impossible regardless of what the model says, and is unit-testable.
- **Status:** Accepted.

## D-007 — Confirm before every change (2026-12-13)

- **Decision:** Albertinho reads back treatment, dentist, date and time and waits for
  a clear "yes" before booking, moving or cancelling; it reports tool results
  truthfully. Phone numbers are read back digit by digit.
- **Why:** Speech recognition errors on dates and digits are common; a wrong change
  is worse than a slightly longer call.
- **Status:** Accepted.

## D-008 — Out-of-scope requests become a callback (2026-12-13)

- **Decision:** Medical questions, complaints and unclear cases are logged via
  `request_callback`. Emergencies → tell the patient to call 112. Urgent pain → offer
  the earliest "urgencia" slot. No medical advice, ever.
- **Why:** A receptionist must not diagnose; safety and liability.
- **Status:** Accepted.

## D-009 — Default stack (2026-12-13)

| Part | Choice | Why |
|---|---|---|
| Language | Python 3.11+, `uv` | Best ecosystem for local speech/ML; `uv` is fast and reproducible |
| Speech-to-text | Whisper (`mlx-whisper`, fallback `faster-whisper`) | Strong Spanish accuracy; MLX is fast on Apple Silicon |
| Turn detection | Silero VAD | Small, accurate, runs on CPU |
| LLM | Ollama + ~7–8B instruct model with tool calling (start: Qwen) | Fits in 16 GB alongside STT/TTS; Qwen has good tool calling and Spanish |
| Text-to-speech | Piper (es_ES voice), Kokoro as alternative | Fast, local; Kokoro if Piper sounds too robotic |
| Calendar store | SQLite | Zero setup, enough for one clinic, easy to reset |
| Dashboard | FastAPI + one static HTML/JS page | No frontend build step |

- **Status:** Accepted as defaults; exact model sizes to be chosen by measurement
  (latency target ~1.5 s end-of-speech → start-of-reply, never > 3 s).

## D-010 — Text-chat mode and scripted conversations as the test harness (2026-12-13)

- **Decision:** A terminal chat mode drives the same agent and tools without audio.
  A set of scripted Spanish conversations runs through it and checks the final
  calendar state; the same set is used to compare LLMs.
- **Why:** Testing through audio is slow and flaky; separating logic from voice
  makes the core testable and makes model choice evidence-based.
- **Status:** Accepted.

## D-011 — v1 non-goals (2026-12-13)

- **Decision:** Not in v1: real telephony, browser call button, real clinic data or
  integrations, auth, concurrent calls, reminders (SMS/email), billing/insurance,
  barge-in (interrupting Albertinho while it speaks).
- **Why:** Keep the demo small and finishable; each can be added on top later.
- **Status:** Accepted.

## D-012 — Small defaults (2026-12-13)

- 2 dentists; open Mon–Fri 9:00–14:00 and 16:00–20:00; treatments: revisión 30 min,
  limpieza 45 min, empaste 60 min, urgencia 30 min, primera visita 45 min — all in
  `clinic.yaml`.
- Patients identified by name + phone (no caller ID in the demo).
- No dentist preference → patient's usual dentist first, else any.
- "Today" is the real date; seed data generated relative to it.
- Dashboard is read-only; all changes go through Albertinho.
- **Why:** Realistic for a small Spanish clinic; all editable in config.
- **Status:** Accepted (calls made while writing the design; open to change).
