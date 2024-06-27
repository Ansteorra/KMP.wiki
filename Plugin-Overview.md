KMP uses a plugin architecture for all functionality beyond the administration of [[App Settings]], [[Membership]],[[Security]], and [[Branches]].  Plugins are able to add new pages to the solution and inject additional details, tabs, and reports.  Plugin's can directly reference any of the KMP core but the KMP core is not aware of plugins or their data. 

This approach allows kingdom's to pick and choose what functionality they want to use, and a vehicle to customize business rules and features without impacting the core KMP platform.

KMP ships with a few plugins that are fairly "flexible" however they are tailored to Ansteorran rules and regulations.

* [[Github Issue Submitter]]: Generalized plugin used to allow users to submit issues from the site.
* [[Activities]]: Plugin used to manage & support Activity & Martial Authorizations.
* [[Officers]]: The ability to track and maintain accurate officer assignments
* [[Award Recommendations]]: A system for logged and anonymous users to submit award recommendations along with a simple workflow for Royals to use to manage and review those recommendations.