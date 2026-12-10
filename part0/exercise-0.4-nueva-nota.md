sequenceDiagram
    participant browser as Navegador
    participant server as Servidor

    browser->>server: POST /new_note_spa (Content-type: application/json)
    activate server
    Note right of browser: El usuario escribe en el campo de texto y pulsa "Save"
    Note right of browser: main.js intercepta el submit (preventDefault) y
    Note right of browser: construye el objeto { content, date } y lo serializa a JSON
    server->>server: Note: xhttpForPost.open('POST', '/new_note_spa', true)
    server->>server: Note: se envia el cuerpo JSON al servidor
    server-->>browser: 201 Created
    deactivate server
    Note right of browser: El servidor responde 201 y el callback se ejecuta
    Note right of browser: la nota ya esta en data.json (el servidor la persiste)
    browser->>server: GET /data.json
    activate server
    server-->>browser: [{ "content": "HTML is easy", "date": "2023-1-1" }, ...]
    deactivate server
    Note right of browser: El navegador renderiza de nuevo la lista con la nota nueva
