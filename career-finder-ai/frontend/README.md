# Frontend

Next.js web app for Career Finder. Setup steps are in the [main README](../../README.md).

| Page | Status |
|---|---|
| `/` | Home |
| `/chat` | Working chat, uses `POST /recommend` |
| `/methodology` | Explains how matching works |
| `/search`, `/dashboard`, `/model` | Layout only |
| `/login`, `/signup` | Screens only, no accounts |

If the backend cannot be reached, the chat shows an error and no results. Cards marked "Example" are samples, not real listings.

The backend address is `http://localhost:8000`. Set `NEXT_PUBLIC_API_BASE` to change it.

## Commands

- `npm run dev`: start the development server
- `npm run build`: production build (needs the dev dependencies)
- `npm run lint`: run ESLint
- `npm run test:e2e`: run the Playwright tests
