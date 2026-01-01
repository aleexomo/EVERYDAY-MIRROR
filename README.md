<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Everyday Mirror (Client + Backend)

Routes:

- **Landing page**: `/landing`
- **Mirror app**: `/` (root)
- **Admin**: `/admin`

The **Gemini key is NOT exposed to the browser** — all AI calls go through the backend.

## Run locally

**Prereq:** Node.js 18+

1) Install

```bash
npm install
```

2) Create `.env` in the project root:

```bash
GEMINI_API_KEY=YOUR_GEMINI_KEY
ADMIN_TOKEN=YOUR_ADMIN_TOKEN
# optional
PORT=8080
```

3) Run (client + server)

```bash
npm run dev
```

Then set the client to use your backend by creating `.env.local`:

```bash
VITE_BACKEND_URL=http://localhost:8080
```

## Deploy

- Deploy the **frontend** to Netlify.
- Deploy the **backend** (`server/dist`) to Render.
- Set env vars on Render:
  - `GEMINI_API_KEY`
  - `ADMIN_TOKEN`

Set env var on Netlify:
  - `VITE_BACKEND_URL` (your Render URL)
