TBD

```mermaid
erDiagram
   Departments ||--o{ Offices : contains
   Offices }o--|| Roles : uses
   Offices ||--o{ Officers : contains
   Officers }o--|| Branches : contains
   Member ||--o{ Officers : contains
```


Pages
Config / Activity Groups
Config / Activities
Members / [member sca name] / My Auth Queue
Members / Members / Auth Queues
Reports / Activity Authorizations

Tabs that show activity data
Member View: Activities Tab
Permissions: Activities Tab
Other Integrations
The Member card has data injected from the Activities plugin