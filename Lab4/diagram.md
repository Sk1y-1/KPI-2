```mermaid
flowchart TB
    classDef gl fill:#fff4e5,stroke:#c77700,color:#000
    classDef rs fill:#e8f1ff,stroke:#2b6cb0,color:#000
    classDef sq fill:#f3e8ff,stroke:#7e3fb8,color:#000
    classDef ui fill:#e6f7ec,stroke:#2f855a,color:#000
    classDef st fill:#ffe8e8,stroke:#c53030,color:#000
    classDef bar fill:#000,stroke:#000,color:#000
    classDef fin fill:#fff,stroke:#000,stroke-width:3px,color:#000

 START((" ")):::fin
    G1["GameLoop: забіг триває"]:::gl
    G2["GameLoop: визначити причину<br/>PlayerDied, ManualExit або LastWaveCleared"]:::gl
    R1["RunService: finishRun, отримати killCounts"]:::rs
    R2["RunService: DB.begin"]:::rs
    R3["RunService: closeSession"]:::rs
    R4["RunService: addExperience"]:::rs
    R5["RunService: розблокування навичок<br/>elite або boss без запису Bestiary"]:::rs
    R6["RunService: оновлення Bestiary"]:::rs
    D1{"Усі записи успішні?"}:::rs

    R7["RunService: DB.commit"]:::rs
    F1[" "]:::bar
    U1["UI: showSummary"]:::ui
    U4["Гравець: бачить підсумок"]:::ui
    D6{"cloud_sync_enabled?"}:::rs
    C4["Хмару пропущено"]:::rs
    C0["RunService: readProgress, listByPlayer"]:::rs
    C1["RunService: uploadProgress, таймер 5 с"]:::rs
    S1["Steam: прийняти прогрес"]:::st
    D5{"ack за 5 с?"}:::rs
    C2["RunService: setCloudSyncPending false"]:::rs
    C3["RunService: cancel, setCloudSyncPending true"]:::rs
    J1[" "]:::bar
    R9["RunService: повернути RunOutcome"]:::rs
    G3["GameLoop: повернути гравця в меню"]:::gl
    ENDOK((" ")):::fin

    R8["RunService: DB.rollback"]:::rs
    Q1["SaveQueue: enqueue, attempts = 0"]:::sq
    D2{"Чергу записано?"}:::sq
    U3["UI: showError, результат втрачено"]:::ui
    ENDLOST((" ")):::fin
    U2["UI: showSummary, результат у черзі"]:::ui
    Q2["SaveQueue: очікування наступного запуску"]:::sq
    Q0["GameLauncher: retryPending"]:::gl
    Q3["RetryService: listRetryable, записи з attempts менше 3"]:::sq
    RA["RunService: applyResult, begin, запис, Bestiary, розблокування"]:::rs
    D3{"Запис успішний?"}:::rs
    RB["RunService: rollback<br/>RetryService: registerFailure, attempts + 1"]:::rs
    D4{"attempts менше 3?"}:::sq
    U5["UI: showError, результат лишається в черзі"]:::ui
    ENDFAIL((" ")):::fin

    START --> G1 --> G2
    G2 -. "finishRun" .-> R1
    R1 --> R2 --> R3 --> R4 --> R5 --> R6 --> D1
    D1 -- "так" --> R7
    D1 -- "DBWriteError" --> R8

    R7 --> F1
    F1 --> U1
    F1 --> D6
    U1 -. "підсумок" .-> U4
    U4 --> J1
    D6 -- "так" --> C0
    C0 --> C1
    D6 -- "ні" --> C4
    C4 --> J1
    C1 -. "uploadProgress" .-> S1
    S1 -. "ack" .-> D5
    D5 -- "так" --> C2
    D5 -- "ні, таймер" --> C3
    C2 --> J1
    C3 --> J1
    J1 --> R9
    R9 -. "RunOutcome, відповідь finishRun" .-> G3
    G3 --> ENDOK

    R8 -. "enqueue" .-> Q1
    Q1 --> D2
    D2 -- "ні" --> U3
    U3 --> ENDLOST
    D2 -- "так" --> U2
    U2 -. "showSummary" .-> Q2
    Q2 -. "запуск гри" .-> Q0
    Q0 -. "retryPending" .-> Q3
    Q3 -. "applyResult" .-> RA
    RA --> D3
    D3 -- "так, commit" --> R9
    D3 -- "ні" --> RB
    RB --> D4
    D4 -- "так" --> Q2
    D4 -- "ні, третя помилка" --> U5
    U5 --> ENDFAIL
```
