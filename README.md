# Manager Career

A 3D football management game with playable first-person Player POV matches, club contract offers, transfers, youth academy scouting, realistic injuries, yellow/red cards, full match scorecards, and instant match simulation.

Built with React 19, TypeScript, Three.js, Vite, Hono, tRPC 11 and Drizzle ORM (MySQL).

## Features

- **Choose your club** — Incoming job offers from Real Madrid, FC Barcelona and 10 other Continental Championship clubs. Sign a contract and your career starts at the club you pick. Mid-career club changes and a manager job market are available under **League & Club**.
- **Transfers & negotiation** — Search any player from other clubs, set transfer fee and weekly wage, read acceptance chance, receive counter-offers, and accept incoming bids for your own squad.
- **Live 3D matches** — Touchline broadcast, Tactical and first-person Player POV cameras. Realistic match injuries trigger an interactive physio decision (substitute immediately or risk keeping the player on, which can worsen the injury), plus tactical fouls, yellow cards, second-yellow dismissals and straight red cards.
- **Player POV controls** — Control any of your on-pitch outfield players: `W A S D` to run, `Shift` to sprint, `E` pass, hold & release `Space` to shoot, `Q` switch player, mouse drag to look. On touch screens, an on-screen D-pad and PASS/SHOOT buttons are provided. Camera-relative movement is preserved for both home and away kick-off directions.
- **Simulate matches** — Simulate an instant result from the Club Office or press **Sim to FT** during any live match. Every match produces a full **Match Scorecard** (score, scorers and assists, xG, player ratings, cards & injuries medical/disciplinary report, timeline, and your personal POV performance).
- **Youth Academy** — Scout regional scouting missions, run deep scouting reports to reveal exact potential, sign wonderkids (15–18 yrs) to the academy or straight to the senior squad, track youth XP and promote them.
- **Squad, training & medical** — Formations (`4-3-3`, `4-4-2`, `4-2-3-1`, `3-5-2`, `3-4-3`), interactive slot picker, bench and auto-pick, mentality/pressing/tempo, training sessions, injury treatment room and suspensions (5 yellows = 1-match ban, straight red = 2-match ban).
- **Seasons, sacking & career history** — 22-round double round-robin season (132 fixtures), league standings with form, board confidence, manager dismissal with three replacement club offers, season rollover and trophies/career history.
- **Saving** — Automatic local browser save (`localStorage`) plus MySQL-backed cloud saves with a `MC-XXXXXX` save code and a recent-saves list.
- **WebGL fallback** — If a browser cannot create a WebGL context, the game automatically switches to a software 2D match engine instead of failing to start.

## Run Locally

```bash
npm install
npm run db:push      # create career_saves table in MySQL (DATABASE_URL from .env)
npm run dev          # development server (Vite + Hono) on port 3000
```

Production build & server:

```bash
npm run check        # TypeScript project check
npm run test         # Vitest unit tests for schedule, transfers, youth, cards, rollover
npm run build        # builds dist/public (client) and dist/boot.js (Hono server)
npm start            # serves client + /api/trpc on http://localhost:3000
npm run verify       # Playwright smoke check (render, enter, direction, pause, console)
```

## Controls Summary

| Action | Keyboard / Mouse | Touch |
| --- | --- | --- |
| Run | `W A S D` / Arrow keys | On-screen D-pad |
| Sprint | Hold `Shift` | D-pad auto-sprints |
| Pass | `E` | PASS button |
| Shoot (charge) | Hold & release `Space` | SHOOT button |
| Switch player | `Q` or dropdown | Center `●` D-pad button / dropdown |
| Look around (POV) | Mouse drag / optional pointer lock | — |
| Match menu | `Escape` or Menu button | Menu button |
| Kickabout from title | `Space` on title screen | Play POV Kickabout button |
