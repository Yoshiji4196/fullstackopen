```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: Client types new note and hits "Save"
    Note right of browser: Browser uses notes.push() to update html on the page and redraws page

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    server->>server: Server saves new note to data.json
    server-->>browser: Server Returns 201 Status
    deactivate server
    
```
