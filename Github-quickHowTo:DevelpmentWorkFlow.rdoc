Welcome to the wiki!
This will help you in getting ready with git-quick-workflow:

1. **For windows/mac**, just download https://desktop.github.com/[githubDesktop] app, its gui based and very easy to use.

NOTE: replace your name/mail where appropriate.

2. **For Linux/mac**:
STEP 1: 
On your linux/Mac, open a terminal: 

STEP 2: 
#Global git configuration

`git config --global user.name "Moheed Ahmad"`

`git config --global user.email "moheed.ms@gmail.com"`



STEP 3:
#setup the ssh-key so that you can access repo without entering pass

`ssh-keygen -t rsa -b 4096 -C "moheed.ms@gmail.com" -f $HOME/.ssh/id_rsa`

Note: hit enter if prompted for passphrase..

`cat $HOME/.ssh/id_rsa.pub`

[Copy output of this and paste it to:
https://github.com/settings/keys
Add ssh-keys box. 

_github setup is done._

# **WORKFLOW**
1.[Optional] Create an issue(feature-request or bug-fix). ENSURE TO PREFIX ISSUE WITH "ProjectName<next_issue_id>:" 
`eg.: CarSns/1:whatever_description_follows   `
`Above CarSns: is projectName, next_issue_id is: 1.`

2. checkout a repo [or other repo whatever you want.]

`git clone git@github.com:mstartit/CarSns.git  `

3. Create a branch to track your changes

git checkout -b <ProjectName/<issue_id>   eg:

`git checkout -b CarSns/1`

4. #Make changes, add/delete/edit files with your favorite editor.

5. #see changes

`git status`

6. #add changes..

`git add <filenmae>`


7. #commit changes

`git commit -m "commit msg1" -m "commit msg2"`

8. git push
git push origin <brarnch_name> eg

`git push origin CarSns/1 ` 


9. #Review and #Merge-request  [aka PR]
Create it over [CarSns](https://github.com/mstartit/CarSns)  [or [whatever](https://github.com/mstartit/) repo it was]


Done!!!

Reach moheed.ms@gmail.com for if you get face any difficulty.

-Moheed
