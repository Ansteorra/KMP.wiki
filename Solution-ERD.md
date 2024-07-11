### Core ERD

Below is an ERD of the core tables, As you build a plugin you can reference these tables from your code or make relationships with these tables in your migration.  However do not change these tables.. If you make a relationship, the direction of the FK should be an update to your table schema to FK these tables and not the other way around.  

```mermaid
erDiagram
    app_settings {
        datetime created 
        int created_by 
        int id PK 
        datetime modified 
        int modified_by 
        varchar name UK 
        varchar value 
    }

    branches {
        datetime created 
        int created_by 
        datetime deleted 
        int id PK 
        int lft 
        varchar location 
        datetime modified 
        int modified_by 
        varchar name UK 
        int parent_id FK 
        int rght 
    }

    member_roles {
        int approver_id FK 
        datetime created 
        int created_by 
        datetime expires_on 
        int granting_id 
        varchar granting_model 
        int id PK 
        int member_id FK 
        datetime modified 
        int modified_by 
        int revoker_id 
        int role_id FK 
        datetime start_on 
    }

    members {
        longtext additional_info 
        date background_check_expires_on 
        int birth_month 
        int birth_year 
        int branch_id FK 
        varchar city 
        datetime created 
        int created_by 
        datetime deleted 
        varchar email_address UK 
        int failed_login_attempts 
        varchar first_name 
        int id PK 
        datetime last_failed_login 
        datetime last_login 
        varchar last_name 
        varchar membership_card_path 
        date membership_expires_on 
        varchar membership_number 
        varchar middle_name 
        varchar mobile_card_token 
        datetime modified 
        int modified_by 
        int parent_id 
        varchar password 
        varchar password_token 
        datetime password_token_expires_on 
        varchar phone_number 
        varchar sca_name 
        varchar state 
        varchar status 
        varchar street_address 
        int verified_by 
        datetime verified_date 
        varchar zip 
    }

    notes {
        int author_id 
        text body 
        timestamp created 
        int id PK 
        tinyint private 
        varchar subject 
        int topic_id 
        varchar topic_model 
    }

    permissions {
        datetime created 
        int created_by 
        datetime deleted 
        int id PK 
        tinyint is_super_user 
        tinyint is_system 
        datetime modified 
        int modified_by 
        varchar name UK 
        tinyint require_active_background_check 
        tinyint require_active_membership 
        int require_min_age 
        tinyint requires_warrant 
    }

    roles {
        datetime created 
        int created_by 
        datetime deleted 
        int id PK 
        datetime modified 
        int modified_by 
        varchar name UK 
    }

    roles_permissions {
        timestamp created 
        int created_by 
        int id PK 
        int permission_id FK 
        int role_id FK 
    }
    branches }o--|| branches : "parent_id"
    members }o--|| branches : "branch_id"
    member_roles }o--|| members : "approver_id"
    member_roles }o--|| members : "member_id"
    member_roles }o--|| roles : "role_id"
    roles_permissions }o--|| permissions : "permission_id"
    roles_permissions }o--|| roles : "role_id"
```



### ERD of Core + Standard Plugins
This is what the ERD looks like when you include all of the Plugins that ship with the base package including Activities, Awards & Officers.

