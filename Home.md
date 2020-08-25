# # # Welcome to the wiki!
This will help you in getting ready with git-quick-workflow:

# On your linux/Mac, open a terminal:

#Global git configuration
git config --global user.name "Moheed Ahmad"
git config --global user.email "moheed.ms@gmail.com"


#optional
#setup the ssh-key so that you can access repo without entering pass
#For windows/mac it can be found in the below link:
#https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
#For linux/mac
ssh-keygen -t rsa -b 4096 -C "moheed.ms@gmail.com" -f /home/moheed/.ssh/id_rsa
#Note hit enter if prompted for passphrase..

cat /home/moheed/.ssh/id_rsa.pub
[Copy output of this and paste it to:
https://github.com/settings/keys
Add ssh-keys box. 




git clone ssh://user-name@stash.sophos.net:7999/dptbb/buildbot-config.git


#Create a branch to track your changes

git checkout -b Feature/<Jira_id>

#Make changes, edit files

#see changes..
git status

#add changes..
git add <filenmae>


#commit changes
git commit -m "commit msg1" -m "commit msg2"

git push
#git push origin NQD-6473<brnch-name>


#Review..

#Merge-request


Done




-Moheed