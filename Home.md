## Git Hub Essentials 
Creates your Feature branches base to the *DEV* Branch 

### 1. checkout to the Feature Branch:
Move to your feature branch:

```bash
git checkout <branch name>
```

### 2. Check Current Branch:
Verify the branch you're on using:

```bash
git branch
```
### 3. pull changes for the branch:

```bash
git pull
```
pull changes from main branch 

```bash
git pull origin main
```
### 4. Check Changes Status:
Check the status of your local changes for your branch:

```bash
git status
```
### 5. Stage Changes:
Add the changes you want to commit: Use . to add all changes. Use filename to add changes of a specific file.
(always ensure that you add the right nessasory changes you need to upload)

```bash
git add .
```
```bash
git add <filename>
```
### 6. Restore Changes :
Restore necessary changes you do not want to commit. Use . to restore all changes. Use filename to restore changes of a specific file.

```bash
git restore .
```
```bash
git restore <filename>
```
### 7. Commit Changes:
Commit your changes with a descriptive comment.

```bash
git commit -m "Comment about the commit"
```
** Meaningful commit messages are essential in collaborative Git development, offering clarity, documentation, and communication among team members. They are mandatory to ensure codebase integrity, enforce best practices, and enhance accountability for changes made.

### 8. Push to Feature Branch:
To push your changes, first add the remote repository using:

```bash
git push -u origin feature-ui-framework
```
```bash
git push
```
### 9. Fetch All New Branches and Changes:
Fetch all the newly created branches and changes from the remote repository:

```bash
git fetch --all
```
### 10. View All Branches:
View a list of all branches :

```bash
git branch -a
```
### 11. Switch between Branches:** Switch between branches with unstaged changes:

```bash
git switch <branchname>
```
### 12. Merge two Branches:
Merge the changes of another her branch to the current branch

```bash
git merge <branchname>
```
## 13. Stash Chnages:
ignore local changes from the branch, when you don't need to commit changes that don't need to push 

```bash
git stash
```
