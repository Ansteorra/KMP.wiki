
![image](https://github.com/Ansteorra/KMP/assets/308604/a27b0b2d-e077-4d58-90b0-576769cb92a3)


App Settings are used to store application-wide settings that are not user-specific and are not stored in the configuration file. These settings are stored in the database and can be changed by admins at runtime.

Settings will be injected by the application into the database with initial settings so please check here if you see unusual behavior.

All settings are strings and are stored in the database as strings. The application will convert the string to the appropriate data type as needed. For true/false settings, use 'yes' or 'no' as the value.

# Data Model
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

```

# Special Settings
## KMP.BranchInitRun

This setting is used to determine if the system has rebuilt the branch hierarchy after a database rebuild. Setting this to 'recovered' will prevent the system from attempting to rebuild the branch hierarchy again.

## KMP.*

These settings are used to drive the Kingdom Management Portal site wide behaviors, like the name of the site, kingdom, and other site wide feature flags.

## Plugins.*.Active

These settings are feature flags to enable or disable properly developed plugins. A plugin will be considered active if the value is `yes` (all lower case) any other value the plugin will be considered inactive.

## Activity.*
Display and behavior settings that impacts aspects of authorizations and activities.

## Member.*
Display and behavior settings that impacts aspects of member management.

### Member.AdditionalInfo
A list of fields that can be added to the member page by adding settings with the prefix **Member.AdditionalInfo.**, followed by the name. The value should be the name of the field. The field will be added to the additional_info field of the member.

_Example: **Member.AdditionalInfo.Wiki_Page** = text will add a field to the additional_info field of the member called **Wiki_Page**._

**App Setting Value**
The value used to construct your field is made up of three parts that are pipe delimited. 

* Field Type: See Below
* Field Permissions:
  - [null]: visible to members but not editable by members
  - user: members can edit these fields for their own accounts
  - manager_only: this field is NOT visible at all to a member unless they have "manage members" permissions
* Field Public Visibility:
  - [null]: Not accessible without being authenticated (either as the user or someone who can manage members
  - public: Field can be accessed by the member id via a JSON call (used by the award rec forms for example)
  - 

**Field Types**
|App Setting Value| UI element in|
|-----------------|--------------|
|text|Text field|
|date|Date Field|
|number|Numeric Field|
|bool|Switch|
|select|Dropdown|

*select splits on a `:` and takes a comma separated list of options

**Examples**
|Example|Field Displayed|Option List|Visibility|JSON Access|Editablity|
|-------|---------------|-----------|----------|-----------|----------|
|text|Text Field|None|All|No|Editable by Managers|
|text\|\|public|Text Field|None|All|JSON|Editable by Managers|
|text\|user|Text FIeld|None|All|No|Editble by Users and Managers|
|bool\|manager_only|Bootstrap Switch|None|Only Managers|No|Editable by Managers|
|select:yes,no,maybe|Dropdown|yes, no, maybe|All|No|Editable by Managers|
|select:yes,no,maybe\|\|public|Dropdown|yes, no, maybe|All|yes|Editable by Managers|
|select:yes,no,maybe\|user|Dropdown|yes, no, maybe|All|No|Editble by Users and Managers|  
|select:yes,no,maybe\|user\|public|Dropdown|yes, no, maybe|All|Yes|Editble by Users and Managers|  



### Member.ExternalLink.*
A list of External Links can be added to the member page by adding settings with the prefix **Member.ExternalLink.**, followed by the name. The value should be the URL to the external link but you can use {{path->to->data}} to replace parts of the URL with member data.

_Example: **Member.ExternalLink.Wiki** = https://wiki.ansteorra.org/{{additional_info->wiki_page}} will replace {{additional_info->wiki_page}} with the value of the wiki_page field in the additional_info of the member._

These links may be used on public facing features like award recommendations lookups.

### Member.PrivateExternalLink.*
A list of External Links that are only visible to authorized users (the member, and member managers) can be added to the member page by adding settings with the prefix **Member.PrivateExternalLink.**, followed by the name. The value should be the URL to the external link but you can use {{path->to->data}} to replace parts of the URL with member data.

_Example: **Member.PrivateExternalLink.Wiki** = https://private_service.ansteorra.org/{{additional_info->private_service_id}} will replace {{additional_info->private_service_id}} with the value of the private_service_id field in the additional_info of the member._

These links are only visible to authenticated users who have the permission to view a member record or a screen that shows member data.
