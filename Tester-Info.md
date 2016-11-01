#Testers

##Overview

Thank you for getting onboard with testing PyDate! There are a few steps you will need to undertake in order to get this program up and running

1) Install Git

You will need to have Git installed in order to download PyDate from Github. Follow this link to download Git for your specific OS: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

2) Download PyDate

Create a new directory (recommended to create a directory called 'Github' and create a 'pydate' directory in it). Open the pydate directory in a terminal and run the command

`git clone https://github.com/nickdibari/pydate.git`

This will create a master branch in your pydate directory (run `git branch` to verify). After cloning, run `git fetch` to update the remote tracking branches and `git pull` to merge the master branch on Github to your local master branch.

3) Add PyDate to trusted apps through your GMail account

In its alpha release PyDate does not have any authentication system in place, which will cause Google to freak out when signing in. In order to connect to gmail through your account, you must enable less secure apps through your GMail account. To do so sign into your Google account, go to Sign In & Security -> Connect apps & Sites -> Allow less secure apps. Turn this feature on to allow Pydate to log into your mail server  