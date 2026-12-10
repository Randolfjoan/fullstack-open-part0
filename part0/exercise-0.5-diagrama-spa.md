sequenceDiagram
    participant browser as Navegador
    participant server as Servidor

    browser->>server: GET /spa
    activate server
    server-->>browser: Documento HTML (index.html de la version SPA)
    deactivate server
    browser->>server: GET /spa.css
    activate server
    server-->>browser: La hoja de estilos css
    deactivate server
    browser->>server: GET /spa.js
    activate server
    server-->>browser: El JavaScript de la version SPA
    deactivate server
    Note right of browser: El navegador ejecuta el JavaScript descargado
    browser->>server: GET /data.json
    activate server
    server-->>browser: [{ "content": "HTML is easy", "date": "2023-1-1" }, ...]
    deactivate server
    Note right of browser: La SPA pide los datos con fetch/XHR y renderiza la
    Note right of browser: lista en el DOM; la pagina NO se recarga nunca
    Note right of browser: el servidor ya no genera el HTML de las notas:
    Note right of browser: eso es lo que distingue esta version de la
    Note right of browser: "aplicacion web tradicional" del ejercicio 0.4
