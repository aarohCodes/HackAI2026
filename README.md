# Pondr

Pondr turns what you are learning into a living knowledge graph. Each concept is a node that shows how well you know it, and a Gemini tutor explains, quizzes and debates you, then schedules your reviews.

Built by a team of four. **Winner of the Dallas AI sponsor prize, Hack AI 2026.**

## What it does

- **Knowledge graph.** Tell it your goal and background, and Gemini builds a map of the concepts to learn. Drag nodes around, search to add topics, and scrub back through your history.
- **Four ways to learn a concept:**
  - *Feynman challenge:* explain it in your own words and get feedback on the gaps.
  - *Socratic debate:* defend a position over several turns.
  - *Quick snapshot:* a 30-second summary at your level.
  - *Video snippet:* the most relevant 2 to 3 minutes of a YouTube video, found from its transcript.
- **Adaptive quizzes** based on what you know and what you did recently.
- **Study planner** that fits sessions around your Google Calendar.
- **Voice input and spoken replies** with ElevenLabs.

Node colors show your progress: green is mastered, yellow is in progress, orange is fading, red needs review.

## How it works

```
React + React Flow  -->  FastAPI  -->  MongoDB
                            |
                            +-->  Gemini (graph, tutoring, quizzes, schedules)
                            +-->  YouTube, Tavily and Firecrawl (videos and web sources)
                            +-->  ElevenLabs (speech), Google Calendar
```

**Stack:** React 18, Vite, React Flow, Zustand, Tailwind CSS, FastAPI, Beanie, MongoDB, Gemini 2.5 Flash, NetworkX, and XGBoost for the forgetting model

## The forgetting model

An XGBoost model predicts how much of a concept you still remember, by personalizing the Ebbinghaus forgetting curve with ten signals such as days since review, spacing, quiz failures and Feynman results.

| Test metric | Result |
|---|---|
| **Error reduction vs. the standard forgetting curve** | **67.03%** |
| Precision at the 0.7 review threshold | 97.2% |
| Recall at the 0.7 review threshold | 96.7% |
| RMSE | 0.0524 (standard curve: 0.1588) |
| MAE | 0.0410 |

Trained and tested on about 30,000 simulated reviews from 1,000 synthetic learners.

**Where it lives:** the model, its training script and its API are on the [`combined`](https://github.com/aarohCodes/HackAI2026/tree/combined/backend/ml) branch. On `main`, nodes use stored retention values. To reproduce the numbers:

```bash
git checkout combined
cd backend
pip install xgboost scikit-learn pandas numpy joblib
python ml/generate_dataset.py
python ml/train_model.py
```

## Run it

You need Python 3.11+, Node.js 18+, MongoDB (local or Atlas) and a [Gemini API key](https://aistudio.google.com/apikey). Keys for YouTube, ElevenLabs, Tavily, Firecrawl and Google OAuth turn on the features that use them.

```bash
git clone https://github.com/aarohCodes/HackAI2026.git
cd HackAI2026
cp example.env .env               # then fill in your keys
```

Backend, on port 8000:

```bash
cd backend
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Frontend, on port 5173, in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. The API docs are at http://localhost:8000/docs.

For a ready-made demo account, run `python database/seed.py` from `backend/`. It prints the login. **It deletes everything already in the Pondr database first.**

## Project layout

```
backend/
  api/         Routes: auth, users, graph, gemini, youtube, assess, search, calendar, speech
  services/    Gemini prompts, video search, calendar, sign-in, graph logic
  database/    Data models, connection, demo data
  agent/       LangGraph research agent (experimental, not connected to the app)
frontend/src/
  pages/       Landing, onboarding, canvas, concept, quiz, dashboard, hubs, planner
  components/  Canvas nodes, learning modes, calendar, sign-in
```

XP, levels and streaks appear in the interface, but the service behind them is not on `main`.
