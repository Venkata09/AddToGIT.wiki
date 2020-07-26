
**____________________________________________________________________________________________________________________**


**After there are any modifications for the **

**$ git add .**
**$ git commit -m "Later COmmit"**

**$ git pull origin master**
**$ git push origin master**



**____________________________________________________________________________________________________________________**

**If You are inserting a brand new REPO.**



**git init**
**git add .**
**git commit -m "First commit"**
**git remote add origin remote repository URL**
**git remote -v**
**git push origin master**

To evade the SSL Certificate error. 

git config http.sslVerify false


For formatting the GIT Page follow this.

https://guides.github.com/features/mastering-markdown/





There are the couple of commands to make sure you are not checking-in .idea folder. 

Lessons's learned. 


1. Add .idea directory to the list of ignored files

# **$ echo '.idea' >> .gitignore**

2. Remove the directory only from the repository

# **$ git rm -r --cached .idea**

3. Send the change forward

# **$ git add .gitignore**
# **$ git commit -m 'untracking .idea'**
# **$ git push origin master**



If there are any kind of LOCAL changes that I need to commit ===>
Use this one ==> 





** $ git reset --hard HEAD~1 **



First, let's find out what your remote's name was:
$ git remote
origin

Now, let's find out a bit more information about your remote:
$ git remote show origin
* remote origin
...
... yadda yadda yadda
...

to remove the ORIGIN 

$ git remote rm origin


To add a new remote:
Code:
$ git remote add origin path_to_new_remote








  500  git push origin master
  501  git pull origin master

# This is used for the first time to create the PRIVATE working REPO. 

# **  502  git checkout -b private_work**

# To go to the specific GIT repository. 

# ** git checkout private_work **

Once you are in that repo... You check in the changes with the below command. 

# **  512  git push -u privates private_work**




