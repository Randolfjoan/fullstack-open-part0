sequenceDiagram
    participant browser as Browser
    participant server as Server

    browser->>server: POST /new_note_spa (Content-type: application/json)
    activate server
    Note right of browser: El usuario escribe en el campo de texto y pulsa "Save".
    Note right of browser: La SPA intercepta el submit, evita la recarga
    Note right of browser: completa y serializa { content, date } a JSON
    Note right of browser: y lo envia con xhttpForPost.open('POST', '/new_note_spa', true)
    server->>server: Note: el servidor guarda la nota en data.json
    server-->>browser: 201 Created
    deactivate server
    Note right of browser: El callback de la SPA se ejecuta con la respuesta
    Note right of browser: and updates the state in the DOM, without reloading the page
    browser->>server: GET /data.json
    activate server
    server-->>browser: [{ "content": "HTML is easy", "date": "2023-1-1" }, ...]
    deactivate server
    Note right of browser: El navegador vuelve a pedir los datos y renderiza
    Note right of browser: the list already with the new note; the page does not reload
