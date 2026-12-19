# Exercise 0.5 — Single Page Application (SPA) Load

Sequence diagram of loading the Single Page Application version of the Full Stack Open notes app (`https://studies.cs.helsinki.fi/exampleapp/spa`).

- **Browser role:** Requests the minimal HTML shell, CSS stylesheet, and SPA script (`spa.js`), then executes `spa.js` to fetch `data.json` asynchronously and render the notes list dynamically into the DOM.
- **Server role:** Serves the static HTML shell, stylesheet, JavaScript bundle, and JSON data without embedding rendered note items in the HTML response.

```mermaid
sequenceDiagram
    participant browser as Browser
    participant server as Server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa
    activate server
    server-->>browser: 200 OK (HTML shell document with empty notes container)
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: 200 OK (text/css stylesheet)
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa.js
    activate server
    server-->>browser: 200 OK (application/javascript)
    deactivate server

    Note right of browser: Browser executes spa.js, attaches the form submit handler, and requests notes JSON

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: 200 OK (application/json: [{ "content": "HTML is easy", "date": "2023-1-1" }, ...])
    deactivate server

    Note right of browser: Browser runs the XHR callback, parses JSON, and renders the notes list in the DOM without full-page reloads
```
