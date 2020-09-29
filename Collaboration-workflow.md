# A few intro notes
* In each repo, **the aerosols master branch is the latest stable code**. It should always be possible to run this code and get sensible results!

* Please **write commit messages that match the style of existing commits** - it will make it easier to look back on.

* Pull requests are for work in progress - changes won't be merged until the person who raises the PR says it's ready. Open one as soon as you make a feature branch to give others visibility of what you're working on.

* **All changes must be made locally (not on github) and submitted using git on the command line.**

* Github is just for collaboration, review and issue tracking - unfortunately, there is no way to synchronise branches perfectly using just the web interface.

* You only need a few operations on the command line to get started, and you can use this as a test repo before contributing to the main repositories.

# Workflow summary
_(These notes assume that you have git installed and configured on your machine, and that you have set up [ssh authentication to github](https://help.github.com/articles/connecting-to-github-with-ssh/))_

The aerosols project uses the [fork and pull](https://help.github.com/articles/about-collaborative-development-models/) model of collaborative development. Here are the main steps, which are described in detail in the next section:

1. Fork the master branch of the [aerosols](https://github.com/gsdgordon/aerosols) repository and clone it onto your local machine

1. Keep your (forked) master branch up to date with the aerosols master branch.

1. Create a new branch (typically referred to as a feature branch) in your forked repository - make changes there and push your changes to your github remote.

1. **Create a pull request (PR)** on github from your feature branch into the aerosols master branch.
    * Do this as soon as you change anything - it communicates to collaborators that you are working on the code and allows people to discuss changes before they're integrated into the master branch.

1. Request to merge your PR into the aerosols master branch.

    * When you're ready, contact George to request that the PR is merged the into the master branch
    * It is fine to use the code on your feature branch in the meantime - don't get held up!

1. Once your feature branch has been merged into the aerosols master branch (and the PR status is 'closed'):
    1. Update your forked master branch and make sure it contains the changes from your feature branch.
    1. Delete your feature branch.
    1. Return to step 3 (remembering to repeat step 2 regularly).

# Workflow details
## Forking a repo
1. Locate the repo on github and click the fork button - this creates a linked copy of the repo associated with your github account.

2. Clone your forked repository onto your local machine.

3. On the command line on your local machine, set up your remote repositories to have intuitive names:

    * List your current remote repositories (you should see two origin listings)  
`git remote -v`

    * Add the upstream (aerosols) master branch as a remote  
`git remote add aerosols https://github.com/aerosols/aerosols.git`  

    * Rename your original remote (origin) to your github username
git remote rename origin username

    * List remotes again to verify your changes (you should now have two aerosols listings and two listings with your username)

## Keeping your (forked) master branch up to date with the aerosols version
**Never** commit changes to your master branch - it should just track the aerosols master branch.

1. Update your local master branch:  
`git pull aerosols master (you may be asked to log into your GitHub account at this point)`
2. Update your remote master branch (where remote-name should be your github username):  
`git push remote-name master`
After these steps, the master branches in the aerosols repo and your fork should be identical.

## Working with feature branches
1. From your local master branch, pull from aerosols master to make sure you have the latest code. Then, create a branch with a descriptive name for the feature you will develop:  
`git pull aerosols master`  
`git checkout -b feature-branch`

1. Make changes to the code locally on your feature branch, adding and committing your changes on the command line.

1. Push your changes to your remote feature branch (remote-name should be your username):  
`git push remote-name feature-branch-name` (this creates the remote feature branch the first time it is run)

1. Once you have committed something to the feature branch, create a pull request (see the next section). This provides an indication of whether your changes can be merged without causing conflicts, which can be useful to keep an eye on while developing.

## Setting up a pull request (PR)
1. Navigate to the main page of your forked repository on github and make sure that your feature branch is selected.

1. Click the Pull Request button (on the right in the info bar starting 'This branch is...')

1. Make sure the 'base branch' is the aerosols master branch, and the 'compare branch' is your feature branch.

1. Give the pull request a title that briefly describes your changes  
    * Add 'WIP' to the PR title if it is not ready to merge
    * Add a more detailed description of your proposed changes
1. Click to open the PR; any future commits that you push to your feature branch will also be visible in the PR.

## Requesting to merge a PR
1. Once the PR is ready to merge, let George know.
    *It should be fine to keep working with your committed code on your fork and feature branch, don't let delays at this point hold you up!

## Closing down a merged feature branch (PR status: closed)
1. Switch to your master branch  
`git checkout master`

1. Update your local master branch to bring in the updates from aerosols master (which are from your PR):  
`git pull aerosols master`

1. Update your remote master branch (where remote-name should be your username):  
`git push remote-name master`

1. Use the command line to delete the feature branch on github and locally:  
`git push remote-name --delete feature-branch-name`  
`git branch -d feature-branch-name`  
(this only deletes the branch if it has been merged upstream - nice!)  
    * After this, the branch should not be visible on github and should not be listed when you type:  
`git branch`
1. Create a new feature branch and begin again!

