# Repository Guidelines

## Project Structure & Module Organization
The repository splits responsibilities across clearly defined folders. `frontend/` hosts the Next.js App Router codebase, with routes in `app/`, reusable UI in `components/`, utilities and Supabase clients in `lib/`, and static assets in `public/`. `backend/` contains Supabase-managed database artefacts and API definitions. Internal documentation lives in `memory-bank/`, while `.trae/` holds local automation scripts and can be ignored during app runtime. Production builds output to `frontend/.next/`; keep generated files out of version control.

## Build, Test, and Development Commands
Run `npm install` inside `frontend/` to install dependencies. `npm run dev` launches the local Next.js server at http://localhost:3000. Use `npm run build` to create an optimized production bundle, and `npm run start` to serve that bundle. `npm run lint` runs ESLint with the Next.js Core Web Vitals ruleset; resolve all warnings before pushing.

## Coding Style & Naming Conventions
All application code is TypeScript under `strict` mode; do not emit JS files. Follow 2-space indentation and keep imports grouped by origin, preferring named exports. React components belong in `components/` and use PascalCase names, hooks and utilities use camelCase, and route files follow `app/<segment>/page.tsx`. Leverage the `@/*` alias for internal imports. Add `"use client"` only when a component needs client-side APIs.

## Testing Guidelines
Automated testing is not yet established, so prioritise fast manual verification of authentication flows and word management. When adding tests, colocate `*.test.ts(x)` files near the code or use `frontend/__tests__/` with Jest or Vitest plus Testing Library. Keep tests deterministic and mock Supabase interactions.

## Commit & Pull Request Guidelines
Use Conventional Commits such as `feat(auth): ...` or `fix(logout): ...`, keeping each commit focused and imperative. Pull requests should summarise the change, reference related issues, include UI screenshots when the interface shifts, and confirm that `npm run lint` and `npm run build` succeed.

## Security & Configuration Tips
Store Supabase credentials in `frontend/.env.local` via `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`; never commit secrets. For privileged operations rely on server helpers marked `server-only`. Supabase Row Level Security governs data access, and admin-only areas depend on the `profiles.is_admin` flag—verify these paths whenever the schema evolves.
