# AdotaPet Frontend

Web app for municipal pet adoption, with citizen, shelter, and super-admin flows.

Live site: https://adota-pet-frontend.vercel.app

## Screenshot

TODO: add a screenshot of the live app.

## Features

- Citizen, shelter-admin, and super-admin screens
- Adoption and visit flows covered by Playwright specs in `e2e/`
- Talks to the AdotaPet API through `VITE_API_BASE_URL`

## Tech Stack

- React 18, TypeScript, Vite
- React Router, Redux Toolkit, TanStack Query
- Tailwind CSS and Radix UI
- Vitest and Playwright

## Getting Started

```bash
npm install
npm run dev
```

Copy `.env.example` to `.env` and set the API URL:

```
VITE_API_BASE_URL=http://localhost:3000/api
```

The code also reads Firebase and PostHog `VITE_*` variables. Those names are not listed in `.env.example`.

## Tests

```bash
npm test
npm run e2e
```

## Project Status

The frontend is deployed on Vercel. It depends on `adota-pet-backend`.
