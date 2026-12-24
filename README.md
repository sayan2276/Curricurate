# Curricurate

Web app that generates a structured, week-by-week learning curriculum based on a target skill, experience level, duration, weekly hours, and preferred study days.

## Stack

- **Frontend:** React 19, Vite, Axios
- **Backend:** Node.js, Express 5, `@google/generative-ai` (`gemini-1.5-flash`)

## Project structure

```text
Curricurate/
├── backend/    # Express API (/generate) calling Gemini
└── frontend/   # React + Vite UI
```

## Setup

### Backend

```bash
cd backend
npm install
```

Create a `.env` file in `backend/`:

```env
GEMINI_API_KEY=your_api_key_here
PORT=5000
```

Start the server:

```bash
node server.js
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```
