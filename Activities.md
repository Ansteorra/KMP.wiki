Activities is a plugin that tracks and manages the process of authorizing members for the participation in various activities. The following pages and tabs are part of the Activities plugin:

```mermaid
erDiagram
   Activity_Groups ||--o{ Activities : contains
   Activities }o--|| Permissions : uses
   Activities }o--|| Roles : uses
   Activities ||--o{ Authorizations : contains
   Members ||--o{ Authorizations : contains
   Authorizations ||--o{ Authorization_Approvals: contains
```

### Pages
* Config / Activity Groups
* Config / Activities
* Members / [member sca name] / My Auth Queue
* Members / Members / Auth Queues
* Reports / Activity Authorizations

### Tabs that show activity data
* Member View: Activities Tab
* Permissions: Activities Tab

### Other Integrations
* The Member card has data injected from the Activities plugin

## Activity Groups
![image](https://github.com/Ansteorra/KMP/assets/308604/c0b2a827-bf30-43f8-9134-f8d5987534a9)
Activity Groups are a basic organization of Activities

Fields:
* Name: Must be unique
* List of Activities

## Activity
![image](https://github.com/Ansteorra/KMP/assets/308604/3bd851b0-bc53-4d0b-9654-ceaf05217221)
An Activity is something that a member can be authorized in 

Fields:
* Name: Must be unique
* Authorized By: The specific Permission that can authorize this Activity
* Grants Role: The role that that a user with this authorization has for the length of their authorization
* Length: Number of years an authorization is good for before it expires 
* Min Age: The minimum age of someone to get this authorization
* Max Age: The maximum age of someone who gets this authorization
* num. of Authorizations: The number of different people who have to approve an authorization before it is active
* num. of Renewal: The number of different people who have to approve a renewal before the current authorization is replaced with a renewed authorization.


## Authorization Workflow

```mermaid
graph TD;
    ar[Auth Request]-->ap[Approver Review];
    ap--approve-->cc[Do we need more approvals?];
    ap--deny-->no[Approval Denied with Reason];
    cc--yes-->apn[Current Approver picks next Approver]
    apn-->ap
    cc-- no -->yes[Approve and Activate]
```


