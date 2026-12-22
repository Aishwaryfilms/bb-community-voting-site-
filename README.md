# YouEsports — Bigg Boss Prediction Voting

A clean, minimal, red-and-black voting site with a noise-blur atmospheric gradient, transparent cutout portraits, animated portrait graphs, a transparent **OBS Browser Source** overlay, and server-enforced IP voting powered by **Neon Serverless Postgres**.

## Routes
- `/` — Main voting lineup (`Scout OP`, `Qazi`, `Gullu`, `Young DSA`, `Arishfa Khan`)
- `/results` — Dedicated live results page with a **Podium Column Graph** (cutouts standing on the graph) and **Live Momentum Lines** (circular face portraits riding on the lines), plus a one-click **OBS Link** copier
- `/obs` — Transparent broadcast standings card for OBS Browser Source (`1920×1080`)
- `/obs?layout=lower` — Transparent lower-third horizontal broadcast strip for OBS

## Neon Setup
1. Create a Neon project and copy your **pooled or direct PostgreSQL connection string**.
2. Open the **Neon SQL Editor**, paste the contents of `neon/schema.sql`, and click **Run**.
3. Copy `.env.example` to `.env` (or add these in Vercel → **Settings → Environment Variables**):
   ```env
   DATABASE_URL=postgresql://USER:PASSWORD@HOST/DATABASE?sslmode=require
   IP_HASH_SALT=change-me-to-a-random-string
   ```
   > Never prefix `DATABASE_URL` with `VITE_`; it is only read by the serverless functions in `api/`.
4. Run locally with serverless API routes via `vercel dev`, or deploy directly to Vercel. The badge switches automatically from `PREVIEW` to `LIVE` when `/api/voting-state` connects to Neon.

## API Routes
- `GET /api/voting-state` — Returns standings and the caller's remaining votes/ballot (calls `public.get_voting_state(p_ip_hash)`).
- `POST /api/cast-vote` — Atomically casts `1..99` votes capped at 99 per hashed IP (calls `public.cast_vote(p_contestant_id, p_amount, p_ip_hash)`).

Live updates across viewers and `/obs` overlays are kept in sync by polling `/api/voting-state` every 4 seconds while the tab is visible.

## Development
```bash
npm install
npm run dev
npm run build
```

When running plain `npm run dev` (or when `DATABASE_URL` is not configured), the site automatically runs in **Local Preview Mode** (votes saved in `localStorage` with a reset option on `/results`).
