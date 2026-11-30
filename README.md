# SoftUtter 2.0

Friendly speech scaffolding for six languages: **French, Spanish, German, Japanese, Korean, Mandarin Chinese**.
Say it however you can (speak, type, or mix in your own language) and SoftUtter gives you a natural version,
annotated sounds, chunked practice and soft, score-free feedback.

## Stack

| Layer | Choice | Why |
| --- | --- | --- |
| Frontend | React 19 + Vite (JavaScript) | Custom UI from the redesign (waveforms, annotated text, stepper) is awkward in Streamlit |
| Backend | FastAPI (Python) | Same family as Langogo; clean async uploads; easy to add auth and pronunciation scoring |
| LLM | OpenAI chat (JSON mode), model via `OPENAI_LLM_MODEL` | One call returns target, chunks, annotations, hints, frame and variants for all 3 help levels |
| Speech to text | OpenAI transcription, with token log-probs | Flags uncertain words so the learner can fix them |
| Text to speech | OpenAI TTS, cached on disk | Multilingual, supports 0.6x speed; browser voices are the fallback |
| Pronunciation | Optional Azure Speech word-level scores | Reuse your Langogo Azure setup; falls back to transcript diff |
| Storage | SQLite (`backend/data/softutter.db`) | Zero-setup phrasebook for one local user |

Recording is encoded in the browser as 16 kHz mono WAV, so there is **no ffmpeg dependency**.

## Run it (Windows PowerShell)

Terminal 1, backend:

```powershell
cd softutter\backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1      # if blocked: Set-ExecutionPolicy -Scope Process Bypass
pip install -r requirements.txt
copy .env.example .env             # optional: put your OPENAI_API_KEY in .env
uvicorn app.main:app --reload --port 8000
```

Terminal 2, frontend:

```powershell
cd softutter\frontend
npm install
npm run dev
```

Open http://localhost:5173 in Chrome.

**No API key?** The backend runs in **demo mode**: sample café-order content in all six languages, your browser's own
voices for audio, and sample feedback. The whole flow is explorable offline.

Optional Azure scoring: `pip install -r requirements-azure.txt`, then set `AZURE_SPEECH_KEY` and `AZURE_SPEECH_REGION`.

Offline logic checks: `python tests/test_logic.py` (from `backend/`).

## How it works

1. **Compose** → `POST /api/scaffold` (text from typing, mixing, or `POST /api/transcribe`).
2. **Result** → help level 1 Nudge (hints), 2 Frame (fill the blanks), 3 Full recast. All three are generated in one call, so switching levels is instant.
3. **Shadow** → back-chaining over chunks (last chunk first), then the whole sentence. Each attempt goes to `POST /api/assess`: transcribe, diff against the target, optional Azure word scores, then short encouraging feedback. No scores are shown.
4. **Phrasebook** → `GET/POST/PATCH/DELETE /api/phrases`.
5. **Conversation** → `POST /api/converse` plays a short role-play (5 learner turns; café, meeting someone, friends, work). The partner speaks; you answer by voice or typing (any mix of languages). Each answer is *recast* into a natural sentence without scolding, the partner replies in character, and a hint ladder (Nudge, Frame, Full answer) is always one tap away. Finished conversations list your natural sentences, each with a Practice button into Shadow. Demo mode has one scripted café scene per language.
6. **My sounds** → Shadow logs, per sound, whether it was *seen*, *clear* or *to revisit* (`POST /api/sounds/events`; `GET /api/sounds`). Each sound is linked to the chunks it occurs in, so a chunk result is credited to the right sounds. Status comes from the last three outcomes: a recent "to revisit" → *Worth another go*; two or more tries with the last three clear → *Getting steady*. No scores. Compose shows the top few as "Sounds to watch".

Sound annotations use five tags rendered in the UI: `care`, `silent`, `link`, `tone` (and `none`).
Language data (focus areas, codes, placeholders) lives in `backend/app/languages.py`; adding a language is one entry there plus a demo entry in `mock_data.py`.

## MCP server

SoftUtter is also an [MCP](https://modelcontextprotocol.io) server, so an AI client can look at your phrasebook and
My sounds tracker, save phrases and scaffold sentences. Tools: `list_languages`, `list_phrases`, `get_sounds`,
`progress_summary`, `save_phrase`, `set_phrase_status`, `scaffold_sentence`; prompt: `warm_up`.

- **Local (stdio)**, for Claude Desktop, MCP Inspector or any client on the same computer: `python run_mcp.py`
  (from `backend/`). It uses the same database as the app.
- **Remote (HTTP)** at `https://<your-backend>/mcp`: set a long random `MCP_TOKEN` (32+ characters) on the backend.
  Clients send `Authorization: Bearer <token>`. With no `MCP_TOKEN` the endpoint is off.
- **Only an OpenAI key?** `python examples/ask_softutter.py "What should I practice today?"` asks OpenAI's Responses API
  to use the deployed MCP server.

## Keeping your data (Postgres)

By default SoftUtter stores the phrasebook and My sounds in a SQLite file (`backend/data/softutter.db`). That is
perfect locally, but hosts with an ephemeral disk (such as Render's free plan) wipe the file on every redeploy
and restart. To keep your data there, point the backend at a Postgres database:

1. Create a free Postgres database (for example on [Neon](https://neon.tech) or [Supabase](https://supabase.com))
   and copy its connection string. It looks like `postgresql://user:password@host/dbname?sslmode=require`.
   On Supabase use the **Session pooler** string, because Render's free plan may not reach the direct IPv6 host.
2. On the host (Render: service, Environment), add `DATABASE_URL` with that string. Redeploy.
3. Open `/api/health`: it should now show `"db": "postgres"`. The tables are created on first start.

With no `DATABASE_URL` nothing changes: it keeps using SQLite. A `DATABASE_URL` that is not a Postgres URL stops the
server at startup on purpose, so data is never silently written to a disk that gets wiped. Existing SQLite data is not
copied over; on a wiped host there was nothing to keep. Free database tiers have their own limits (for example idle
pausing or size caps): check the provider's current terms.

## Known limits

- IPA, tips and demo content are model/sample output: have a native speaker or linguist spot-check each language.
- Word-level feedback is only as good as speech recognition (plus Azure if enabled). Phoneme-level feedback is a later step.
- No accounts yet: one local user. Add auth before any public launch.

## Roadmap

Warm-up queue from the phrasebook, accounts.
