# 2Care.ai — Real-Time Multilingual Voice AI Agent

A production-grade voice AI agent for clinical appointment booking, supporting English, Hindi, and Tamil with sub-450ms end-to-end latency.


---

# Backend
pip install -r requirements.txt
cp .env.example .env   # Add your API keys
docker-compose up -d   # Starts Redis + PostgreSQL
uvicorn backend.main:app --reload --port 8000

# Frontend
cd frontend
npm install && npm run dev
```

---

## Architecture

```
Patient Voice
     │
     ▼ WebSocket (binary audio frames)
┌────────────────────────────────────────┐
│         FastAPI Backend                 │
│                                         │
│  ┌─────────┐   ┌──────────────────┐   │
│  │Whisper  │──▶│Language Detector │   │
│  │  STT    │   │ (script/romanized│   │
│  │~120ms   │   │  detection)      │   │
│  └─────────┘   └────────┬─────────┘   │
│                          │              │
│                    ┌─────▼──────┐      │
│                    │  LLM Agent │      │
│                    │(GPT-4o-mini│      │
│                    │ ~150ms)    │      │
│                    └─────┬──────┘      │
│                          │ Tool Calls  │
│          ┌───────────────┼──────────┐  │
│          ▼               ▼          ▼  │
│  ┌──────────┐  ┌──────────┐  ┌────────┐│
│  │ Check    │  │  Book    │  │Cancel/ ││
│  │Avail.    │  │ Appt.    │  │Reschedule││
│  └────┬─────┘  └────┬─────┘  └───┬───┘│
│       └─────────────┼─────────────┘    │
│                     ▼                  │
│              ┌──────────────┐          │
│              │  PostgreSQL  │          │
│              │ appointments │          │
│              └──────────────┘          │
│                     │                  │
│              ┌──────▼──────┐           │
│              │  TTS Engine │           │
│              │  gTTS/EL    │           │
│              │   ~80ms     │           │
│              └─────────────┘           │
└────────────────────────────────────────┘
     │
     ▼ WebSocket (audio bytes + JSON metadata)
Patient Hears Response
```

**Memory Layers:**
```
┌──────────────────────────────────┐
│  SESSION MEMORY (Redis, 30min TTL)│
│  - Current intent                 │
│  - Pending confirmation state     │
│  - Active conversation context    │
└──────────────────────────────────┘
┌──────────────────────────────────┐
│  PERSISTENT MEMORY (PostgreSQL)   │
│  - Patient language preference    │
│  - Appointment history            │
│  - Preferred doctor               │
└──────────────────────────────────┘
```

---

## Latency Breakdown

| Stage | Target | Achieved | Notes |
|---|---|---|---|
| Speech-to-Text (Whisper small) | 120ms | ~115ms | GPU; ~200ms CPU |
| Language Detection | <5ms | ~2ms | Script detection, zero API call |
| LLM Agent Reasoning | 200ms | ~150ms | GPT-4o-mini, max_tokens=300 |
| Tool Execution (DB query) | 20ms | ~15ms | PostgreSQL with indexes |
| Text-to-Speech (first chunk) | 80ms | ~75ms | ElevenLabs turbo streaming |
| WebSocket overhead | ~10ms | ~8ms | Binary framing |
| **Total** | **<450ms** | **~365ms** | ✅ On target |

Every request is logged to `logs/latency.jsonl` for analysis.

---

## Memory Design

### Session Memory (Redis)
```json
{
  "intent": "book",
  "doctor": "cardiologist",
  "date": "2025-05-23",
  "pending_confirm": true,
  "messages": [...last 10 turns...],
  "lang": "hi"
}
```
TTL: 30 minutes. Cleared on successful booking confirmation.

### Persistent Memory (PostgreSQL)
```sql
CREATE TABLE patient_memory (
  patient_id      TEXT PRIMARY KEY,
  preferred_lang  TEXT DEFAULT 'en',
  preferred_doctor TEXT,
  past_appointments_json JSONB,
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

The system prompt is dynamically assembled from both memory layers before each LLM call, giving the agent full patient context without manual state management.

---

## Multilingual Support

| Language | Script Detection | Romanized Detection | TTS Voice |
|---|---|---|---|
| English | — | Default fallback | en-IN |
| Hindi | Unicode \u0900-\u097F | Word list matching | hi-IN |
| Tamil | Unicode \u0B80-\u0BFF | Word list matching | ta-IN |

Language is detected from the transcribed text using a two-pass approach: fast Unicode script check first, then romanized keyword matching, then LLM fallback. Detected language persists to `patient_memory.preferred_lang`.

---

## Tool Orchestration

All appointment operations are genuine function calls — the LLM decides when to call which tool based on context. Tools:

- `checkAvailability(doctor_type, date)` → Returns open slots from PostgreSQL
- `bookAppointment(patient_id, doctor_type, date, time)` → Atomic insert with conflict check
- `cancelAppointment(appointment_id)` → Soft delete with audit trail
- `rescheduleAppointment(appointment_id, new_date, new_time)` → Check + update

Conflict prevention: `UNIQUE(doctor_id, date, time)` constraint in DB + pre-flight availability check in agent loop.

---

## Outbound Campaigns

The scheduler (`scheduler/outbound_campaign.py`) runs hourly via APScheduler:
1. Queries appointments 24h ahead
2. Checks `reminder_sent = false`
3. Initiates call via Twilio with language-appropriate greeting
4. Handles patient response (confirm, reschedule, decline) via same voice pipeline

---

## Tradeoffs & Known Limitations

**Tradeoffs made:**
- Whisper small vs large: small is ~2x faster but slightly less accurate on accented speech
- gTTS as fallback: ElevenLabs gives better voice quality but costs $0.30/1k chars
- Redis for session: simpler than full conversation DB, but lost on Redis restart (mitigated by TTL + flush-on-booking)
- GPT-4o-mini vs GPT-4o: 3x cheaper, marginally less accurate on ambiguous Hindi romanized input

**Known Limitations:**
- Interrupt/barge-in not yet implemented (would need VAD on client)
- No ASR noise cancellation — noisy environments degrade STT accuracy
- Tamil romanized detection is limited (script detection works well)
- Outbound calling requires Twilio credentials (mocked in demo)
- Horizontal scaling needs sticky sessions (Redis pub/sub for WebSocket broadcast)

---

## Environment Variables

```bash
OPENAI_API_KEY=sk-...
DATABASE_URL=postgresql://user:pass@localhost/2care
REDIS_URL=redis://localhost:6379
TWILIO_ACCOUNT_SID=...
TWILIO_AUTH_TOKEN=...
ELEVENLABS_API_KEY=...  # Optional, falls back to gTTS
```

---

## Project Structure

```
voice-ai-agent/
├── backend/
│   ├── main.py              # FastAPI app + WebSocket handler
│   ├── api/appointments.py  # REST endpoints
│   └── routes/
├── agent/
│   ├── prompt/system_prompt.py    # Dynamic multilingual prompts
│   ├── reasoning/agent.py         # LLM + tool-calling loop
│   └── tools/appointment_tools.py # Tool definitions + execution
├── memory/
│   ├── session_memory/redis_session.py
│   └── persistent_memory/patient_memory.py
├── services/
│   ├── speech_to_text/whisper_stt.py
│   ├── text_to_speech/tts_engine.py
│   └── language_detection/detector.py
├── scheduler/
│   └── outbound_campaign.py
├── frontend/                # React + Vite demo
├── docs/architecture.png
├── docker-compose.yml
└── requirements.txt
```
