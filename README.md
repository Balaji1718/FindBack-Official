# FindBack Landing Page

FindBack-Official is the web landing/showcase application for the FindBack
lost-and-found product. It is a separate repository from the Android
`FindBack` application.

## Actual repository layout

The repository root contains a TanStack Start/Vite application:

```text
.
├── public/
├── src/
│   ├── router.tsx
│   ├── routeTree.gen.ts
│   ├── server.ts
│   ├── start.ts
│   └── ...
├── package.json
├── vite.config.ts
└── tsconfig.json
```

`src/server.ts` is the server entry and `src/start.ts` configures TanStack
Start middleware. The previous `frontend/` + `backend/` monorepo structure is
stale and does not match the current repository.

## Source-backed stack

- React and TypeScript.
- TanStack Start, TanStack Router, and Vite.
- Tailwind CSS and UI components.
- Firebase client integration.
- Nitro/Vinxi-style build configuration.

## Local setup

```powershell
npm ci
npm run dev
```

The actual development command is `vite dev` from the repository root.

## Current Verification Status

Build, test, live Firebase, and deployment claims are unverified in this audit.

No `npm run build`, `npm run lint`, preview, Firebase, or live deployment check
is claimed as passed here.

## Repository distinction

- `FindBack` is the Android application repository.
- `FindBack-Official` is the web landing/showcase repository.

They should not be described as the same application or repository.

## Environment variables

The repository contains `.env.example` with Firebase client variable names.
No secret values are included here.
