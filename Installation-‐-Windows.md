Follow these steps to install the necessary tools on a Windows machine using Chocolatey.

## Prerequisites

Before you begin, ensure you have administrative access to your Windows machine and your operating system is up-to-date.

## Step 1: Set Execution Policy

To allow the execution of the installation script, you need to set the execution policy to RemoteSigned.

1. **Open the Start menu and launch PowerShell with administrator privileges**

    - Click the **Start** button.
    - Type `PowerShell` in the search bar.
    - Find `Windows PowerShell` and select **Run as administrator**.

    ![PowerShell Admin](https://github.com/CompuTec/computec-docs/assets/21238816/e50d0649-4fc6-4109-ae00-18a831e82f0f)

2. **Run the following command**

    ```powershell
    Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
    ```

    This command allows the execution of scripts downloaded from the internet if they are signed by a trusted publisher.

    ![RemoteSigned](https://github.com/CompuTec/computec-docs/assets/21238816/11191bea-a963-4828-ac62-2c3292cd7408)

## Step 2: Install Chocolatey

Chocolatey is a package manager for Windows that simplifies the installation process for various software.

**Run the following command**

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

This command installs Chocolatey on your machine.

![Chocolatey](https://github.com/CompuTec/computec-docs/assets/21238816/5530fdb7-b7b5-4cc8-85ef-7f8c0ddae4e6)

## Step 3: Install Visual Studio Code, Git, and Node.js

Now that you have Chocolatey installed, you can use it to install Visual Studio Code, Git, and Node.js.

1. **Install Visual Studio Code**

    ```powershell
    choco install vscode --version 1.89.1 -y
    ```

    This command installs Visual Studio Code. The `-y` flag automatically agrees to all prompts.

2. **Install Git**

    ```powershell
    choco install git --version 2.45.1 -y
    ```

    This command installs Git.

3. **Install Node.js**

    ```powershell
    choco install nodejs-lts --version 20.14.0 -y
    ```

    This command installs Node.js and npm (Node Package Manager).

4. **Verify installations**

    - **Visual Studio Code**: Open Visual Studio Code from the Start menu or by typing `code` in a command prompt.
    - **Git**: Check the Git version by running:
      ```powershell
      git --version
      ```
    - **Node.js**: Check the Node.js version by running:
      ```powershell
      node --version
      ```

## Step 4: Clone the Repository and Install Dependencies

1. **Clone the repository**

    Open a terminal and run:

    ```bash
    git clone https://github.com/CompuTec/computec-docs.git
    cd computec-docs
    ```

2. **Install the dependencies**

    Run the following command to install the necessary dependencies:

    ```bash
    npm install
    ```

## Step 5: Launch Visual Studio Code

1. **Open Visual Studio Code in the project directory**

    Run the following command in your terminal:

    ```bash
    code .
    ```

    This command opens Visual Studio Code in the current directory.

Congratulations! You have successfully installed the necessary tools on your Windows machine using Chocolatey, installed the project dependencies, and launched Visual Studio Code.

Please refer to [Configuring Visual Studio Code Environment](https://github.com/CompuTec/computec-docs/wiki/Configuring-Visual-Studio-Code-environment) for instructions on setting up your local environment for the optimal development experience.
