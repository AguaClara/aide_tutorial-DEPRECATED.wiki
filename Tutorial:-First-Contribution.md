# Learning Objectives

## Technical Pre-requisites
* git installed (either Desktop or git bash)
* Anaconda3 installed

## Summary
The goal of this tutorial is to walk through the ideal contribution procedure for any code contribution. In summary, you will:
1. Clone and setup this repo on your computer
2. Write a test case for your new functions
3. Write two functions
4. Commit and push your code to a new branch
5. Submit a pull request to master
## Terms
By the end of the tutorial, you should know the following terms:
* Continuous Integration - specifically TravisCI
* Code coverage - specifically CodeCov
* GitHub/Git branches, issues, pull requests, cloning, committing
* Virtual Environments
## Additional Notes
* When possible, I review and link to other documents that are already written. My goal is to reduce replication and to keep this document short and manageable. Use these links to learn more!
* If you have an issue with these instructions, PLEASE write an issue, and we'll get right on it.

# Cloning, building and testing this package
Well-documented code bases will always have a README in the root directory. This is your starting point for downloading, running and contributing to the package. Likewise, aide_tutorial has a README in the top level. You will be contributing code, so follow the contributing instructions! Once the tests run and pass, it's time to start writing code. 

# Writing an Encouragement
Now it's time to write your first encouragement statement! Writing code can be frustrating and the days can seem to take forever. In moments where all seems lost, a piece of encouragement from your past self can be just the ticket to get you over the hump. If you're feeling down now, you should run my piece of encouragement by running the following in your python terminal to import the encouragements submodule and run the function I made: 
```
from aide_tutorial import encouragements as enc
enc.ethan92429()
```
And see what comes out. 
## Writing the Test
The first step of any development is to write your test case. If you're wondering why, read about [Test Driven Development (TDD)](https://en.wikipedia.org/wiki/Test-driven_development) (in summary, it makes you a better and faster programmer). As you might be thinking, in order to write the test, you need to plan what the function will do - specifically what the parameters are and what it will return. Let's plan.

### Planning Your Function (Establishing Function Specifications)
Feel free to write your function to do whatever you like - from printing [ASCII Art](ttps://www.google.com/search?q=ASCII+art) to opening your favorite picture, to playing a song. Just make sure it is encouraging.

### Writing and Running the Test
The test will be a subtest in the aide_tutorial/tests/encouragements.py file. I chose to write a simple statement to my console, but I didn't know how to test the console's print output. Luckily, someone already had posted the [answer.](https://stackoverflow.com/questions/33767627/how-to-write-a-unittest-for-console-print) I decided to simply test to make sure my encouragement hadn't changed from the function to the output. Maybe this seems silly, but consider that by running the test, we also ensure that our library and the StringIO and sys library are all functioning correctly on a basic level. Such simple tests can be tremendously helpful in diagnosing new installs. [Here is more out writing great test cases.](http://docs.python-guide.org/en/latest/writing/tests/) When you finish making the test, you should run the tests again, and make sure your test is failing. This is part of a particular practice in TDD known as [Red-Green-Refactor](http://www.jamesshore.com/Blog/Red-Green-Refactor.html).

## Writing the Function
Now that 

You'll contribute right to the 

# The First Equation
# The First