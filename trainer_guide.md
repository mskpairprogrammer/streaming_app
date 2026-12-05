# Trainer Guide — Streaming Productivity Assistant

## Teaching flow

### 0–10 min — Demo the destination first

Open the React dashboard and trigger the email sample event.

Narration:

- “The event arrives as a mock Gmail-style payload.”
- “The backend creates an assistant run and stores it in SQLite.”
- “The browser connects to the run’s WebSocket.”
- “The assistant response arrives progressively, not as one final block.”

Keep the first demo in mock mode. It avoids API key delays and makes the streaming behaviour predictable.

### 10–20 min — Walk through the architecture

Use the theory deck architecture slide, then point to the matching code files:

```text
Mock event → FastAPI /api/trigger → SQLite event + run
         → background assistant task → chunks table
         → WebSocket broadcast → React stream panel
```

Emphasise that WebSocket is not the agent. It is the delivery pipe.

### 20–35 min — Backend routes and schemas

Open:

- `backend/schemas.py`
- `backend/main.py`

Explain:

- `ProductivityEventCreate` validates mock Gmail/Calendar/task events.
- `/api/trigger` creates an event, creates a run, and starts background processing.
- `/ws/runs/{run_id}` lets the browser watch one assistant run.

Checkpoint:

```bash
uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```

Open:

```text
http://127.0.0.1:8000/docs
```

Trigger a sample payload through Swagger UI.

### 35–50 min — SQLite persistence

Open `backend/database.py`.

Explain three tables:

- `events`: what happened
- `runs`: what the assistant is doing
- `chunks`: every streamed response delta

Key teaching point:

A real-time UI still needs persistence. Without saved chunks, a refresh or late WebSocket connection would lose the stream.

Checkpoint:

Call `/api/runs/{run_id}` after a run completes and show chunks.

### 50–70 min — Streaming assistant logic

Open `backend/agent.py`.

Explain:

- `build_event_prompt()` converts a stored event into model-ready context.
- `stream_mock_response()` creates predictable token-like chunks.
- `stream_openai_response()` uses OpenAI streaming when configured.
- `stream_productivity_response()` chooses between mock and live mode.

Show this line of thinking:

```text
The LLM stream is not directly exposed to the browser.
The backend receives deltas, persists them, and broadcasts safe JSON messages.
```

Switching to live mode is optional:

```env
APP_USE_MOCK_LLM=false
OPENAI_API_KEY=sk-your-key-here
```

### 70–85 min — Connection manager and WebSocket replay

Open `backend/connection_manager.py`.

Explain:

- Active connections are grouped by `run_id`.
- Broadcast sends one JSON message to every browser watching that run.
- Persisted chunks are replayed when a browser connects late.

Demo:

1. Trigger an event.
2. Refresh the browser.
3. Reopen the run and show that stored chunks still appear.

### 85–105 min — React dashboard walkthrough

Open:

- `frontend/src/App.jsx`
- `frontend/src/components/EventSimulator.jsx`
- `frontend/src/components/StreamPanel.jsx`
- `frontend/src/api.js`

Keep React explanation light:

- `triggerEvent()` calls the backend.
- `connectToRun()` opens a WebSocket.
- `socket.onmessage` handles `status`, `token`, `done`, and `error`.
- `streamedText` accumulates chunks on screen.

Checkpoint:

```bash
cd frontend
npm run dev
```

### 105–115 min — Student exercises

Use these as guided extensions:

1. Add a new event type called `slack`.
2. Add a filter in the dashboard for `high` and `urgent` priority runs.
3. Add a retry button for failed runs.
4. Save the assistant’s suggested next action in a separate SQLite column.

### 115–125 min buffer — Debugging and wrap-up

Use this time for environment issues, API key issues, or WebSocket failures.

## Likely questions and ideal answers

### Why not just call the LLM from React?

Because the API key would be exposed in the browser, and the backend must own persistence, validation, safety checks, and retry logic.

### Why use WebSockets instead of polling?

Polling repeatedly asks “is it done yet?” WebSockets keep one connection open so the backend can push updates immediately.

### Why not use Server-Sent Events?

SSE is excellent for one-way server-to-browser streaming. WebSockets are better when the browser may also send control messages, pings, cancellation requests, or future chat replies.

### Why do we store chunks in SQLite?

It makes the stream replayable. If the page refreshes or the client connects late, the backend can send already-generated chunks before live chunks continue.

### Is SQLite production-ready?

SQLite is excellent for local demos, prototypes, and small embedded apps. For multi-user production systems, use Postgres for persistence and Redis or a queue for fan-out.

### Does every token become a database row?

In this teaching demo, yes, because it makes streaming visible and replayable. In production, you might batch chunks or store only larger segments.

### Can multiple users watch the same run?

Yes. The connection manager groups clients by `run_id` and broadcasts to every active WebSocket for that run.

### What happens if OpenAI fails?

The code catches the error, broadcasts a readable failure message, and falls back to mock streaming for the classroom demo.

### Where would authentication go?

Add auth before accepting the WebSocket and before returning run details. In FastAPI, use dependencies or a token query parameter/cookie strategy.

### How does this connect to the previous webhook session?

The previous session showed that an HTTP event can trigger backend work. This session adds live progress, a user dashboard, and persistent run state.

## Common errors and fixes

### `ModuleNotFoundError: No module named 'backend'`

Run commands from the project root, not from inside `backend/`.

Correct:

```bash
uvicorn backend.main:app --reload
```

### `npm: command not found`

Install Node.js 20+ and reopen the terminal.

### Dashboard loads but shows backend error

Start FastAPI first and check:

```text
http://127.0.0.1:8000/api/health
```

### WebSocket closes immediately

The frontend may be connecting to a run ID that does not exist. Trigger a fresh event and use the returned `run_id`.

### OpenAI live streaming fails

Use mock mode for the classroom flow:

```env
APP_USE_MOCK_LLM=true
```

Then debug the API key after the main learning objective is complete.

## Demo timing

The full practical fits into ~115 minutes if the frontend scaffold is not edited heavily.

Recommended live-coding balance:

- Explain routes and schemas: 15 minutes
- Show database functions: 15 minutes
- Spend most code time on `process_run()` and `stream_productivity_response()`: 30 minutes
- React walkthrough: 20 minutes
- Exercises/debugging: 25–35 minutes

## What to skip if running short

Skip:

- Frontend CSS details
- WebSocket raw log details
- Live OpenAI mode
- Test file walkthrough

Do not skip:

- Event creation
- Run creation
- Streaming loop
- WebSocket broadcast
- SQLite chunk replay

## Extension ideas

- Add cancellation: browser sends `cancel`, backend stops generation.
- Add user authentication on WebSocket connect.
- Replace SQLite with Postgres.
- Replace the in-memory connection manager with Redis pub/sub.
- Add LangSmith tracing in the next AgentOps session.
- Add guardrails before streaming output in the upcoming safety session.
