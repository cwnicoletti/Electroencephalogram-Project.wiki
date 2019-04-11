# UNIX
## UNIX Commands
### This is a short-quick guide, for a more detailed guide visit [here](http://mally.stanford.edu/~sr/computing/basic-unix.html) or a simple Google search gives you plenty of information!
* UNIX is basically the hard way of navigating through your computer's files
* Environments that use UNIX commands are programs such as: Git or Ubuntu (the default Windows terminal has different commands)
* Although it's the hard way, it makes GIT commands easier to learn and can actually serve as a much faster method than using a UI (i.e. File Explorer, Finder)
1. Find the directory that you are currently in
```
pwd
```
2. List out all folders and files within the directory
```
ls
```
3. Change directory
```
cd <directory-name>
```
4. Removing a file
```
rm <file-name>
```
5. Copying a file to another locations
```
cp <directory-name>\<file-name> <directory-name>\<new-file-name>
```
6. Moving a file to another location
```
mv <directory-name>\<file-name> <new-directory-name>\<file-name>
```
# Git
## GitHub commands
### Again, this is a short-quick guide, for a more detailed guide visit [here](https://github.com/joshnh/Git-Commands)
* You can use UNIX commands to navigate around the local repository on your computer
* Most of learning this stuff is by doing, trial and error is your best friend!
1. Copying the files from a GitHub page to your local computer
```
git clone <GitHub-Repository-URL>
```
2. View the most recent "log" of GitHub commits
```
git log
git log --graph  # Gives you a visual display of the commits made to different branches
```
* Press "q" to leave the log window
3. Branches
```
git branch  # Shows all branches on your computer
git checkout <branch-name>  # Makes your current directory the branch specified
git branch <new-branch-name>  # Create a new branch to work in
```
4. Getting most recent changes to the repository
```
git pull
```
5. Seeing which files have been changed
```
git status
git diff  # this works before you add or commit files, shows all changed lines of code
```