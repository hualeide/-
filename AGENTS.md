# AGENTS.md

## Cursor Cloud specific instructions

This repo is a static, client-side web app ("智慧请假" / Smart Leave Request). No build, no dependencies, no backend, no package manager — state lives entirely in browser `localStorage`.

- Run it by serving the repo root over HTTP: `python3 -m http.server 8000` (from `/workspace`), then open `http://localhost:8000/index.html`.
- No lint/test/build tooling exists.
- Flow: `index.html` (fill form → 生成假条) saves to `localStorage` and redirects to `liu.html` (rendered slip, meant for screenshot). `点我.html` just redirects to `index.html`.
- The slip page is designed for mobile width; use DevTools mobile emulation when viewing on desktop.
