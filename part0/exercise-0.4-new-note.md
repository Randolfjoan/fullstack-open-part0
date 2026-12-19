# Exercise 0.4 — New Note (Traditional Web Application)

Sequence diagram of creating a new note in the traditional Full Stack Open example application (`https://studies.cs.helsinki.fi/exampleapp/notes`).

- **Browser role:** Submits the HTML `<form>` via a standard `POST` request (`application/x-www-form-urlencoded`), follows the server's `302 Found` redirect, reloads the full page and all static assets, and executes `main.js` to fetch `data.json` and render the updated DOM.
- **Server role:** Parses the form payload, persists the new note, responds with `302 Found` pointing to `/exampleapp/notes`, and serves each requested resource on reload.

```mermaid
sequenceDiagram
    participant browser as Browser
    participant server as Server

    Note right of browser: User types a note in the text field and clicks "Save"
    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note (Content-Type: application/x-www-form-urlencoded, body: note=...)
    activate server
    Note right of server: Server parses form payload, creates { content, date }, and stores the new note
    server-->>browser: 302 Found (Location: /exampleapp/notes)
    deactivate server

    Note right of browser: Browser follows the redirect and triggers a full page reload

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server-->>browser: 200 OK (HTML document)
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: 200 OK (text/css stylesheet)
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
    activate server
    server-->>browser: 200 OK (application/javascript)
    deactivate server

    Note right of browser: Browser executes main.js, which requests the notes JSON via XMLHttpRequest

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: 200 OK (application/json: [{ "content": "HTML is easy", "date": "2023-1-1" }, ...])
    deactivate server

    Note right of browser: Browser runs the onreadystatechange callback and renders the updated notes list to the DOM
```
