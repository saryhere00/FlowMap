# 🌊 FlowMap

**Learn in the right order.**

FlowMap is an AI revision coach that diagnoses *why* you get things wrong. Upload your notes, and the agent maps how concepts flow from one to the next, finds the prerequisite you're actually weak at, and plans your next step, with a reason for every decision.

> Add a screenshot or GIF of the concept graph here.

## The problem

Students repeat questions they get wrong without knowing the root cause. A failed integration problem is often really an algebra gap. Most study tools quiz you on the symptom, not the source.

## How it works

1. **Upload** notes or a chapter (PDF)
2. **Extract** concepts and prerequisite links into a graph
3. **Quiz** adaptively, tagging every question to a concept
4. **Diagnose** root gaps using the prerequisite graph
5. **Plan** the next step (quiz, explain, or review a prerequisite) and explain why
6. **Schedule** spaced reviews so weak concepts come back at the right time

## Features

- Agentic study loop with tool use: `quiz`, `explain`, `review_prerequisite`, `end_session`
- Concept graph with prerequisite links, colored by mastery
- Per-concept mastery tracking and dashboard
- Answers grounded in the student's own notes (RAG)
- Spaced repetition scheduling (SM-2)
- A visible reason for every decision the agent makes

## Tech stack

| Layer | Tools |
|-------|-------|
| LLM | Any LLM provider (OpenAI, Claude, Gemini, etc.) via LiteLLM, with tool calling + structured JSON |
| Backend | Python, FastAPI |
| Frontend | Next.js, Tailwind CSS, react-flow |
| Database | Supabase (Postgres + pgvector) |
| Parsing | PyMuPDF |
| Deploy | Vercel (frontend), Railway/Render (backend) |

## Results

> Pilot with N students: average score improved from X% to Y% after 20 minutes of use.

## Run locally

### Prerequisites

- Python 3.10+
- Node.js 18+
- A [Supabase](https://supabase.com) project
- An API key from any supported LLM provider (OpenAI, Anthropic, Google Gemini, etc.)

### 1. Clone the repo

```bash
git clone https://github.com/<your-username>/flowmap.git
cd flowmap
```

### 2. Set up environment variables

Copy the example file and fill in your own values:

```bash
cp .env.example .env
```

```
# Pick your provider and model (LiteLLM format)
LLM_MODEL=gpt-4o-mini

# Add the key for the provider you chose
OPENAI_API_KEY=your_key_here
# ANTHROPIC_API_KEY=your_key_here
# GEMINI_API_KEY=your_key_here

SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key
```

> Choose a model that supports tool calling and JSON output, since the agent loop depends on both.

### 3. Start the backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

### 4. Start the frontend

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Project structure

```
flowmap/
├── backend/      # FastAPI app, agent loop, mastery logic
├── frontend/     # Next.js app, concept graph, dashboard
├── .env.example
├── LICENSE
└── README.md
```

## Demo

- 🎥 Video: _link here_
- 🌐 Live app: _link here_

## Roadmap

- Voice mode
- Handwriting upload
- Teacher dashboard
- Mobile app

## License

Released under the [MIT License](LICENSE).
