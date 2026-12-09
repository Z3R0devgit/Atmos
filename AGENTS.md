# AGENTS.md

Instructions for AI coding agents working on **Atmos** (`app.cartertaylor.my-app`), a JavaScript application for the BUSY Bar. See [README.md](./README.md) for the build and packaging overview.

The app runs on the BUSY Bar in its embedded JavaScript runtime. It is not Node.js and is not a browser application.

## Project conventions

- The source entry point is `src/main.ts` and must remain compatible with the BUSY Bar runtime.
- Preserve the existing app ID `app.cartertaylor.my-app` unless this is an explicitly coordinated breaking release.
- Use strict TypeScript and run `npm run typecheck` and `npm run build` after changes.
- Keep all display element IDs stable.
- Catch and report network, display, timer, input, and storage failures.
- Avoid large payloads, frequent polling, unbounded caches, and heavy dependencies.
- Do not edit files in `dist/`; it is generated output.

## Before finishing

- [ ] Run `npm ci`
- [ ] Run `npm run typecheck`
- [ ] Run `npm run build`
- [ ] Verify the existing app ID and version
- [ ] Test clock, weather, city search, and quit paths
- [ ] Confirm no interval or input listener leaks remain
