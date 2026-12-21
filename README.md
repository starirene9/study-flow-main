![StudyFlow — Focus sessions and movement breaks](assets/cover.svg)

<p align="center"><a href="https://study-flow-999.netlify.app"><strong>Open StudyFlow</strong></a> &nbsp; · &nbsp; <a href="#local-development">Run locally</a> &nbsp; · &nbsp; <a href="DEPLOY.md">Deployment guide</a></p>

**React · TypeScript · Supabase · Tailwind CSS**

StudyFlow alternates focused work with movement breaks. Set both durations once, then follow the timer instead of switching between a stopwatch, a workout playlist and a notebook.

## Try one cycle

| Stage | What to try |
| --- | --- |
| Focus | Start a short session. Pause and resume it to check the remaining time. |
| Workout | Let the timer switch modes automatically and play a saved YouTube workout. |
| Review | Open the daily summary to see both totals and when each session happened. |

## Inside the app

- [Session state](src/context/StudyFlowContext.tsx) coordinates the countdown, transitions and daily summaries.
- [Storage](src/lib/storage.ts) handles settings, activity logs and saved video links.
- [Authentication](src/context/AuthContext.tsx) manages sign-in and account state through [Supabase](src/lib/supabase.ts).
- [Interface components](src/components/studyflow) include the timer, timeline and video controls. The app supports English, Korean and dark mode.

## Local Development

### 1) Prerequisites

- Node.js 18+
- npm

### 2) Environment Variables

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

The app is configured to fail fast if these variables are missing.

### 3) Run

```bash
npm install
npm run dev
```

By default, Vite runs on `8080`, and if occupied it will use `8081` (or the next available port).

## Build and Preview

```bash
npm run build
npm run preview
```

## Deployment (Netlify)

- Build command: `npm run build`
- Publish directory: `dist`
- Required env vars:
  - `VITE_SUPABASE_URL`
  - `VITE_SUPABASE_ANON_KEY`

For Supabase Auth redirect flows, ensure:

- Site URL: `https://study-flow-999.netlify.app`
- Redirect URL: `https://study-flow-999.netlify.app/auth`

## Roadmap

- Fix CSS warning related to `@import` order in `index.css`
- Introduce code-splitting to reduce large bundle warnings
- Improve error logging strategy (development vs production)
- Add E2E tests for auth and session transition regressions
