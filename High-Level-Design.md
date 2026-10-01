should include at least 1 sequence diagram, and any text that would make it easier to understand. 

```mermaid

sequenceDiagram
    actor User
    participant UI as Event Explorer UI
    participant API as Event Search API
    participant NLP as NLP / Filter Service
    participant DB as Event Database

    User->>UI: Enter search / filters

    alt Natural language search
        User->>UI: "Art events in Brooklyn this weekend"
        UI->>API: Send natural-language query
        API->>NLP: Parse query
        NLP-->>API: Structured filters
        Note over NLP,API: category=Art<br/>borough=Brooklyn<br/>date=this weekend
    else Manual filters
        User->>UI: Select date, category, borough, budget
        UI->>API: Send structured filters
    end

    API->>DB: Search events using filters
    DB-->>API: Matching events
    API-->>UI: Return event results

    alt List view
        User->>UI: Select List View
        UI-->>User: Display event list
    else Calendar view
        User->>UI: Select Calendar View
        UI-->>User: Display events on calendar
    else Map view
        User->>UI: Select Map View
        UI-->>User: Display events on map
    end

    User->>UI: Select an event
    UI->>API: Request event details
    API->>DB: Get event details
    DB-->>API: Event details
    API-->>UI: Return details
    UI-->>User: Show time, description, external link

```