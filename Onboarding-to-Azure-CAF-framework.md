The following installation steps have been tested on Windows 10. There are 2 sets of instructions

1. [Installation steps](#overview):
2. [Detailed installation steps](#detail)

# Installation steps <a name="overview"></a>

Follow the steps below and their relevant links to perform the required installations. For specific commands, refer to [Detailed installation steps](#detail) although the commands could be outdated. For the most up-to-date commands, you are advised to visit the respective links and retrieve the commands from there.

1. Install the following
    - [Chocolatey](https://chocolatey.org/install)
    - [WSL2](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
2. With Chocolatey, install
    - [Docker Desktop](https://community.chocolatey.org/packages/docker-desktop)
    - [Visual Studio Code](https://community.chocolatey.org/packages/vscode)
3. Install Ubuntu 20.04 from the Microsoft Store.
4. In Docker Desktop, configure Docker WSL integration with Ubuntu 20.04
5. Open the Ubuntu 20.04 app and generate the SSH keys that will be used for git commands. Follow [Generating a new SSH key and adding it to the ssh-agent](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent). The keys must be registered on GitHub as well
6. [Optional] Create directories following the path `~/git/github.com/aztfmod` where repositories are cloned in `aztfmod`
7. Open the Ubuntu 20.04 app and clone the repo into the `~/git/github.com/aztfmod` directory. [Link to the aztfmod/terraform-azurerm-caf repo](https://github.com/aztfmod/terraform-azurerm-caf)
8. Change directory to the repository's code and open Visual Studio Code from there with `code .`
9. Install the Remote Development extension on VS code. This can be done directly in VS code. Alternatively, follow [VisualStudio Marketplace - Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)
10. Use the Remote Development Extension to `Reopen in in Container`. It then shows `Dev Container: Azure CAF module`. Verify that Terraform and Azure CLI are installed
11. In the container terminal, login to Azure CLI with `az login`

# Detailed installation steps <a name="detail"></a>

1. Install the following
    - [Chocolatey](https://chocolatey.org/install). Open `Windows PowerShell` as Administrator. This is done by searching `Windows PowerShell`, right clicking the icon, and selecting `Run as administrator`. Once opened, run the following command:
      ```powershell
      Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
      ```
    - [WSL2](https://docs.microsoft.com/en-us/windows/wsl/install-win10). Note that only certain systems support WSL2 and it is recommended to check if your system is compatible at the reference link. If it is, open `Windows PowerShell` as Administrator and run the following commands:
      ```powershell
      # Enable the Windows Subsystem for Linux
      dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
      # To update to WSL 2, wait to restart your machine and move on to the next step.
      # Enable the Virtual Machine feature
      dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
      # Restart your machine to complete the WSL install and update to WSL 2.
      # download and install https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi
      # Set WSL 2 as your default version
      wsl --set-default-version 2
      ```
2. With Chocolatey, install
    - [Docker Desktop](https://community.chocolatey.org/packages/docker-desktop)
      ```bash
      choco install docker-desktop
      ```
    - [Visual Studio Code](https://community.chocolatey.org/packages/vscode)
      ```bash
      choco install vscode
      ```
3. Install Ubuntu 20.04 from the Microsoft Store.

    ![](https://user-images.githubusercontent.com/31919569/125234643-acec8e80-e313-11eb-979c-8691f42e5bdc.png)
4. In Docker Desktop, configure Docker WSL integration with Ubuntu 20.04

    ![](https://user-images.githubusercontent.com/31919569/125234943-41ef8780-e314-11eb-8d96-db08ddadd117.png)
5. Open the Ubuntu 20.04 app and generate the SSH keys that will be used for git commands. Follow [Generating a new SSH key and adding it to the ssh-agent](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent). The keys must be registered on GitHub as well
6. [Optional] Create directories following the path `~/git/github.com/aztfmod` where repositories are cloned in `aztfmod`
7. Open the Ubuntu 20.04 app and clone the repo into the `~/git/github.com/aztfmod` directory. [Link to the aztfmod/terraform-azurerm-caf repo](https://github.com/aztfmod/terraform-azurerm-caf).
    ```bash
    # option 1: git clone via ssh (if using this instruction guide)
    git clone git@github.com:aztfmod/terraform-azurerm-caf.git
    # option 2: git clone via https
    git clone https://github.com/aztfmod/terraform-azurerm-caf.git
    ```
8. Change directory to the repository's code and open Visual Studio Code from there with `code .`
9. Install the Remote Development extension on VS code. This can be done directly in VS code. Alternatively, follow [VisualStudio Marketplace - Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)

    ![](https://user-images.githubusercontent.com/31919569/125234951-4451e180-e314-11eb-9d7f-11a7d46e4a72.png)
10. At this stage, the bottom left hand corner shows `WSL: Ubuntu-20.04`

    ![](https://user-images.githubusercontent.com/31919569/125234958-46b43b80-e314-11eb-9e2c-2920d89e1472.png)
11. Click `WSL: Ubuntu-20.04` and use the Remote Development Extension to `Reopen in in Container`. This step might take a few minutes because it pulls images from Docker Hub

    ![](https://user-images.githubusercontent.com/31919569/125234963-49169580-e314-11eb-86c1-ab04503ccb25.png)
12. This step It then shows `Dev Container: Azure CAF module`.

    ![](https://user-images.githubusercontent.com/31919569/125234969-4b78ef80-e314-11eb-8980-f4af53500509.png)
13. Verify that Terraform and Azure CLI are installed by running the following:
    ```bash
    terraform
    az
    ```
14. Login to Azure CLI
    ```bash
    # Login
    az login
    # Verify successful login
    az account show
    ```
