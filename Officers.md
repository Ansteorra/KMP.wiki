The Officers Plugin helps manage and maintain a healthy roster of a kingdom's officers.  The system can help report and find vacancies along with make clear when an officers warrant ends or expires.  

It also helps the members by building a resume of offices a member has held over time.

```mermaid
erDiagram
   Departments ||--o{ Offices : contains
   Offices }o--|| Roles : uses
   Offices ||--o{ Officers : contains
   Officers }o--|| Branches : contains
   Member ||--o{ Officers : contains
```


### Pages
* Config / Departments
* Config / Offices
* Reports / Dept. Officer Roster

### Details added to views
* Branch: List of required offices and current officer (if there is one)

### Tabs that show activity data
* Member View: Offices Tab
* Branch: Officers Tab

### Other Integrations
* No other integrations

## Departments
![image](https://github.com/Ansteorra/KMP/assets/308604/3588820e-607e-4705-8cb0-bc055d9e2c0a)
Departments are a used to group officers into logical groups.

Fields:
* Name: Required to be unique
* List of Offices: List of Offices associated with the Department.

## Offices
![image](https://github.com/Ansteorra/KMP/assets/308604/e133f757-ab90-44c6-98bb-23d7de537ef4)
Offices are the various jobs that need to be tracked and managed in a kingdom

Fields:
* Name: Name of the Office
* Department: The department the office is associated to
* Term: The default number of years an Office is expected to be held
* Required: flag for if the office is required (shows up on branch details when required)
* Skip Report: by default an officers report is the same office one level up in the branch hierarchy.  Skip Reporting means that if there is not currently an officer assigned the report will skip until it finds an officer assigned or will use the kingdom office.
* Warrant: Flag used for reporting if the office requires a warrant or not
* One Per Branch: Flag to limit assigning more than 1 of these offices to each branch
* Deputy To: who the office is a deputy to if they are a deputy. 
* Grants Role: The role a member is granted while they are active in the office.

## Assigning an Officer
![image](https://github.com/Ansteorra/KMP/assets/308604/e2b0689d-1bca-41bb-8153-09a711580503)

To assign an officer go to the Branch for which the officer will be volunteering and click the "Assign Officer Button". Once you have picked the office, look up the member and then set the start date. (An unset start date will start the officer today).

If the office is "One per Branch" the current office holder's end date will be set to the start date of the new officer. 

## Assigning a Deputy
![image](https://github.com/Ansteorra/KMP/assets/308604/b3f2e2d6-e1cb-4e8b-b4b4-7afba20bc013)
Deputies are the same as officers except a few extra fields are shown. First off a Deputy can have a description to help delineate their responsibilities. Deputies also have both start and end dates as many deputies are short run offices (like an Event Steward who's deputy responsibilities ends shortly after an event.)