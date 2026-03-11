```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: User writes a new note and clicks Save

    Note right of browser: The JS code adds the note to the list and rerenders the page locally

    browser->>server: POST [https://studies.cs.helsinki.fi/exampleapp/new_note_spa](https://studies.cs.helsinki.fi/exampleapp/new_note_spa)
    activate server
    Note right of browser: Sends JSON: { "content": "Hi", "date": "2026-03-11" }
    server-->>browser: HTTP 201 Created {"message":"Note Created"}
    deactivate server

    Note right of browser: Browser stays on the same page (no reload)