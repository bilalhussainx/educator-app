# CoreZenith

A learning platform with live sessions, an in-browser IDE and AI tutoring tools. React and TypeScript on the front end, Node.js and Express on the back end.

This is an earlier, broad project and is no longer deployed. For current work see [KairosLearn](https://github.com/bilalhussainx/grokking).

## Demo videos

- [Essay generation system](https://www.loom.com/share/1377b1b0829143d5901ec9afa780a535)
- [Human-in-the-loop essay writing](https://www.loom.com/share/7972e0a42ab240608c6b53c3224f824d)
- [Architecture walkthrough](https://www.loom.com/share/76b5a27ae38347ce968ab60ab572848f)

## What is in the code

- **Courses:** course, chapter and lesson authoring and viewing
- **Live sessions:** video through Agora, scheduling through Calendly, recordings
- **In-browser coding:** Monaco editor and xterm.js, with execution through Judge0 and Docker
- **Collaboration:** Liveblocks, Yjs and TipTap
- **AI tools:** essay pipeline, writing and resume coaching, coding supervisor, tutor bot, course generator and feedback tutor, using the Claude and Gemini APIs
- **Essay pipeline:** six stages (topic analyzer, researcher, outline architect, draft writer, editor critic, final polish) in `educators-edge-backend/services/essayAgents/`

## Layout

```
educators-edge-frontend/   React 18, TypeScript, Vite, Tailwind, Zustand
educators-edge-backend/    Node.js, Express, PostgreSQL, MongoDB, Redis/BullMQ
docker-execution/          sandboxed code runner
docs/                      architecture and feature notes
```

## Run it locally

Requires Node 18+, PostgreSQL and Redis. MongoDB is needed for essay collaboration and Docker for code execution.

```bash
git clone https://github.com/bilalhussainx/educator-app.git
cd educator-app/educators-edge-backend
npm install
cp .env.example .env        # database, auth and API keys
npm run dev

# in a second terminal
cd educator-app/educators-edge-frontend
npm install
cp .env.example .env.local
npm run dev
```

More detail: [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md), [docs/AI_TOOLS.md](./docs/AI_TOOLS.md).

## Author

Bilal Hussain, full-stack and AI engineer, Toronto. [bilalhussain.dev](https://bilalhussain.dev) | [Upwork](https://www.upwork.com/freelancers/~014bd51899f5fff4db)
