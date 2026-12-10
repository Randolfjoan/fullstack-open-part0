sequenceDiagram
    participant browser as Browser
    participant server as Server

    browser->>server: GET /spa
    activate server
    server-->>browser: HTML document (the SPA version of index.html)
    deactivate server
    browser->>server: GET /spa.css
    activate server
    server-->>browser: The css stylesheet
    deactivate server
    browser->>server: GET /spa.js
    activate server
    server-->>browser: The JavaScript of the SPA version
    deactivate server
    Note right of browser: The browser runs the downloaded JavaScript
    browser->>server: GET /data.json
    activate server
    server-->>browser: [{ "content": "HTML is easy", "date": "2023-1-1" }, ...]
    deactivate server
    Note right of browser: The SPA requests the data with fetch/XHR and renders the
    Note right of browser: list in the DOM; the page NEVER reloads
    Note right of browser: the server no longer generates the HTML of the notes:
    Note right of browser: that is what distinguishes this version from the
    Note right of browser: "traditional web application" of exercise 0.4
