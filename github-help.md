#####Getting the project for the first time

You have pull (git terminology for an svn checkout) access to the repository. If you click "Fork" at the top of the page, there should be a "Fork to (your username)" option.

go to https://github.com/(your username)/Loris-Trunk

`git clone git@github.com:username/Loris-Trunk.git neurodb`


#####To commit everything that you added to your branch to your remote repository

`git push`


#####To add you change in the main loris trunk

If you have changes in your fork that you think should be made to the main Loris-Trunk repository (ie. aren't NeuroDevNet specific, but seem like useful improvements to Loris as a whole),

you can send a "Pull Request" which will send an email to us requesting that we lookover/merge the code into the aces/Loris-Trunk fork.


#####Checking changes on other branches

Clicking on "Fork Queue" on github will show you all the changes that have been done on other forks you have access to that haven't been incorporated into your fork.

You can view the changes by clicking on the change, then if you want to incorporate it into your fork you can click on the checkbox and choose the "Apply" action, and it'll merge that change into your fork's code base on github for the next time you pull (

checkout to your local repository on your production/development/sandbox server.)

(Or you can use the "Ignore" action instead of "Apply" so that it doesn't show in the fork queue.)

#####Merging changes from someone else

Step 1: Check out a new branch to test the changes — run this from
your project directory

`git checkout -b driusan-master master`

Step 2: Bring in driusan's changes and test

`git pull https://driusan@github.com/driusan/Loris-Trunk.git master`

Step 3: Merge the changes and update the server

`git checkout master`

`git merge driusan-master`

`git push origin master`

#####Ignore files in github

your .gitignore file contains all path to be ignore

#####Plugins
A netbeans plugin for github can be found at : [[http://code.google.com/p/nbgit/downloads/list]]