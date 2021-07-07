The following installation steps have been tested on Windows 10.

# Installation steps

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