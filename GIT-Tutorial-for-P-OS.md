GIT is a advanced versioning tools and provides many advanced features to simplify version management. 

P-OS developers are free to use all features of GIT but P-OS suggests to follow below instructions to manage your code and contribute on P-OS. It also simplifies integration of newbies in GIT. 

### 1. Get P-OS Code Base (Repository)
First of all, you need to get code repository. You can use _git clone command_ (**git clone <REMOTE_REPO_URL>**) to clone P-OS repository from Remote to your local.
    
    > git clone https://github.com/p-os/P-OS.git

When you clone a git repository, a **local master** branch is created and tracks **remote master** branch.

Now, go to directory and start to use repository. 

### 2. Create a new branch.
When you need to modify P-OS code base, you need to create a new branch. P-OS suggests to branch from master branches this is because at the end of effort, new branch will be merged to master branch and to avoid conflicts or extra efforts, branches should be created from master branch. 
To do, please checkout master branch first, 
    
    > git checkout master

And get rebase your local master with remote master to get all commits in remote. 

    > git pull --rebase origin master

Local master branch is up-to-date (rebased) and we can create a new local branch from local master. 
To create a local branch you can use _git checkout_ command with -b parameters. -b parameters creates a new local branch. 

    > git checkout -b <NEW_BRANCH_NAME>

------

**IMP - Branch Name Convention :** Commits and tickets (GitHub Issues) should be mapped to track commits in the mainline easily. So, when you create a new branch, please use following notation. 
    
    T-<IssueNo> 

For example if you create a branch for Isssue 56 in GitHub Issues page, branch name must be T-56)

------

You created your new up-to-date branch and you can work in that branch for your modifications. 

### 3. Commits Your Changes
When you finished or want to save your changes in your local branch, you need to commit your changes. You can use _git commit_ command with -am parameters to commit your changes (-a : git add -m : message)

    > git commit -am "Your Commit Message"

------

**IMP - Commit Comment Convention :** Commits and tickets (GitHub Issues) should be mapped to track commits in the mainline easily. So, when you commit a new change, please use following notation. 
    
    "T-<TicketNo> : <Your Commit Message>"

Example    git commit -am "T-37 : Adaptive Task Scheduler Implementation"

For example if you create a branch for Isssue 56 in GitHub Issues page, branch name must be T-56)

------
