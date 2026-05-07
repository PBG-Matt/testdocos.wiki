```mermaid
erDiagram
    SYSTEM ||--o{ SERVICE : exposes
    SYSTEM ||--o{ ENDPOINT : has
    SYSTEM ||--o{ DEPENDENCY : depends_on
    SYSTEM ||--o{ MONITORING_TARGET : monitored_by
    SYSTEM ||--o{ BACKUP_POLICY : protected_by
    SYSTEM }o--|| OWNER : owned_by
    SYSTEM }o--|| HOSTING_PLATFORM : hosted_on
    SYSTEM }o--|| CRITICALITY : classified_as

    HOSTING_PLATFORM ||--o{ HOST : contains
    HOST ||--o{ WORKLOAD : runs
    WORKLOAD ||--o{ SERVICE : provides
    WORKLOAD ||--o{ DATA_STORE : uses

    SERVICE ||--o{ ENDPOINT : reachable_at
    SERVICE ||--o{ DEPENDENCY : has_dependency
    SERVICE ||--o{ DATA_STORE : persists_to

    DATA_STORE ||--o{ BACKUP_POLICY : protected_by
    BACKUP_POLICY ||--o{ RESTORE_TEST : validated_by
    BACKUP_POLICY }o--|| BACKUP_REPOSITORY : writes_to

    MONITORING_TARGET }o--|| ENDPOINT : checks
    MONITORING_TARGET ||--o{ ALERT_ROUTE : alerts_to

    OWNER {
        string owner_id
        string owner_name
        string owner_type
        string contact
    }

    SYSTEM {
    }