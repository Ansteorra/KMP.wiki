This plugin is still in development

```mermaid
erDiagram
    awards_awards {
        text badge 
        int branch_id FK 
        text charter 
        datetime created 
        int created_by 
        datetime deleted 
        text description 
        int domain_id FK 
        int id PK 
        text insignia 
        int level_id FK 
        datetime modified 
        int modified_by 
        varchar name UK 
    }

    awards_domains {
        datetime created 
        int created_by 
        datetime deleted 
        int id PK 
        datetime modified 
        int modified_by 
        varchar name UK 
    }

    awards_events {
        int branch_id FK 
        datetime created 
        int created_by 
        datetime deleted 
        varchar description 
        datetime end_date 
        int id PK 
        datetime modified 
        int modified_by 
        varchar name 
        datetime start_date 
    }

    awards_levels {
        datetime created 
        int created_by 
        datetime deleted 
        int id PK 
        datetime modified 
        int modified_by 
        varchar name UK 
        int progression_order 
    }

    awards_recommendations {
        int award_id FK 
        int branch_id FK 
        varchar contact_email 
        varchar contact_number 
        datetime created 
        int created_by 
        datetime deleted 
        int id PK 
        int member_id FK 
        varchar member_sca_name 
        datetime modified 
        int modified_by 
        text reason 
        int requester_id FK 
        varchar requester_sca_name 
        int stack_rank 
        varchar status 
        datetime status_date 
    }

    awards_recommendations_events {
        int event_id FK 
        int id PK 
        int recommendation_id FK 
    }

    awards_awards }o--|| awards_domains : "domain_id"
    awards_awards }o--|| awards_levels : "level_id"
    awards_awards }o--|| branches : "branch_id"
    awards_recommendations }o--|| awards_awards : "award_id"
    awards_events }o--|| branches : "branch_id"
    awards_recommendations_events }o--|| awards_events : "event_id"
    awards_recommendations }o--|| branches : "branch_id"
    awards_recommendations }o--|| members : "member_id"
    awards_recommendations }o--|| members : "requester_id"
    awards_recommendations_events }o--|| awards_recommendations : "recommendation_id"
```