```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    Note right of browser: Browser send json data to the server {content: "reply me !", date: "2025-08-03T07:15:32.978Z"}
    activate server
    server-->>browser: {{"message": "note created" }}
    Note left of server: Server Sends 201 created status code
    deactivate server
```