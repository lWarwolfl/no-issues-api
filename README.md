# no-issues-api

json-server backend for the Issue Tracker.

## Local

```bash
npm install
npm run dev     # :3001
```

## Deploy (Render)

1. Push to a private GitHub repo.
2. https://render.com → New Web Service → connect repo.
3. Runtime: Node, Build: `npm install`, Start: `npm start`.
4. Create. Done.

You'll get a URL like `https://no-issues-api.onrender.com`. Set that as `VITE_API_BASE_URL` in the frontend's Vercel env vars.

> `start` uses `$PORT` (Render sets it) or falls back to `3001` locally.
