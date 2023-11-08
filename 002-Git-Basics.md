# Environment Setup

First, if you have not written any code on your Mac before, there are some pre-steps to follow:

- Open up a terminal and run `xcode-select --install`.
- Then run `xcode-select -p` to see the install location and confirm it was installed.
- Install [Homebrew](https://brew.sh) Package Manager for macOS by running the script provided on the homepage.
- Run in terminal `touch ~/.zshrc` to create the file or nothing will happen if it already exists.
  
- After the installation completes, run the commands provided above in your terminal to add Homebrew to your PATH. E.g.    
`(echo; echo 'eval "$(/opt/homebrew/bin/brew shellenv)"') >> /Users/carrie/.zprofile` & 
`eval "$(/opt/homebrew/bin/brew shellenv)"`

- To prevent analytic collection (learn more at https://docs.brew.sh/Analytics): `brew analytics off`

- Then run `brew` to see options and confirm it is installed.

## Git

Download and install Git - https://git-scm.com/.  
Or use Homebrew - `brew install git`

- Check success: `git --version`.

Inform git of the user to perform tasks on behalf of:

- `git config --global user.name "NameHere"`
- `git config --global user.email "NameHere@gmail.com"`

**Note:** Use `global` to set the username and e-mail for **every repository** on your computer. Omit if just want to set it for the current repo.1

### SSH

To create a new SSH key pair, run the "ssh-keygen" utility on your local machine. The "ssh-keygen" utility is available on all major operating systems. 

Check if you have a preexisting SSH key for some reason in terminal: `ls ~/.ssh/id_rsa`.  
If you see the message **No such file or directory**, you don't have an SSH key yet.  

1. Run `ssh-keygen -t rsa` (note: the `-t` flag is used to specify type of key to create, in this case, [rsa](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) format.)
    - Accept defaults: 
        - A default path and file name are suggested in parentheses
        - For example: /home/user_name/.ssh/id_rsa
        - To accept the default path and file name, press Enter
1. Run `ssh-add`
1. Run `pbcopy < ~/.ssh/id_rsa.pub` to copy key to clipboard.
1. Open up GitHub and past in key. 

To view the public key, run in terminal: `cat ~/.ssh/id_rsa.pub`.

## IDE

Download and install VSCode - https://code.visualstudio.com/download.  
Or use Package Manager [script](https://formulae.brew.sh/cask/visual-studio-code) - `brew install --cask visual-studio-code`.        

# Check Git

1. Open a new terminal in VSCode.
2. Check the current state in the terminal: `git status`.
3. If the result is `fatal: not a git repository (or any of the parent directories): .git`
    - Then, return to the "Setup & Configure Git" steps above.
4. To show the associated remote repositories and their stored name, like `origin`: `git remote -v` 


# Add Code to Local Repo

1. Initialize a git repository with: `git init`.
2. Add a gitignore for dotnet specifically to exclude files from being checked in: `dotnet new gitignore`.
    - The above command and others are visible by: `dotnet new -l`.
3. Exclude things that should not be visible in a public repository like `appsettings.json`.
4. Stage changes: `git add .`
5. Commit changes to local repository: `git commit -m "message here"` | [Learn more here](https://www.w3schools.com/git/git_commit.asp?remote=github).

# Create GitHub Repository

1. Create a new repository: https://github.com/new. 
2. Run a command in the terminal to create a main branch: `git branch -M main`
3. Add remote origin: `git remote add origin {https://github.com/url_to_new_repo_here}.git`
4. Push local repo to GitHub repo just created: `git push -u origin main`
    - Should prompt to open external URL to authenticate with GitHub on the first time only.

# Add File - Commit Flow Steps

For more practice, add a `README.md` file at the root.

Commit to repo:

1. Stage changes: `git add .`
    - Check what is included now: `git status`
2. Commit changes to the local repository: `git commit -m "message here"`
3. Push local repo changes to GitHub repo: `git push -u origin main`

# Switch Branches

- Run `git checkout [branchname]` to switch to working branch.
