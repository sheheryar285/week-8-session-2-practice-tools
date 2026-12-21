# Week 8, session 2 practice: Tools

A chat page that sends your message to a small Python server. The server sends it to a Gemini model along with the tools the agent has. If the model asks for a tool, the server runs it, sends the result back once, and returns the answer.

The practice answers are in [PRACTICE.md](PRACTICE.md).

## Run it

You need [uv](https://docs.astral.sh/uv/) and [Node.js](https://nodejs.org) 22.12 or newer.

1. Copy `.env.example` to `.env` and paste in your Gemini API key.
2. Install and start:

   ```bash
   uv sync
   npm install
   npm run dev
   ```

3. Open http://localhost:5173.

## What's inside

| Path | What it does |
| --- | --- |
| `src/` | The chat page, in React. It only talks to our own server. |
| `server/main.py` | The server, in FastAPI. It has one route, `POST /api/chat`. |
| `server/agent/prompt.py` | The system prompt. |
| `server/agent/run.py` | The calls to the model, with one round of tools. |
| `server/agent/execute_tool.py` | Checks the arguments and runs a tool the model asked for. |
| `server/agent/tools/` | The tools: `get_date_time` and `roll_dice`. |

## Differences from the lecture

- It uses `gemini-3.5-flash-lite`, because `gemini-4-hydrogen` kept returning "high demand" errors.
- If the model is overloaded or too slow, the page says so instead of waiting for minutes.

Based on the starter from [shahhassan24/ai-agent](https://github.com/shahhassan24/ai-agent).
