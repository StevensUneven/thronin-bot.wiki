## Prerequisites

Before you begin, ensure you have the following installed:

- **Python (3.10 or newer)**: Download from [python.org](https://www.python.org/downloads/). Make sure to select the option to "Add Python to PATH" during installation.
- **Git**: Download from [git-scm.com/downloads](https://git-scm.com/downloads/).
- **Tesseract-OCR**: Thronin uses Tesseract for reading contracts.
    - Download the installer for Windows from the [Tesseract installer for Windows section here](https://tesseract-ocr.github.io/tessdoc/Installation.html).
    - Run the installer and follow the prompts.
    - **Important:** You must add the Tesseract installation path to your system's `PATH` environment variables. For easy instructions, refer to [this video tutorial](https://www.youtube.com/watch?v=2kWvk4C1pMo).

        > ⚠️ Restart your PC after adjusting your system's `PATH` environment variables.


## Step 1: Clone the Repository

Open your command prompt (CMD) or PowerShell and navigate to the directory where you want to install Thronin. Then, clone the repository:

```
git clone https://github.com/StevensUneven/thronin-bot.git
cd thronin-bot
```

![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/thronin-install-guide-clone-the-repository.png)

## Step 2: Set Up the Environment

Navigate into the newly cloned `thronin-bot` directory. This project uses a virtual environment to manage dependencies.

Run the setup batch script:

```
.\1_Create_Environment.bat
```

![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/thronin-install-guide-setup-the-environment.png)

This script will:

- Create a Python virtual environment (`.venv`).
- Install all necessary Python dependencies.
- Install Thronin as an editable package.

## Step 3: Run Thronin

Once the environment setup is complete, you can run Thronin using the dedicated batch script:

```
.\2_Run_Thronin.bat
```

![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/thronin-install-guide-run-thronin.png)

This script will activate the virtual environment, check for updates, and then launch the Thronin application.
