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

Everything is OK and there is no even warning from static analysis? What the hell is going on? We forced this guy but he 
