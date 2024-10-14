The solution comes configured to work with local installs of dev containers. So that the setup is minimal to onboard new developers. 

## Prerequisites
There are many ways to use Devcontainers and more information about supported tools can be found here https://containers.dev/supporting. Thus far the developers have used the following:

* Docker desktop: https://docs.docker.com/desktop/install
* Visual Studio Code: https://code.visualstudio.com/Download
* Visual Studio Devcontainer extension: https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers

## CodeSpaces
Because the solution uses plan jane dev containers the solution is also compatible with GitHub codespaces if a developer wishes to develop on the web or without a local deployment of the container. However the MySQL extension in VS code may not work in these use cases as the connection is to localhost and with codespaces that isn't quite correct.

This is the supported method to develop for KMP and while pure local installs are possible, we can't provide support for others methods of dev deployment

## Using Visual Studio Code, 4 steps to a running environment
Once you have Docker Desktop, VS Code, and the Devcontainer extension installed you can get an environment up and running pretty quickly:

1) click the little green >< icon in the bottom left of Visual Studio
![Screenshot 2024-10-13 at 10 18 52 PM](https://github.com/user-attachments/assets/b2b847bf-b12a-44e8-93a0-3091f437d86f)

2) select "Open Remote Repository" & select "Open Repository from GitHub" 

3) Search for Ansteorra/KMP (or github.com/Ansteorra/KMP)

4) Once it loads click the green >< icon again and then select "Continue Working in Container Volume"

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



