* [commits](https://github.com/gsdgordon/aerosols/wiki/Useful-git-commands#commits)
* [commit logs](https://github.com/gsdgordon/aerosols/wiki/Useful-git-commands#commit-logs)
* [move or delete files](https://github.com/gsdgordon/aerosols/wiki/Useful-git-commands#move-or-delete-files)
* [work with remote repositories](https://github.com/gsdgordon/aerosols/wiki/Useful-git-commands#work-with-remote-repositories)
* [work with branches](https://github.com/gsdgordon/aerosols/wiki/Useful-git-commands#work-with-branches)
* [clone a github repo](https://github.com/gsdgordon/aerosols/wiki/Useful-git-commands#clone-a-github-repo)
* [configure your git install](https://github.com/gsdgordon/aerosols/wiki/Useful-git-commands#configure-your-git-install)
* [interactive rebase](https://github.com/gsdgordon/aerosols/wiki/Useful-git-commands#interactive-rebase)

***

### commits

`git commit --amend (--no-edit)`  
amend the most recent commit (without changing the commit message)

### commit logs

`git log --oneline (-x)`  
 shows a compact summary of (the last x entries of) the git log

`git log --follow filename`  
 shows the history of the content in that file, even if the file name has changed

### move or delete files

`git mv source destination`  
 the ONLY command you should use for renaming or moving files or folders 

`git rm file`  
 remove a file and add this action to the list of changes to commit

### work with remote repositories 

(e.g. those hosted on github)

`git fetch`  
fetches any new remote data for the branch you are on, but does not merge it anywhere

`git pull`  
performs `git fetch` then `git merge` - this will create a merge commit if there are local and remote commits on the current branch, even if they are in different files.

`git pull --rebase`
puts local commits in on top of any remote commits without creating a separate merge commit

### work with branches

`git checkout -b branch-name`  
 (shorthand for `git branch branch-name` followed by `git checkout branch-name`)   
 create and check out a new local branch   
 this takes all the changes in the current working directory into the new branch

`git push -u origin <branch-name>`  
 push a local branch to the remote server - this can then be pulled on other machines and switched to as required

`git branch -d <branch-name>`  
 delete branch with specified name

### clone a github repo

`git clone ssh-address-from-github`  
 clones the selected github repository into a folder with the same name at the current location

### configure your git install

`git config --global user.name "Your Name"`  
 set the name that is associated with your commits

`git config --global user.email "your@email.com"`  
 set the email address that is associated with your commits

`git config --global core.editor "editorname"`  
 set the editor to use for commit messages - it must be executable by `editorname` in a terminal 

`git config --global core.whitespace cr-at-eol`  
 hides carriage return discrepancies in displayed diffs (which can be kinda ugly)

### interactive rebase

(Read about this before attempting!)

`git rebase -i HEAD~x`  
performs an interactive rebase of the latest x entries in the current branch