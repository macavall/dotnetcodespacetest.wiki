# CodeSpace Setup

CodeSpace Setup requires very little _prerequisites_, because the environment is completely on the GitHub site.

This CodeSpace Setup Guide will be show how to install the following categories:

## VSCode Extensions
   - [Azure Tools](#extension-install)
   - [Docker](#extension-install)
   - [GitHub Lens](#extension-install)
   - [C# Dev Kit](#extension-install)

## Azure CLI
   - Press `Ctrl` + `~` to open the **Terminal**
      - Another method is opening the **Terminal** by going to File -> View -> Terminal

![image](https://github.com/macavall/dotnetcodespacetest/assets/43223084/14986a54-c160-45e5-8d0f-fb3c3cf14cbf)

   - Run command `curl -L https://aka.ms/InstallAzureCli | bash`
   - Wait to finish, may take several minutes

## Azure Function Core Tools
   - `curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg`
   - `sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg`
   - `sudo apt-get update`
   - `sudo apt-get install azure-functions-core-tools-4`

# Extension Install
   - Install Azure Tools via the Extensions on the right hand side of CodeSpace


https://github.com/macavall/dotnetcodespacetest/assets/43223084/5dec84ae-d652-49d3-9a00-b50cc2f82dfd

