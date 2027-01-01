# Whiteboards — Design

Status: draft, awaiting review

## Context

Chaos Dimension holds tasks and specs, but there is nowhere to sketch. This adds private, freehand whiteboards: as many as you like, saved to your account and available on any device you log in from.

It embeds [Excalidraw](https://github.com/excalidraw/excalidraw) (MIT) and reuses the existing Vercel, Neon and login setup. It needs no new service.

They are called **whiteboards** everywhere in code and UI, because "board" already means the kanban and the public ledger.

## Scope

**In v1:** create, rename, open and delete whiteboards; optionally attach one to a workstream; autosave; pasted images up to a size limit.

**Not in v1:** live multiplayer, public sharing, MCP tools, revision history, thumbnails, the demo landing.

## Dependency

`@excalidraw/excalidraw`, pinned to exactly `0.18.1`. Its peer range includes our React 18.

Findings from a trial build against this repo:

| Finding | Consequence |
|---|---|
| Lazy-loaded, the main bundle went from 95.2 to 96.0 kB gzipped. The editor's entry chunk is a further 186 kB, and it loads more chunks as needed. | Load the editor page with `React.lazy`. |
| `serializeAsJSON(..., 'database')` drops image data; `'local'` keeps it. | Use `'local'`, or pasted images are silently lost. |
| `onChange` fires on load, before any edit. | Compare content before saving (see Autosave). |
| The package README says fonts come from a CDN by default. | Copy `dist/prod/fonts` into the build output and set `window.EXCALIDRAW_ASSET_PATH`. |

## Data model

New `whiteboards` table in `src/db/schema.js`:

| Column | Type | Notes |
|---|---|---|
| `id` | text, primary key | cuid2, as elsewhere |
| `title` | text, not null | |
| `workstream_id` | text, nullable | |
| `scene` | jsonb, not null | Excalidraw's serialized file: elements, app state, images |
| `version` | integer, not null, default 1 | Goes up on each scene save; used to detect conflicts |
| `created_via` | text, not null, default `'ui'` | |
| `created_at`, `updated_at` | timestamp, not null | |
| `user_id` | text | Locked to NOT NULL by the migration script, as elsewhere |

Deleting a workstream sets `workstream_id` to NULL. Specs cascade, but losing a drawing because its workstream was removed would be a nasty surprise.

### Row-level security

- Add `whiteboards` to **both** `RLS_TABLES` (`scripts/migrate-multi-tenant.js`) and `RLS_REQUIRED_TABLES` (`src/lib/rlsCheck.js`).
- Do **not** add a `whiteboards_public_read` policy. A whiteboard attached to a public workstream stays private.
- Add the `workstream_id` foreign key in the migration script, guarded like the spec foreign keys.

## API

Both handlers use `withErrors`, `requireAuth` and `withUserContext`, like `api/specs`.

| Endpoint | Behavior |
|---|---|
| `GET /api/whiteboards` | List without `scene`, newest update first. Optional `?workstream=`. |
| `POST /api/whiteboards` | `{ title, workstream? }`. Creates an empty scene. |
| `GET /api/whiteboards/:id` | Full record including `scene`. |
| `PATCH /api/whiteboards/:id` | Any of `title`, `workstream`, `scene`. `scene` requires `baseVersion`. |
| `DELETE /api/whiteboards/:id` | Permanent. |

- **Conflicts:** a scene save is a single `UPDATE ... WHERE id = ? AND version = baseVersion`. If no row matches but the whiteboard exists, return 409 with the current version. Renaming doesn't change the version.
- **Validation:** `scene` must be an object with `type: 'excalidraw'` and an `elements` array. A given workstream must be found through the user's own RLS context, because foreign-key checks bypass RLS.
- **Size:** reject scenes over 4 MB with 413 and a readable message. This is meant to sit under Vercel's request body limit, understood to be 4.5 MB; confirm against the live docs before building.

## UI

**`/whiteboards`**: a list in existing `MacWindow` chrome showing title, workstream and last updated, with New, Rename and Delete. Delete asks for confirmation. Reached from the menu bar in live mode only.

**`/whiteboards/:id`**: the editor, filling the window below a slim bar with a back link, editable title, workstream picker and save status.

Both routes need the login gate. `ProtectedApp` in `src/router.jsx` always renders `App`, so let it accept children the way `OwnerOnly` does.

Static routes outrank `/:slug`, so a public workstream with the slug `whiteboards` would lose its vanity URL. Check that none exists before deploying.

### Autosave

1. On `onChange`, compare `hashElementsVersion(elements)`, the image ids and the background color with the last save. Ignore changes that are only selection, scroll or zoom.
2. Save 1.5 seconds after the last real change. Only one save runs at a time; changes made meanwhile trigger one more save afterwards.
3. Show **Saved**, **Saving…** or **Not saved** with the reason.

| Failure | Behavior |
|---|---|
| Network or 5xx | Keep the drawing on screen, retry with backoff, offer "Retry now" |
| 409 conflict | Stop autosaving. Offer "Load the newer version" or "Save mine as a copy" |
| 413 too large | Stop autosaving until the drawing changes. Suggest removing an image |
| 401 session expired | Show "Log in again in another tab, then retry" |
| Closing the tab with unsaved changes | Browser's standard leave warning |

Two changes to `src/lib/api.js` follow. Errors must carry `status`, which they currently lose. Scene saves must pass `skipAuthRedirect`, because the default redirect to `/login` would discard the unsaved drawing.

## Files touched

| Path | Change |
|---|---|
| `src/db/schema.js`, `src/db/migrations/` | `whiteboards` table and generated migration |
| `scripts/migrate-multi-tenant.js`, `src/lib/rlsCheck.js` | RLS and foreign key |
| `api/whiteboards/index.js`, `api/whiteboards/[id].js` | **New** endpoints |
| `src/lib/api.js` | Client methods, `status` on errors |
| `src/lib/whiteboardAutosave.js` | **New**: save logic, separate from React so it can be tested |
| `src/pages/Whiteboards.jsx`, `src/pages/WhiteboardEditor.jsx` | **New** pages |
| `src/router.jsx`, `src/pages/App.jsx` | Routes and menu entry |
| `package.json`, `vite.config.js` | Dependency and font copying |

## Rollout

1. On the Neon **test** branch: `db:push`, then `db:migrate-multi-tenant`, then `db:verify-rls`. Order matters: the migration expects the table to exist, and `db:push` can silently disable RLS.
2. Confirm the runtime `cd_app` role can read and write the new table.
3. Repeat on production, **with Gabe's explicit go-ahead**, before deploying the code.

## Verification

Automated:

- One user cannot list, read, update or delete another's whiteboard, or attach one to another user's workstream.
- A whiteboard on a public workstream never appears in `GET /api/public/:workstream`.
- A stale `baseVersion` returns 409 and leaves the stored scene unchanged.
- Oversized and malformed scenes are rejected.
- Deleting a workstream keeps its whiteboards, with the workstream cleared.
- Autosave: debounce, one save at a time, retry, and stopping on 409 and 413.

Manual:

1. Draw, paste an image, reload: everything is still there.
2. Open the same whiteboard in two tabs and edit both: the second save reports a conflict, and both options work.
3. Go offline, draw, reconnect: the drawing saves.
4. Let the session expire while drawing: nothing is lost after logging in from another tab.
5. Network panel: no font requests leave our domain.

## Later

- **MCP tools** so agents can read and create whiteboards. This is the main reason to build it in here.
- **File storage for images**, if the 4 MB limit gets in the way.
- **Read-only sharing**, as an explicit choice per whiteboard.

## Open questions

1. Is v1 fine without revision history? An accidental clear that autosaves can only be undone while the tab stays open.
2. Should new whiteboards start with no workstream? This spec assumes yes.
