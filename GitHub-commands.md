### General info

To access github : [https://github.com/aces/Loris-Trunk](https://github.com/aces/Loris-Trunk)
### Getting the project for the first time
You have pull (git terminology for an svn checkout) access to the repository. If you click "Fork" at the top of the page, there should be a "Fork to (your username)" option.
Click that, and then instead of https://github.com/aces/Loris-Trunk go to https://github.com/(your username)/Loris-Trunk
`git clone git@github.com:stgeorgn/Loris-Trunk.git neurodb`

### To commit everything you added to your branch
`git push`

### To add your changes to the main loris trunk
If you have changes in your fork that you think should be included in the main Loris-Trunk repository (ie. aren't NeuroDevNet specific, but seem like useful improvements to Loris as a whole), you can send a "Pull Request" which will send an email requesting that the administrators lookover/merge the code into the aces/Loris-Trunk fork.

### Checking changes on other branches
Clicking on "Fork Queue" on github will show all the changes that have been done on other forks you have access to that haven't been incorporated into your fork.

You can view the changes by clicking on the change, then if you want to incorporate it into your fork you can click on the checkbox and choose the "Apply" action, and it'll merge that change into your fork's code base on github for the next time you pull (checkout to your local repository on your production/development/sandbox server.)
(Or you can use the "Ignore" action instead of "Apply" so that it doesn't show in the fork queue.)

### To create a new branch
`git branch (branchname)`

### To list your branch locally
` git branch`

### To switch branch locally
`git checkout (branchname)`

### To check your branch remotely (branches on github server)
` git remote`

### To commit a new local branch to a remote server
`git push origin myBranch`

### Add new pics to the repository for the wiki
add pics to your neurodb folder

`git add .`

`git commit -m 'adding new pics'`

`git push`

### Compare past versions of a file using Git command line
Note: for the moment we don't know how to do this through the github site

1. fetch all changes (without applying them)

`git fetch aces`

2. check log to identify commits you want to diff

`git log aces/master`

3. diff them -- e.g. 0000-00-00_schema.sql Nov.24 vs. Dec.09 (last) commit

`git diff cb4a17d4127879193af4ac2acc33949d61f4cfc7 0320f43197f2eea9a584c5d392e0b14a522f8e5c | less`

