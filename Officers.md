TBD

```mermaid
erDiagram
   Departments ||--o{ Offices : contains
   Offices }o--|| Roles : uses
   Activities ||--o{ Authorizations : contains
   Members ||--o{ Authorizations : contains
   Authorizations ||--o{ Authorization_Approvals: contains
```