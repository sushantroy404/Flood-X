# FLOOD-X command center (frontend)

Vite + React + TypeScript HUD. Map layers and side panels talk only to `src/api` (`FloodXApi`). Mock fixtures run by default; the same UI can point at FastAPI later.

```bash
cd frontend
npm install
npm run dev
```

- `VITE_USE_MOCK=true` (default) uses `src/api/mockApi.ts`
- `VITE_USE_MOCK=false` uses `GET /api/v1/...` (Vite proxies to `http://127.0.0.1:8000`)

No satellite, weather, or ML integrations in this UI yet.
