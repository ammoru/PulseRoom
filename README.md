# Real-Time Poll Rooms

A full-stack web app for creating polls, sharing a link, and seeing live results as votes come in.

## Features
- Create a poll with a question and 2-10 options
- Shareable poll link that loads later with persisted votes
- Live results via Socket.IO rooms
- Two anti-abuse controls (details below)

## Fairness / Anti-Abuse Controls
1. Per-device voter token
   - Each browser stores a generated `voterId` in localStorage and sends it with votes.
   - The server records that `voterId` per poll and blocks repeat votes for the same poll.
   - Limitation: clearing storage or using another browser bypasses this.

2. IP-based rate limiting per poll
   - The server limits vote attempts from the same IP within a time window.
   - It reduces rapid repeat voting and scripted abuse on the same poll.
   - Limitation: shared IPs can hit the limit, and rotating IPs can bypass.

## Edge Cases Handled
- Poll link not found returns a 404
- Prevents voting without selecting an option
- Disallows empty options or fewer than two options
- Handles repeated voting with a clear error

## Known Limitations / Improvements
- Rate limiter is in-memory and resets on server restart
- No authentication or strict per-user identity
- No admin ability to close or edit a poll

## Local Development
### Server
1. Copy `server/.env.example` to `server/.env` and fill in values.
2. Install dependencies: `cd server` then `npm install`
3. Start dev server: `npm run dev`

### Client
1. Copy `client/.env.example` to `client/.env` and set `VITE_API_URL`.
2. Install dependencies: `cd client` then `npm install`
3. Start dev client: `npm run dev`

## Deployment Notes
- Deploy the server (Express + Socket.IO) to Render or Railway.
- Deploy the client (Vite React) to Vercel and set `VITE_API_URL` to the server URL.
