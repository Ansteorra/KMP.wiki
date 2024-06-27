This plugin is still in development

```mermaid
erDiagram
   Domains ||--o{ Awards : uses
   Levels ||--o{ Awards : uses
   Branches ||--o{ Awards : uses
   Awards ||--o{ Award_Recommendations : uses
   Branches ||--o{ Award_Recommendations : uses
   Award_Events ||--o{ Award_Recommendations : uses
   Members ||--o{ Award_Recommendations : contains
```