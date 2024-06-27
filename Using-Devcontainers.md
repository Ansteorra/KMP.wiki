# Devcontainer development

The solution comes configured to work with local installs of dev containers. So that the setup is minimal to onboard new developers. 

## Prerequisites
There are many ways to use Devcontainers and more information about supported tools can be found here https://containers.dev/supporting. Thus far the developers have used the following:

* Docker desktop: https://docs.docker.com/desktop/install
* Visual Studio Code: https://code.visualstudio.com/Download
* Visual Studio Devcontainer extension: https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers

## CodeSpaces
Because the solution uses plan jane dev containers the solution is also compatible with GitHub codespaces if a developer wishes to develop on the web or without a local deployment of the container. However the MySQL extension in VS code may not work in these use cases as the connection is to localhost and with codespaces that isn't quite correct.

This is the supported method to develop for KMP and while pure local installs are possible, we can't provide support for others methods of dev deployment