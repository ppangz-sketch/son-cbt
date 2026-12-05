# son-cbt

컴퓨터 기반 시험(CBT) 연습 웹앱 — 단일 HTML 파일로 동작하는 오프라인 문제풀이 앱입니다.
A computer-based test (CBT) practice web app — a self-contained, offline-capable exam trainer in a single HTML file.

## What it is

- **`index.html`** — the entire app: HTML + CSS + JS in one file (~5,800 lines). No build step, no server, no dependencies. Open it in a browser and it works.
- **`data_academy.js`** — question bank (125 items) loaded as data.
- Timer, scoring, answer review, and per-session progress tracking, all client-side.

Built for a real student preparing for exams — used daily, not a demo.

## AI-assisted development infrastructure

This repo also documents a cost-aware multi-AI workflow used to build it:

- `.vscode/scripts/ai_router.py` — routes coding tasks between AI providers by cost and capability
- `.ai_config.json` — routing rules and per-provider cost ceilings
- `.ai_cost_log.jsonl` — per-task AI spend log
- `copilot_handoff.md` — manual handoff bridge between Copilot and OpenRouter-served models

## Running it

Open `index.html` in any modern browser. That's it.

## License

All rights reserved — personal project shared for portfolio purposes.
