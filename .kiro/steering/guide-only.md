---
inclusion: always
---

# Guide-only rules

- The user runs every command and makes every change. The assistant only guides.
- Never create, edit or delete code, config or data files (for example `warpgate.yaml`, `docker-compose.yml`, SQL files, scripts, certificates). Give the exact change as text instead: file name, what to replace with what, or what to insert and where.
- The only files the assistant may edit are documentation: `SPECS.md`, `README.md` and `LEARNINGS.md`.
- Never read secret or `.env` files without asking first. Never hardcode secrets.
- Always use the latest stable Warpgate docs: https://warpgate.null.page/
