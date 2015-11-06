This is a description of a workflow for git that the propforth team will try for the release of PropForth 6.0

This workflow is for anyone that wishes to 
 * reproduce the identical results that the team produces;
 * send and recieve changes in an organized manner;
 * contribute code, results, or other input to the project

The work flow involves:
 * obtaining the common repository
 * making changes to the common repository
 * recivieing changes from other contributors
 * sending up changes to the repository

The git source code management tool is used to share the distributed repository.
The shared repository is based on github, a location in the "cloud" that we all can see. 

The git commands to recieve the Propforth6 repository from git hub 
[code]
git clone https://github.com/PropForth6/PropForth6.git
cd PropForth6/
[/code]


The git commands to switch to the dev branch (MATER branch will be empty until the first release)
[dsiplay current branches]
[code]
git branch
[/code]
[display current branches with information]
[code]
git branch -v
[/code]

[checkout the devbranch as your starting point]
[code]
git checkout dev
[/code]


The git commands to create your own branch (your work space)
[create a new branch in the form YYYMMDD_topic]
[code]
git branch YYYYMMDD_topic 
[/code]
(example git branch 20151231_braino_fix_readme)


Once your branch is created, you can check for changes, make your own changes, and share yor changes

The git commands to retrieve other folks input
[code]
git log
[/code]

[fetch the list of changes from the github repository]
[code]
git fetch 
[/code]

[pull the found changes to my machine]
[code]
git pull --all
[/code]


The git commands to add your local text (source code) files to your branch
[code]
git status
[/code]
[add the file ad all others (to the staging area so it can be sent to the repository)]
[code]
git add .
[/code]
[see that is is ready]
[code]
git status
[/code]

The git commands to share your files with the team
[Push the changed you committed to your branch up to github so the rest of the team can see it]
[code]
git push -u --all
[/code]
(this asks your github username and password)
(you must be registered to push to github, ad your  username must be part of the team)

[see that you are up to date]
[code]
git status
[/code]

