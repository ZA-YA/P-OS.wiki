You decided to improve P-OS? 

You need to get P-OS code base first. 

    > get clone https://github.com/p-os/P-OS.git

Come on, you can not change our master branch. Create your own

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

You might commit new things to solve issue but we do not want to see a lot of commits for a ticket. 
Merge all your changes into single commit using git squash (Come on, we cannot write everything here, go to https://github.com/p-os/P-OS/wiki/GIT-Tutorial-for-P-OS and see section 3.1 and come back when you done) 

You are the Gollum for us which keeps ring and you have to give ring us to save middle earth. But we need to validate your ring so put it in a remote branch. 

    > git push origin <LOCAL_BRANCH>:<REMOTE BRANCH>

We are so sorry, we lied, you still have a long way. 
