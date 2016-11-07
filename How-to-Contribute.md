#Contributing to pydate

Thank you for your interest in contributing to the project! In order to contribute code to pydate, you will need to checkout a branch, commit code to it, propose a pull request, and see your code merged into the master branch. This guide will walk through the steps to do so.

For this example, we will consider a coder wanting to add another feature to the Set_Priority function of the Get_Emails program, such as implementing a keyword search for "RSVP".

## 1. Checking Out a Branch

First, you will have to check out a branch on your local machine to make the changes you want. To do so, checkout the master branch on your local by running the command `git checkout master` from your terminal. Then, checkout your new branch by entering `git checkout -b <Last Name>_<Program Name>_<Function>-<Implementation>`. By keeping consistent naming convention in our branches, it will be easier for us to track what branches affect what parts of the code. For our example, our new branch will be called DiBari_Get_SetPriority-NewCritera, so the command to create the new branch would be `git checkout -b DiBari_Get_SetPriority-RSVP`.

## 2. Committing Code

Once you have your new branch, you will make your changes in that branch. Keeping the changes for the specific section of code in the specific branch associated with it will keep code clean and focused on one area. It is important to routinely push code to Github as you work on your task. Once you have made changes to the code, you must "push" the code onto the remote repository on Github. To do so, you must perform a series of git commands. They are as follows:

1) `git add <File>`
    
  - This will add the file to the commit to push. In our example, it would look like: 

    `git add Get_Emails.py`

2) `git commit -m "<Descriptive Message>"`

  - This take a "snapshot" of the file to be changed. It records the additions and subtractions made to each file added to the commit. The message is a brief summary of what you've done in the commit. Our example could be something like 

    `git commit -m "Added criteria to check for keyword 'RSVP'"`

3) `git push origin <Branch Name>`

  - This uploads the code to your remote branch on Github. Will create a new branch if one does not exist, updates currently existing branch. Our command would be 

    `git push origin DiBari_Get_SetPriority-RSVP`

## 3. Merging Code

Now that we have a branch on Github, we want to merge it into the master branch and be in production code. To merge code into the master branch. Submitting a pull request is the process by which a contributor expresses interests in getting their code merged into the master branch. To open a pull request, simply open your branch in the online Github repo through a web browser. Click the grey button next to the branch name labeled 'New pull request'. The base should be the branch named dev, and the compare should be the branch you wish to merge in. After giving your pull request a name and description, click the green 'Create pull request' button to open your pull request. 

In order to ensure code quality, all pull requests must receive at least one approval in the form of an approval comment left by another contributor in the repo. You can notify `@<user>` in the comment section to send a user a notification to review your code, or wait until one of the admins has a chance to review it. Once the pull request receives an approval, the pull request can be merged in and your contributions are added to the dev branch, to be introduced to production in a subsequent release. 
