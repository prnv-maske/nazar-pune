# 👁️ Nazar — Pune's live eyes, powered by every commuter

> **Har commuter ek sensor. Har sawal ka live jawab.**

**Build with Gemini: Pune Metro Edition** (GDG Pune, 5 Dec 2026) · Track: **Urban Mobility** (crowd insights, city movement)

> 📌 **Status: Stage 1 (idea).** This repo holds the plan and sketches only. As the event rules require, the prototype will be built on **5 December 2026**, and the live Cloud Run URL will be added here.

---

## The problem

Every day, Pune commuters decide blind:

- Is the metro station crowded **right now**?
- Will I get an auto outside Hinjewadi Phase 1?
- Is Baner Road waterlogged?
- Is the lift at Civil Court working?

Maps show traffic speed, but not what is actually happening on the ground. That gap affects **everyone who steps out**: IT professionals, students, elderly people, delivery riders, auto drivers and people new to the city.

## The solution

Nazar turns every commuter's phone into a city sensor. It has two halves:

| | What the user does | What Gemini does |
|---|---|---|
| **👀 Dekho (Report)** | One tap: send a photo or a 5-second voice note. No forms. | Reads the image or audio and extracts structured data: issue type, crowd level, severity, location, time |
| **🗣️ Poocho (Ask)** | Ask in Marathi, Hindi or English: *"Shivajinagar station pe abhi bheed hai?"* | Reasons over the last 30 minutes of real reports plus Pune Metro station data, then answers with a recommendation: *"Leave 10 minutes later, or board from Civil Court."* |

## How we use Gemini

- **Multimodality:** understands photos (crowds, queues, waterlogging, broken lifts) and voice notes
- **Reasoning + context:** answers are grounded in real, recent reports and metro station data, not guesses
- **Multilingual:** Marathi, Hindi and English in and out
- **Structured output:** every report becomes a clean JSON record that can be aggregated and mapped

## Planned architecture

```mermaid
flowchart LR
    U1[Commuter: photo / voice note] -->|Dekho| A[Nazar web app<br/>Cloud Run]
    A -->|image / audio| G[Gemini<br/>multimodal extraction]
    G -->|structured report| F[(Firestore<br/>live reports)]
    U2[Commuter: question in<br/>Marathi / Hindi / English] -->|Poocho| A
    A -->|question + last 30 min reports<br/>+ metro station data| G2[Gemini<br/>reasoning]
    F --> G2
    G2 -->|answer + recommendation| U2
    F --> M[Live city map]
```

### Planned report schema (sketch)

```json
{
  "type": "crowd | traffic | waterlogging | auto_queue | lift_or_escalator | other",
  "severity": 1,
  "crowd_level": 1,
  "place": "Shivajinagar Metro Station",
  "lat": 0.0,
  "lng": 0.0,
  "summary": "Platform 2 crowded, long queue at ticket counter",
  "language": "mr",
  "reported_at": "ISO timestamp"
}
```

## Privacy by design

- **Photos are never stored.** Only the extracted text data is saved.
- No faces, names or phone numbers in reports.
- Reports expire after a few hours, so the map shows only the present.

## Tech stack (planned)

- **Google AI Studio** for building with Gemini
- **Gemini API** for multimodal extraction, reasoning and multilingual answers
- **Google Cloud Run** for the live public app
- **Firestore** for the shared live report store

## Build plan: 5 Dec 2026

| Time | Goal |
|---|---|
| 9:00–10:30 | Core loop: photo → Gemini extraction → Firestore → list view → text Q&A |
| 10:30–11:00 | **First deploy to Cloud Run** (deploy early, improve after) |
| 11:00–12:15 | Voice questions, Marathi / Hindi answers, live map, "when to leave" advice |
| 12:15–1:15 | Collect real reports at every station on the ride, record demo video, write description |
| 1:15–1:30 | Final submission (before the 2:00 PM deadline) |

## The demo

During the Pune Metro ride, our team submits real reports at every station: coach crowding, platforms and the road outside Metro Bhavan. At judging, a judge asks Nazar a question in Marathi, and it answers from **live data collected on that same ride**.

## Impact and roadmap

- **For commuters:** avoid crowds, long waits and unsafe routes
- **For the city:** Maha Metro and PMC get a real-time, ground-level view of Pune
- **Next:** station CCTV crowd feeds, PMPML bus data, alerts for your daily route, and expansion to other cities

## Links

- 🌐 Live app (Cloud Run): *added on 5 Dec*
- 🎥 Demo video: *added on 5 Dec*

---

Built for **Build with Gemini: Pune Metro Edition** by GDG Pune.
