# Decisions

Short log of design decisions, newest first.

## 2027-01-01 — Whiteboards (proposed)

Spec: `docs/superpowers/specs/2027-01-01-whiteboards-design.md`

- **Build into Chaos Dimension, not a separate app.** Hosting, login and database already exist, and agents can reach whiteboards over MCP later.
- **Excalidraw over tldraw.** Excalidraw is MIT; tldraw needs a license key in production.
- **No multiplayer.** Whiteboards are personal, so a sync server isn't worth running.
- **Always private in v1**, even on a public workstream.
- **Version check on save.** A stale tab gets a conflict instead of overwriting newer work.
