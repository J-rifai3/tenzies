## Cursor Cloud specific instructions

This is a simple Vite + React client-side game (Tenzies). No backend, database, or external services required.

### Services

| Service | Command | Notes |
|---|---|---|
| Dev server | `npm run dev -- --host 0.0.0.0` | Vite dev server with HMR on port 5173 |

### Key commands

See `package.json` scripts. Standard commands:
- `npm install` — install dependencies
- `npm start` or `npm run dev` — start dev server
- `npm run build` — production build
- `npm run preview` — preview production build

### Notes

- There are no automated tests, linter, or TypeScript in this project.
- No lockfile exists; `npm install` resolves latest compatible versions each time.
- No `.env` or environment variables needed.
