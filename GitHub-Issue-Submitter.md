# Github Issue Submitter

![image](https://github.com/Ansteorra/KMP/assets/308604/670f3240-662d-4be9-b011-372987d1471f)

This is a simple plugin that is loaded onto every page allowing for users to submit feedback directly to a public github project. 

To use this plugin the following AppSettings need to be configured
* KMP.GitHub.AllowIssueSubmission: this value must be "yes" or the plugin is turned off
* KMP.GitHub.Owner: the org/person/etc that is the first part of the GitHub URL (github.com/[owner])
* KMP.GitHub.Project: The project for which you want the issues to be submitted to.

You will also need to create a Personal Access Token (https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) and configure it in your app_local.php like so:
   
 
[  'KMP' => [

        'GitHub' => [

            'Token' => 'YOUR PERSONAL ACCESS TOKEN HERE',

        ],

    ],
]

