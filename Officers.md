TBD

```mermaid
erDiagram
   Departments ||--o{ Offices : contains
   Offices }o--|| Roles : uses
   Offices ||--o{ Officers : contains
   Officers }o--|| Branches : contains
   Member ||--o{ Officers : contains
```