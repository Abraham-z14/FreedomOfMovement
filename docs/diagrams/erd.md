# Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ MOVEMENT_GOALS : owns
    USERS ||--o{ TRAINING_SESSIONS : records
    USERS ||--o{ MOVEMENT_PROGRESS : develops
    USERS ||--o{ READINESS_ASSESSMENTS : completes
    MOVEMENTS ||--o{ MOVEMENT_GOALS : targets
    MOVEMENTS ||--o{ EXERCISE_LOGS : references
    MOVEMENTS ||--o{ MOVEMENT_PROGRESS : tracks
    MOVEMENTS ||--o{ READINESS_ASSESSMENTS : evaluates
    MOVEMENTS ||--o{ MOVEMENT_PREREQUISITES : requires
    MOVEMENTS ||--o{ MOVEMENT_PREREQUISITES : satisfies
    TRAINING_SESSIONS ||--o{ EXERCISE_LOGS : contains
```