```mermaid
erDiagram
    activities_activities {
        int activity_group_id FK 
        datetime created 
        int created_by 
        datetime deleted 
        int grants_role_id 
        int id PK 
        int maximum_age 
        int minimum_age 
        datetime modified 
        int modified_by 
        varchar name UK 
        int num_required_authorizors 
        int num_required_renewers 
        int permission_id FK 
        int term_length 
    }

    activities_activity_groups {
        datetime created 
        int created_by 
        datetime deleted 
        int id PK 
        datetime modified 
        int modified_by 
        varchar name UK 
    }

    activities_authorization_approvals {
        tinyint approved 
        int approver_id FK 
        varchar approver_notes 
        int authorization_id FK 
        varchar authorization_token 
        int id PK 
        datetime requested_on 
        datetime responded_on 
    }

    activities_authorizations {
        int activity_id FK 
        int approval_count 
        timestamp created 
        datetime expires_on 
        int granted_member_role_id FK 
        int id PK 
        tinyint is_renewal 
        int member_id FK 
        varchar revoked_reason 
        int revoker_id 
        datetime start_on 
        varchar status 
    }

    activities_phinxlog {
        tinyint breakpoint 
        timestamp end_time 
        varchar migration_name 
        timestamp start_time 
        bigint version PK 
    }

    app_settings {
        datetime created 
        int created_by 
        int id PK 
        datetime modified 
        int modified_by 
        varchar name UK 
        varchar value 
    }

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
        varchar call_into_court 
        varchar contact_email 
        varchar contact_number 
        varchar court_availability 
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

    branches {
        datetime created 
        int created_by 
        datetime deleted 
        int id PK 
        int lft 
        varchar location 
        datetime modified 
        int modified_by 
        varchar name UK 
        int parent_id FK 
        int rght 
    }

    member_roles {
        int approver_id FK 
        datetime created 
        int created_by 
        datetime expires_on 
        int granting_id 
        varchar granting_model 
        int id PK 
        int member_id FK 
        datetime modified 
        int modified_by 
        int revoker_id 
        int role_id FK 
        datetime start_on 
    }

    members {
        longtext additional_info 
        date background_check_expires_on 
        int birth_month 
        int birth_year 
        int branch_id FK 
        varchar city 
        datetime created 
        int created_by 
        datetime deleted 
        varchar email_address UK 
        int failed_login_attempts 
        varchar first_name 
        int id PK 
        datetime last_failed_login 
        datetime last_login 
        varchar last_name 
        varchar membership_card_path 
        date membership_expires_on 
        varchar membership_number 
        varchar middle_name 
        varchar mobile_card_token 
        datetime modified 
        int modified_by 
        int parent_id 
        varchar password 
        varchar password_token 
        datetime password_token_expires_on 
        varchar phone_number 
        varchar sca_name 
        varchar state 
        varchar status 
        varchar street_address 
        int verified_by 
        datetime verified_date 
        varchar zip 
    }

    notes {
        int author_id 
        text body 
        timestamp created 
        int id PK 
        tinyint private 
        varchar subject 
        int topic_id 
        varchar topic_model 
    }

    officers_departments {
        datetime created 
        int created_by 
        datetime deleted 
        int id PK 
        datetime modified 
        int modified_by 
        varchar name UK 
    }

    officers_officers {
        datetime approval_date 
        int approver_id 
        int branch_id FK 
        datetime created 
        int created_by 
        varchar deputy_description 
        datetime expires_on 
        int granted_member_role_id 
        int id PK 
        int member_id FK 
        datetime modified 
        int modified_by 
        int office_id FK 
        int reports_to_branch_id FK 
        int reports_to_office_id FK 
        varchar revoked_reason 
        int revoker_id 
        datetime start_on 
        varchar status 
    }

    officers_offices {
        tinyint can_skip_report 
        datetime created 
        int created_by 
        datetime deleted 
        int department_id FK 
        int deputy_to_id FK 
        int grants_role_id FK 
        int id PK 
        tinyint kingdom_only 
        datetime modified 
        int modified_by 
        varchar name UK 
        tinyint only_one_per_branch 
        tinyint required_office 
        tinyint requires_warrant 
        int term_length 
    }

    permissions {
        datetime created 
        int created_by 
        datetime deleted 
        int id PK 
        tinyint is_super_user 
        tinyint is_system 
        datetime modified 
        int modified_by 
        varchar name UK 
        tinyint require_active_background_check 
        tinyint require_active_membership 
        int require_min_age 
        tinyint requires_warrant 
    }

    roles {
        datetime created 
        int created_by 
        datetime deleted 
        int id PK 
        tinyint is_system 
        datetime modified 
        int modified_by 
        varchar name UK 
    }

    roles_permissions {
        timestamp created 
        int created_by 
        int id PK 
        int permission_id FK 
        int role_id FK 
    }

    activities_activities }o--|| activities_activity_groups : "activity_group_id"
    activities_activities }o--|| permissions : "permission_id"
    activities_authorizations }o--|| activities_activities : "activity_id"
    activities_authorization_approvals }o--|| activities_authorizations : "authorization_id"
    activities_authorization_approvals }o--|| members : "approver_id"
    activities_authorizations }o--|| member_roles : "granted_member_role_id"
    activities_authorizations }o--|| members : "member_id"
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
    branches }o--|| branches : "parent_id"
    members }o--|| branches : "branch_id"
    officers_officers }o--|| branches : "branch_id"
    officers_officers }o--|| branches : "reports_to_branch_id"
    member_roles }o--|| members : "approver_id"
    member_roles }o--|| members : "member_id"
    member_roles }o--|| roles : "role_id"
    officers_officers }o--|| members : "member_id"
    officers_offices }o--|| officers_departments : "department_id"
    officers_officers }o--|| officers_offices : "office_id"
    officers_officers }o--|| officers_offices : "reports_to_office_id"
    officers_offices }o--|| officers_offices : "deputy_to_id"
    officers_offices }o--|| roles : "grants_role_id"
    roles_permissions }o--|| permissions : "permission_id"
    roles_permissions }o--|| roles : "role_id"
```