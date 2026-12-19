# Exercise 0.6 — New Note in Single Page Application

Sequence diagram of creating a new note in the Single Page Application version (`https://studies.cs.helsinki.fi/exampleapp/spa`).

- **Browser role:** Intercepts form submission with `e.preventDefault()`, updates the local `notes` array and re-renders the DOM immediately via `redrawNotes()`, and sends the note as JSON via an asynchronous `XMLHttpRequest` (`POST /exampleapp/new_note_spa`) without reloading the page or re-fetching `data.json`.
- **Server role:** Parses the JSON request body, stores the new note, and responds with `201 Created` (`{"message":"note created"}`) with no `302` redirect.

```mermaid
sequenceDiagram
    participant browser as Browser
    participant server as Server

    Note right of browser: User types a note in the input field and clicks "Save"
    Note right of browser: spa.js submit handler calls e.preventDefault() to prevent default form submission and page reload
    Note right of browser: Browser builds { content, date }, appends it to local notes array, clears input, and calls redrawNotes() to update the DOM

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa (Content-Type: application/json, body: { "content": "...", "date": "..." })
    activate server
    Note right of server: Server parses JSON payload and saves the new note in memory
    server-->>browser: 201 Created (application/json: { "message": "note created" })
    deactivate server

    Note right of browser: XHR callback logs the server confirmation, no redirect, no GET /data.json, and no page reload occurs
```
