# Effixience

A focus and productivity web app. One static page, no build step, no backend.
Live at https://ammax11-sketch.github.io/Effixience/ (served from `main`).

The owner is a beginner: explain changes in short, plain language, no jargon.

## Files

- `index.html` — the whole app: CSS in `<style>`, markup, then one `<script>` (an IIFE, starts around line 4607). Cloudflare Web Analytics script at the very end.
- `README.md`, `LICENSE` (MIT)
- `CLAUDE.md` (this file), `PLAN.md` (phase checklist)

## Sections in the page

Onboarding (name, age) · Sidebar nav (scrolls to sections) · Today (welcome row + 4 stat cards) · Tasks · Focus timer · Dopamine Donor (break minutes earned from focus) · Daily Habits · Weekly intention · Settings modal (profile, timer length, sound, log out). The bell button in the top bar only shows a "No new notifications" toast.

## Saved data (localStorage)

Only one key: **`effixience_state_v1`** — a JSON object. Loaded by `loadState()`, cleaned by `normalizeState()`, written by `saveState()`, removed on log out.

| Field | What it stores |
|---|---|
| `schema` | Always `1`. Anything else is thrown away and replaced with a fresh state. |
| `profile` | `{ name, age }` (age 1–120). If missing or invalid, the whole state resets. |
| `tasks[]` | `{ id, title, due: 'Today'\|'Tomorrow'\|'This week'\|'Later', priority: 'High'\|'Medium'\|'Low', note, createdAt, completed, completedAt, deadline: 'YYYY-MM-DD' \| null }` |
| `habits[]` | `{ id, name, createdAt, completions: ['YYYY-MM-DD', ...] }` |
| `focus.sessions` | Count of completed sessions (lifetime). |
| `focus.totalMinutes` | Lifetime focused minutes. The "Focus time" stat card shows this, so it never resets daily (Phase 1 bug). |
| `focus.streak`, `focus.lastSessionDate` | Day streak and the last local date (`YYYY-MM-DD`) a session finished. |
| `focus.history[]` | `{ id, date (local YYYY-MM-DD), minutes, startedAt, endedAt }` — one per finished session. |
| `intention` | Weekly intention text (max 100 chars) or `null`. |
| `timerMinutes` | Timer length, 5–60, default 25. |
| `soundOn` | Boolean. |
| `dopamine` | `{ spentSeconds, break: { startedAt, endAt } \| null }`. Earned = `floor(focus.totalMinutes / 5)` minutes. |
| `celebrated[]` | Keys of milestones already celebrated (last 200). |
| `reminders` | `{ shown: [keys], unseen }`. A key is `taskId:early:deadline` or `taskId:due:deadline`; once saved it never fires again (last 500 kept). `unseen` is the bell badge count. |
| `homeWidgets[]` | Home cards to show: `calendar`, `stats`, `tasks`, `focus`, `donor`, `habits`, `activity`, `intention`. Missing → Balanced (`calendar`, `tasks`, `intention`, `habits`). |
| `focus.active` | The running or paused timer: `{ startedAt, durationSeconds, remainingSeconds, endAt }` (`endAt` is `null` when paused), or `null`. |

Notes on the timer: it runs from an `endAt` timestamp and is saved in `focus.active`, so it survives closing the tab. "Reset" logs the whole minutes already focused. "Focused today" sums `focus.history` for today's local date; "Total focus time" is `focus.totalMinutes`.

## Rules (always follow)

1. `main` is the only lasting branch, and it is the live site (merging there goes live). Never commit to `main` directly. Each phase gets one short-lived branch `phase-N-name` made from `main`, with a pull request into `main`. The owner merges (or tells Claude to). Delete the phase branch once it is merged. The original v1 is kept as the tag `v1-original`.
2. Small steps; commit after every working step with a clear message.
3. Edit surgically. No whole-file rewrites, no renaming, no touching unrelated code. Ask before deleting anything or adding any outside library.
4. Existing users' saved data must not be lost. If the storage format changes, convert the old format (in `normalizeState`).
5. After each phase: re-read own changes, then STOP. Give a short plain test list ("click X, you should see Y"). Do not start the next phase until the owner says "next".
6. If something breaks and is not fixed after 2 attempts, stop and say so.
7. Never put secrets, passwords or API keys in the code.
8. Keep plain HTML, CSS and JavaScript. No framework, backend or database. Keep the existing look and wording unless asked.
