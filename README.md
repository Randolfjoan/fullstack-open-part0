# Full Stack Open — Part 0: Fundamentals of Web Apps

Solutions for **Part 0** of the [Full Stack Open](https://fullstackopen.com/en/part0) course by the University of Helsinki.

## Repository Index

| Document | Description |
|---|---|
| [`part0/README.md`](./part0/README.md) | Part 0 delivery notes, submission workflow, and roles |
| [`part0/exercise-0.4-new-note.md`](./part0/exercise-0.4-new-note.md) | **Exercise 0.4** — New note in the traditional web app (`POST` + `302` full reload) |
| [`part0/exercise-0.5-spa-diagram.md`](./part0/exercise-0.5-spa-diagram.md) | **Exercise 0.5** — Initial load of the Single Page Application (`/exampleapp/spa`) |
| [`part0/exercise-0.6-new-note-spa.md`](./part0/exercise-0.6-new-note-spa.md) | **Exercise 0.6** — Creating a new note in the SPA (`POST` JSON + `201 Created`, no reload) |

## Technical Summary: Traditional HTTP vs. SPA

- **Traditional flow (0.4):** Form submission triggers a native browser `POST` (`application/x-www-form-urlencoded`) to `/exampleapp/new_note`. The server responds with `302 Found`, causing the browser to discard the page state and re-request the HTML document, stylesheet, script, and JSON data.
- **Single Page Application flow (0.5 & 0.6):** After the initial shell load (`spa`, `main.css`, `spa.js`, `data.json`), client-side JavaScript intercepts form submissions (`e.preventDefault()`), updates local state and the DOM directly, and communicates with the server via asynchronous JSON requests (`/exampleapp/new_note_spa` returning `201 Created`) without reloading the page.

## Flow Comparison

| Aspect | 0.4 — New Note (Traditional) | 0.5 — SPA Load | 0.6 — New Note (SPA) |
|---|---|---|---|
| **Trigger** | HTML `<form>` submit | Page navigation to `/exampleapp/spa` | JS `onsubmit` + `e.preventDefault()` |
| **Primary Request** | `POST /exampleapp/new_note` | `GET /exampleapp/spa` | `POST /exampleapp/new_note_spa` |
| **Request `Content-Type`** | `application/x-www-form-urlencoded` | N/A (`GET`) | `application/json` |
| **Primary Response** | `302 Found` (`Location: /exampleapp/notes`) | `200 OK` (HTML shell) | `201 Created` (`{"message":"note created"}`) |
| **Follow-up Requests** | `GET /notes`, `/main.css`, `/main.js`, `/data.json` | `GET /main.css`, `/spa.js`, `/data.json` | None |
| **Page Reload** | Yes (full reload) | Initial load only | No (DOM updated in-place via `redrawNotes()`) |
