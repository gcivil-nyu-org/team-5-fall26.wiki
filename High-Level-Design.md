should include at least 1 sequence diagram, and any text that would make it easier to understand. 

```mermaid
sequenceDiagram
    autonumber

    actor User
    participant UI as Frontend
    participant Backend as Django Backend
    participant DB as SQLite Database
    participant NYC as NYC Open Data API

    %% =====================================================
    %% Hourly synchronization with NYC Open Data
    %% =====================================================
    loop Every hour
        Backend->>NYC: Request event data
        activate NYC
        NYC-->>Backend: Return events (JSON)
        deactivate NYC

        Backend->>DB: Query existing events
        activate DB
        DB-->>Backend: Existing event records
        deactivate DB

        Backend->>Backend: Compare API data with existing events

        Backend->>DB: Insert new events / update changed events
        activate DB
        DB-->>Backend: Save confirmed
        deactivate DB
    end

    %% =====================================================
    %% User visits landing page
    %% =====================================================
    User->>UI: Open landing page
    UI->>Backend: GET /
    activate Backend

    Backend->>DB: Get newest events
    activate DB
    DB-->>Backend: Event records
    deactivate DB

    Backend-->>UI: HTML page with events
    deactivate Backend

    UI-->>User: Display event listings
```

```mermaid
sequenceDiagram
    autonumber

    actor User
    participant UI as Frontend
    participant Backend as Django Backend
    participant DB as SQLite Database

    %% =====================================================
    %% User searches by keyword
    %% =====================================================
    User->>UI: Enter keyword and submit search
    UI->>Backend: GET /events?search={keyword}
    activate Backend

    Backend->>DB: Query events matching keyword
    activate DB
    DB-->>Backend: Matching events
    deactivate DB

    Backend-->>UI: Search results
    deactivate Backend
    UI-->>User: Display matching events

    %% =====================================================
    %% User refines search using filters
    %% =====================================================
    User->>UI: Select filters (date, category, location, etc.)
    UI->>Backend: GET /events?search={keyword}&filters={...}
    activate Backend

    Backend->>DB: Query events using keyword + filters
    activate DB
    DB-->>Backend: Filtered event results
    deactivate DB

    Backend-->>UI: Filtered search results
    deactivate Backend
    UI-->>User: Display refined event listings
```