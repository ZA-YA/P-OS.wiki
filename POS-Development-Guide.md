You decided to improve P-OS? 

You need to get P-OS code base first. 

    > get clone https://github.com/p-os/P-OS.git

Come on, you can not change our master branch. Create your own branch

    > git checkout -b <NEW_BRANCH_NAME>

Oh my gosh, you finished your modifications. You are great but let's see everything is OK. Run unit tests first. 
  
    > make unittest TEST_MODULE=<PATH_OF_YOUR_MODULE>

All of your tests passed, great? And how about code coverage of your Unit Test. Less than 100%, come on, please go back home and finish your homework and try again until code coverage reaches to 100%. 

You are so cool and your module works great. But you need to pass last step bro. Check all system stability. 

    > make check_all

Everything is OK and there is no even warning from static analysis? What the hell is going on? We forced this guy but he is still here? 

Ok man, you are the best and send your code us and let's show how a code is written by a superhero? 

    > git commit -am "T-<TicketNo> : Your comments for changes"

You can be best developer all around the world but we are still boss and have some rules. 
Your comment must start with following prefix 
    
    | T-<TicketNo>   ; example if ticket no is 999 your comment must be like that git commit -am "T-999 : My Comments"  

Everything is not finished yet. While you are developing your code, another superheros might merge their codes to master branch. You have to get all of them. 

    > git pull --rebase origin master

Haha, you have conflicts? Solve them and try again. 

You might commit new things to solve issues but we do not want to see a lot of commits for a ticket. 
Merge all your changes into a single commit using _git squash_.  
(Come on, we cannot write everything here, go to https://github.com/p-os/P-OS/wiki/GIT-Tutorial-for-P-OS and see section 3.1 and come back when you done) 

You are the Gollum for us which keeps ring and you have to give ring us to save middle earth. But we need to validate your ring so put it in a remote branch. 

    > git push origin <LOCAL_BRANCH>:<REMOTE BRANCH>

We are so sorry, we lied, you still have a long way. 

Create a Pull Request in GITHUB using "New Pull Request" button in main page. 
![New Pull Request](https://i.imgsafe.org/5b04f2b06b.png)

Select your branch in next window and create pull request. 

Hey, silence please! 

In that phase, 
* Continuous Integration(CI) tool(Travis-CI) runs make check_all command in your pull request and show results in your pull request. Luck guy, CI does everything for you. But you have to see following nice picture in your pull request. 

![](https://ek8whxe.cloudimg.io/s/cdn/x/https://www.gitbook.com/content/book/p-os/p-os/travis-git.png?v=15.1.0)

You could pass also our server tests and still alive but it is just a stupid computer, man. 

Now, it is time to meet with Olympus Gods : Code Review. 
Olympus Gods use Code Collaborator tool to review your code and adds review link to your Pull Request automatically. 

![CC](https://ek8whxe.cloudimg.io/s/cdn/x/https://www.gitbook.com/content/book/p-os/p-os/CC.png?v=15.1.0)

When gods add bugs or comments, you have to fix all of them. 
 - Commit in Local (git commit -am "Comment about code review fixes!")
 - Push to remote  (git push origin <LOCAL_BRANCH>:<REMOTE_BRANCH>)

Gods update code review automatically when you push fixes to your remote branch. Do not squash fix commits until code review done. 

Good boy, you done whatever gods want. As a gift, Gods closed your code review. 

![](https://ek8whxe.cloudimg.io/s/cdn/x/https://www.gitbook.com/content/book/p-os/p-os/CCCloseLink.png?v=15.1.0)

As said before, we do not want to see a lot of commit for a singe ticket so you need to squash all commits after code review is closed. 

And push your single commit to your remote using --force parameter. 

    > git push origin <LOCAL_BRANCH>:<REMOTE_BRANCH> --force

Well done. You successfully completed your task. 

You can go home and sleep. We will merge your changes into P-OS master branch. 

God job!

----- 

Are you a lazy and is this guide is too long for you! 
Do not worry, be happy! Following items are summary of summary for you. 

    > get clone https://github.com/p-os/P-OS.git
    > git checkout -b <NEW_BRANCH_NAME>
    > make unittest TEST_MODULE=<PATH_OF_YOUR_MODULE>
    > make check_all
    > git commit -am "T-<TicketNo> : Your comments for changes"
    > git pull --rebase origin master
    > git push origin <LOCAL_BRANCH>:<REMOTE BRANCH>
    > Create a Pull Request in GITHUB using "New Pull Request" button in main page. 
    > Wait to pass CI Tests (Travis-CI)
    > Fix all Code review issues and close Code Review. 
    > git push origin <LOCAL_BRANCH>:<REMOTE_BRANCH> --force
    > That's all! You are done!
