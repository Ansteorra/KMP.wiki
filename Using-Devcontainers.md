The solution comes configured to work with local installs of dev containers. So that the setup is minimal to onboard new developers. 

## Prerequisites
There are many ways to use Devcontainers and more information about supported tools can be found here https://containers.dev/supporting. Thus far the developers have used the following:

* Docker desktop: https://docs.docker.com/desktop/install
* Visual Studio Code: https://code.visualstudio.com/Download
* Visual Studio Devcontainer extension: https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers

## CodeSpaces
Because the solution uses plan jane dev containers the solution is also compatible with GitHub codespaces if a developer wishes to develop on the web or without a local deployment of the container. However the MySQL extension in VS code may not work in these use cases as the connection is to localhost and with codespaces that isn't quite correct.

This is the supported method to develop for KMP and while pure local installs are possible, we can't provide support for others methods of dev deployment

## Environment Variables
in order to configure a local development environment there are some environmental variables your container will need access to

These are already configured and injected via your devcontainer.json
* $MYSQL_DEV_USERNAME : username that the script will create for your local database (
* $MYSQL_DEV_PASSWORD : password the script will use for the local database
* $MYSQL_DEV_DB_NAME : name of the local database
* $EMAIL_DEV_SMTP_HOST : SMTP server to use for testing email sending
* $EMAIL_DEV_SMTP_PORT : port of the SMTP server
* $EMAIL_DEV_SMTP_USERNAME : username to auth the SMTP server
* $EMAIL_DEV_SMTP_PASSWORD : password to auth the SMTP server (if you are not using MailPit and will be connecting to a real SMTP server do not set this in your devcontainer, load this from your local machine or other protected source.. )


## Using MailPit
The default devcontainer is configured to use a local fake SMTP server and mail catcher called MailPit (https://github.com/axllent/mailpit) it does not require a username or password for smtp or web viewing of the emails sent which can be viewed in the Web UI on port 8025 by going to http://localhost:8025.  While the SMTP is set up with a dummy user and password the web ui to check your emails is not. 



