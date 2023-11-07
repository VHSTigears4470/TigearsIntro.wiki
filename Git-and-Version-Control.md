# Git and Version Control Tutorial
Welcome to the Git and Version Control Tutorial. This guide will take you through a series of steps to familiarize you with the basic Git operations you will need to manage your projects, from setting up the Visual Studio Code Git extension/GitHub Desktop.

## Setting Up the Visual Studio Code Git Extension
Visual Studio Code (VS Code) already has a very convenient Git control extension that is ready to use. Here's how to set it up and use it.

1. Open your currently installed WPILib Visual Studio Code and open up the **'Source Control**' tab on the left or press **'Ctrl+Shift+G'**.
2. If it tells you a git installation was not detected, click on **'install git'** and follow the prompts
3. Congrats you've installed git!

## (Alternative) Setting up GitHub Desktop
Assuming you are using GitHub to host your repositories, an alternative to VS Code's built in source control is **GitHub Desktop**.

<ins>**For Windows Users**</ins>

1. **Download GitHub Desktop:** Go to the [GitHub Desktop download page](https://desktop.github.com/) and click the "Download for Windows" button.

2. **Run the Installer:** Once the installer is downloaded, open it to begin the installation process. Follow the prompts to complete the installation.

3. **Login to Your GitHub Account:** After installation, open GitHub Desktop and sign in with your GitHub account credentials.

<ins>**For macOS Users**</ins>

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
2. Staging
    1. To stage a specific file, click the + icon next to it.
    2. To stage all changes, click the + icon at the top of the Changes list.
3. Type your commit message in the message box. Try to be specific/detailed about what you changed
4. Click the **'checkmark/commit'** button at the top to commit.

### Synchronizing with Remote Repositories
After saving your changes, in order to enable others to view them, you need to sync then with the cloud in a **repository**. Here's how you perform basic interactions with remote repositories.

#### Syntax
```
 Fetch changes from the remote repository
git fetch origin

# Pull changes from the remote repository into your current branch
git pull origin main

# Push your commits to the remote repository
git push origin main
```

#### VS Code
1. Open the **'Source Control**' tab on the left.
2. Click the refresh button to fetch from the repository
3. Click the **'...'** button for more actions
4. Select **'Pull'** to update from the remote or **'Push'** to upload local commits

### Branching
Branches are used to develop features that are isolated from each other. Later, branches can be **merged**, preventing conflicts.

#### Git Syntax
```
# Create a new branch
git branch <branch-name>

# Switch to the new branch
git checkout <branch-name>
```

#### VS Code
<ins>**Create Branch**</ins>
1. Open the **'Source Control**' tab on the left.
2. Click the **'...'** button for more actions
3. Hover **Branch** and select **Create Branch**
4. Enter a name and click enter

<ins>**Checkout a Branch**</ins>
1. Open the **'Source Control**' tab on the left.
2. Click the **'...'** button for more actions
3. Click **Checkout To...** and select desired branch

### Merging
Merging combines the changes from one branch into another.

#### Git Syntax
```
# Make sure you have checked-out the branch you want to merge changes into
# Merge changes from <branch-name> into the current branch
git merge <branch-name>
```

#### VS Code
1. Ensure you have checked out the branch you want to merge changes into.
2. Click the **'...'** button for more actions
3. Hover **Branch** and select **Merge Branch**
4. Select the branch you want to merge from from the list.
5. Resolve potential merge conflicts using the built in editor
    - Select which branch you want to take code from

### Conclusion and More Resources
Well that's it, you now know basic git! If you want to know more or get a more practical idea of what each of the commands do, then check out this cool [interactive git website](https://learngitbranching.js.org).





