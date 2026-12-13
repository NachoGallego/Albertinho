# Albertinho — design

Date: 2026-12-13
Status: approved (2026-12-13)

## Intent

Albertinho is a voice "secretary" for a dental clinic. A patient talks to it and it
books new appointments or reschedules/cancels existing ones, the way a human
receptionist would on the phone.

This version is a **demo**: a fictional clinic, fake patients, our own calendar,
and everything running locally on a MacBook (Apple M4, 16 GB). The demo should
convince someone watching that the receptionist really works: they hear the
conversation and see the clinic calendar change on screen as it happens.

## Goals

- Hold a natural spoken conversation in **Spanish** (Spain) through the Mac's
  microphone and speakers.
- Book a new appointment: identify or register the patient, understand the
  treatment type, offer real free slots, confirm, and write it to the calendar.
- Reschedule or cancel an existing appointment for a known patient.
- Show a live web page with the clinic's week calendar plus the live transcript;
  changes appear within ~2 s of being made.
- Run fully local: speech-to-text, the language model, and text-to-speech.
- A **text-chat mode** that drives the exact same assistant logic without audio,
  for fast testing.
- Each of the three model parts (STT, LLM, TTS) sits behind a small interface so
  it can be swapped (e.g. a hosted LLM) without touching the rest.

## Non-goals (v1)

- A real phone number / telephony (Twilio etc.). Option for later; the core must
  not assume a microphone so it can be added.
- A "call" button in the browser (option for later, same reason).
- Real clinic software integration, real patient data, authentication.
- More than one conversation at a time.
- SMS/email reminders, billing, insurance, prices beyond a fixed info list.
- Interrupting Albertinho while it speaks (barge-in).

## Anti-goals (failure even if it "works")

- Telling a patient an appointment is booked/moved when the calendar was not
  actually changed, or inventing availability.
- Double-booking a dentist or booking outside clinic hours.
- Changing an appointment without first reading the details back and getting a
  clear "yes".
- Giving medical advice or diagnoses.
- Pauses so long that the conversation feels broken (target below).

## Constraints

- Hardware: Apple M4, 16 GB RAM. STT, LLM and TTS must fit and run together.
- Language: Spanish (es-ES) for speech in and out and for all dialogue.
- Latency target: from the patient stopping talking to Albertinho starting to
  speak, ~1.5 s typical, never feel stuck (>3 s). Measure and log it per turn.
- Local only; no paid APIs required to run the demo.

## Approaches considered

- **A. Local voice loop on the Mac + live calendar web page — chosen.** Fastest
  to build, fully local, the on-screen calendar makes the demo convincing.
- B. "Call" button in a browser page. More product-like, but browser audio
  streaming adds work and latency. Deferred.
- C. Real phone number via Twilio + tunnel. Most realistic, but costs money and
  adds the most latency on top of local models. Deferred; can sit on top of A.

## Design

### Pieces

1. **Clinic configuration** — `clinic.yaml`: clinic name, address, opening hours
   (default Mon–Fri 9:00–14:00 and 16:00–20:00), dentists (default 2), treatment
   types with durations (default: revisión 30 min, limpieza 45 min, empaste
   60 min, urgencia/dolor 30 min, primera visita 45 min), and a short info list
   (address, parking, prices of basic treatments) Albertinho may quote.
2. **Calendar store** — SQLite. Patients (name, phone), dentists, appointments
   (patient, dentist, treatment, start, end, status), plus a call log. Seeded with
   ~15 fake patients and a realistically busy schedule for the current and next
   two weeks. A reset command restores the seed.
3. **Scheduling logic** — plain, tested Python that is the only thing allowed to
   change the calendar. It enforces hours, durations, no overlaps per dentist,
   no booking in the past. Exposed to the model as tools:
   - `find_patient(name?, phone?)`
   - `register_patient(name, phone)`
   - `find_free_slots(treatment, from_date, to_date, part_of_day?, dentist?)` →
     a few concrete options, not a full dump
   - `book_appointment(patient_id, treatment, start, dentist_id)`
   - `list_appointments(patient_id)` (upcoming only)
   - `reschedule_appointment(appointment_id, new_start, dentist_id?)`
   - `cancel_appointment(appointment_id)`
   - `request_callback(name, phone, reason)` — for anything Albertinho can't
     handle (medical questions, complaints, unclear cases)
   Every tool returns success/failure the model must report truthfully.
4. **Conversation agent** — an LLM with a Spanish system prompt built from
   `clinic.yaml` and today's date, using the tools above. Rules: identify the
   patient by name + phone (no caller ID in the demo); read back date, time,
   treatment and dentist before any change and wait for "yes"; short spoken-style
   sentences; say dates the way people say them ("el jueves 17 a las diez y
   media"); for urgent pain offer the earliest urgencia slot; for emergencies
   (heavy bleeding, swelling affecting breathing) tell them to call 112; no
   medical advice → offer a callback.
5. **Voice loop** — microphone → voice-activity detection to know when the
   patient finished → speech-to-text → agent → text-to-speech → speakers. Albertinho
   greets first ("Clínica Dental …, le atiende Albertinho, ¿en qué puedo
   ayudarle?").
6. **Live dashboard** — a small local web server and one page: week view per
   dentist, appointments coloured by treatment, the changed one highlighted, and
   the live transcript beside it. Updates pushed or polled every ~1 s.
7. **Text mode** — `albertinho chat` in the terminal, same agent and tools.

### Default technology (builder may swap within the constraints)

- Python 3.11+, managed with `uv`.
- STT: Whisper via `mlx-whisper` (Apple Silicon) or `faster-whisper`, Spanish,
  smallest model that is accurate enough on test phrases.
- LLM: Ollama, a ~7–8B instruct model with reliable tool calling (start with
  Qwen 2.5/3 7–8B; compare 1–2 alternatives on the test conversations).
- TTS: Piper with a Spanish (es_ES) voice; Kokoro as alternative if Piper sounds
  too robotic.
- VAD: Silero VAD.
- Web: FastAPI + a single static HTML/JS page (no frontend build step).

### How we'll know it works

- Unit tests for the scheduling logic (overlaps, hours, durations, reschedule,
  cancel, past dates).
- A set of scripted Spanish conversations run through text mode, checking the
  final calendar state: new patient books a cleaning; known patient moves an
  appointment to "next Thursday afternoon"; patient cancels; patient asks for a
  full day; patient in pain; patient asks a medical question; patient changes
  their mind mid-booking. These double as the way to compare LLMs.
- Per-turn latency logged in voice mode; a manual end-to-end demo run.

## Calls made in writing this up (not discussed — check these)

- Fictional clinic name "Clínica Dental Sonrisa" (Madrid), editable in `clinic.yaml`.
- If the patient has no dentist preference: their usual dentist first, else any.
- Phone numbers are read back digit-by-digit to confirm (speech-to-text on digits
  is error-prone).
- "Today" is the real current date; seed data is generated relative to it.
- The dashboard is read-only; all changes go through Albertinho.

## Left to the builder

- Exact model sizes/variants after measuring speed and accuracy on the M4.
- Database schema details, project layout, dashboard visual design.
- Exact Spanish wording of prompts and greetings (within the rules above).
