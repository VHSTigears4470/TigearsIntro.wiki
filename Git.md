# Git and Version Control Tutorial
Welcome to the Git and Version Control Tutorial. This guide will take you through a series of steps to familiarize you with the basic Git operations you will need to manage your projects, from setting up the Visual Studio Code Git extension/GitHub Desktop.

## Setting Up the Visual Studio Code Git Extension
Visual Studio Code (VS Code) already has a very convenient Git control extension that is ready to use. Here's how to set it up and use it.

1. Open your currently installed WPILib Visual Studio Code and open up the **'Source Control**' tab on the left or press **'Ctrl+Shift+G'**.
2. If it tells you a git installation was not detected, click on **'install git'** and follow the prompts
3. Congrats you've installed git!

## (Alternative) Setting up GitHub Desktop
Assuming you are using GitHub to host your repositories, an alternative to VS Code's built in source control is **GitHub Desktop**.

### For Windows Users

1. **Download GitHub Desktop:** Go to the [GitHub Desktop download page](https://desktop.github.com/) and click the "Download for Windows" button.

2. **Run the Installer:** Once the installer is downloaded, open it to begin the installation process. Follow the prompts to complete the installation.

3. **Login to Your GitHub Account:** After installation, open GitHub Desktop and sign in with your GitHub account credentials.

### For macOS Users

1. **Download GitHub Desktop:** Visit the [GitHub Desktop download page](https://desktop.github.com/) and click the "Download for macOS" button.

2. **Install GitHub Desktop:** After downloading, you'll find a `GitHubDesktop.zip` file in your Downloads folder. Unzip this file, and then move the `GitHub Desktop` application to your `/Applications` directory.

3. **Login to Your GitHub Account:** Open GitHub Desktop and log in with your GitHub account details.

## Basic Git
### Starting a new repository
When you start a new project, you'll want to track it with Git. Here's how you initialize a new Git repository.
#### Git Syntax
```
# Navigate to your project directory
cd path/to/your/project

# Initialize a new Git repository
git init

# Add files to the staging area
git add .

# Commit the files with a message
git commit
```

#### VS Code
1. Open the **'Source Control**' tab on the left.
2. Click **'Initialize git repository'**

### Saving Changes: The Commit
Committing is like taking a snapshot of your changes. In order words, saving a **version** of your code. Here's how you commit changes

#### Git Syntax
```
# Add a specific file to the staging area
git add <filename>

# Or add all changes to the staging area
git add .

# Commit the staged files with a message
git commit -m "A descriptive commit message"
```

#### VS Code
1. Open the **'Source Control**' tab on the left.
2a. To stage a specific file, click the + icon next to it.
2b. To stage all changes, click the + icon at the top of the Changes list.
3. Type your commit message in the message box. Try to be specific/detailed about what you changed
4. Click the **'checkmark/commit'** button at the top to commit.


