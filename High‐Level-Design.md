# Browsing Events - User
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
### Core Mechanism (Asynchronous Data Sync): 
The system pulls data from the NYC Open Data API via an hourly Cron Job. It uses incremental synchronization strategy by comparing local records with the API data, writing only the newly inserted and updated records back to SQLite. This avoids full overwrites and improves efficiency.

### User Browsing Flow: 
When a user opens the landing page, the Frontend sends a GET/ request. Django queries SQLite for the newest events, renders them into an HTML page, and returns it to the Frontend for display.

# Searching Events - User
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
### Core Mechanism (Two-Stage Retrieval): Supports combined queries of keywords and multiple filters.
* **Stage 1 (Keyword):** The user submits a keyword. The Frontend sends GET/events?search={keyword}, and the backend executes a matching query in SQLite.

* **Stage 2 (Filters):** The user selects filters (date, category, etc.). The Frontend sends a new request with combined parameters GET/events?search={keyword}&filters={...}. The backend executes a joint query and returns the refined results.

# Why we use UML
### Why we chose Sequence Diagrams:
Sequence diagrams clearly show the time order of actions between components (Frontend, Django, SQLite, External API). They show the difference between user requests and background Cron Jobs. They also help the team agree on API paths and JSON data before coding.

### Why we did not choose other UML diagrams:
* **Class Diagram**: In High Level Design, data fields are not final. Drawing it now might limit future changes.

* **Activity Diagram:** The data comparison logic in Figure 1 is simple enough for now. If the logic gets complex later (like handling API data conflicts), we will add an Activity Diagram in the next Sprint.