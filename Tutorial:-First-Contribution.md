<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Learning Objectives](#learning-objectives)
  - [Time Required](#time-required)
  - [Technical Pre-requisites](#technical-pre-requisites)
  - [Summary](#summary)
  - [Terms](#terms)
  - [Additional Notes](#additional-notes)
- [Cloning, building and testing this package](#cloning-building-and-testing-this-package)
- [Writing an Encouragement](#writing-an-encouragement)
  - [Writing the Test](#writing-the-test)
    - [Planning Your Function (Establishing Function Specifications)](#planning-your-function-establishing-function-specifications)
    - [Writing and Running the Test](#writing-and-running-the-test)
  - [Writing the Function](#writing-the-function)
- [Documentation](#documentation)
- [Pushing to Git](#pushing-to-git)
- [TravisCI and CodeCov](#travisci-and-codecov)
- [Conclusion](#conclusion)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->



## Learning Objectives

### Time Required
This tutorial is designed to take about an hour. However, this can vary greatly depending on how much you read in the linked docs, how much you play around with the various tools, and how much prior coding experience you have. 

### Technical Pre-requisites
* [git](https://desktop.github.com/) installed (either Desktop or git bash)
* [Anaconda3](https://www.anaconda.com/download/) installed

### Summary
The goal of this tutorial is to walk through the ideal contribution procedure for any code contribution and to introduce some coding best practices. In summary, you will:
1. Clone and setup this repo on your computer
2. Write a test case for your new function
3. Write a function
4. Commit and push your code to a new branch

### Terms
By the end of the tutorial, you should have an understanding of how the following terms fit into the AIDE development system:
* Continuous Integration - specifically TravisCI
* Code coverage - specifically CodeCov
* GitHub/Git branches, issues, pull requests, cloning, committing
* Virtual Environments
* Test Driven Development (TDD)

### Additional Notes
* When possible, I review and link to other documents that are already written. My goal is to reduce replication and to keep this document short and manageable. Use these links to learn more!
* If you have an issue with these instructions, PLEASE write an issue, and we'll get right on it.
* Throughout your AIDE contribution future, use this tutorial as a reference for contributing features and bug fixes.

## Cloning, building and testing this package
Well-documented code bases will always have a README in the root directory. This is your starting point for downloading, running and contributing to the package. Likewise, aide_tutorial has a README in the top level. You will be contributing code, so follow the [contributing instructions!](https://github.com/AguaClara/aide_tutorial/blob/master/CONTRIBUTING.md). Make sure to complete ALL of the instructions up to running the tests and make sure that the tests all pass (in the output of your terminal)! Once the tests run and pass, install the aide_tutorial package to your system with:
```
python setup.py install
```
This command creates a distribution and copies the distribution to your python site-packages directory. It will create a build/ folder in your downloaded repo. This folder should not be tracked in GitHub, as it does not contain source code. For more on setup.py, [visit here](https://docs.python.org/3/install/index.html).

Lastly, you should checkout the branch that you plan to write your code in. The branch is called encouragements, and you can switch by typing `git checkout encouragements`

## Writing an Encouragement
Now it's time to write your first encouragement function! Writing code can be frustrating and the days can seem to take forever. In moments when all seems lost, a piece of encouragement from your past self can be just the ticket to get you over the hump. You should first try to run my piece of encouragement by running the following in your python terminal to import the encouragements submodule and run the function ethan92429:
```
from aide_tutorial import encouragements as enc
enc.ethan92429()
```
And see what comes out. 

### Writing the Test
The first step of any code development is to write your test case. If you're wondering why, read about [Test Driven Development (TDD)](https://en.wikipedia.org/wiki/Test-driven_development) (in summary, it makes you a better and faster programmer). As you might be thinking, in order to write the test, you need to plan what the function will do - specifically what the parameters are and what it will return. Let's plan.

#### Planning Your Function (Establishing Function Specifications)
Feel free to write your function to print whatever you like - from printing [ASCII Art](ttps://www.google.com/search?q=ASCII+art) to your favorite quote. It should be a simple function that is easy to test. Just make sure it is encouraging, perhaps not like this cat...

    Zzzzz  |\      _,,,--,,_        +-----------------------------+
           /,`.-'`'   ._  \-;;,_    | Why is there always a cat   |
          |,4-  ) )_   .;.(  `'-'   | on whatever you're editing? |
         '---''(_/._)-'(_\_)        +-----------------------------+

#### Time-Tracking Setup
The first thing you will need to do when working on AguaClara code is set up the tool that will be used to track the amount of time you spend working. For this, we will be using a tool called [glass](https://github.com/timeglass/glass) which requires minimal effort to set up and get started. [Download](https://github.com/timeglass/glass/releases/tag/v0.6.0) and install the tool based on your operating system type. Once that has happened, navigate to the `aide_tutorial` directory via the command line (i.e. the terminal for Mac/Linux users, and Git-Bash for Windows users). Run `glass init` in the directory to start glass. That's all you have to do! Now, your time spent working on a file will be included in your git commit messages. For further information on glass, check out our [extended guide](https://github.com/AguaClara/aide_tutorial/wiki/Tutorial:-Automated-Time-Tracking-via-Glass) and the [official](https://github.com/timeglass/glass) glass page.

#### Writing and Running the Test
The test will be a subtest in the aide_tutorial/tests/encouragements.py file, so you'll need to open that file with your favorite IDE. I included a test_TODO subtest that you can copy and then change to match your particular encouragement. All of your code should live within your copied test_TODO function.  [Here is more about writing great test cases.](http://docs.python-guide.org/en/latest/writing/tests/) When you finish making the test, you should run the tests again, and make sure your test is failing. This is part of a particular practice in TDD known as [Red-Green-Refactor](http://www.jamesshore.com/Blog/Red-Green-Refactor.html).

To run only your specific test, use the following command (run from the repo root directory):
```
python tests/test_encouragements.py TestEncouragements.<your subtest name, for instance, ethan92429>
```

**Example:**

For my encouragement, I chose to write a simple statement to my console, but I didn't know how to test the console's print output. Luckily, someone already had posted the [answer.](https://stackoverflow.com/questions/33767627/how-to-write-a-unittest-for-console-print) I decided to test my encouragement printout hadn't changed from the function to the output. Maybe this seems silly, but consider that by running the test, we also ensure that our library and the StringIO and sys library are all functioning correctly on a basic level. Such simple tests can be tremendously helpful in diagnosing new installs. By writing the test, I also learned that the print function automatically appends a new line (\n).

### Writing the Function
Now that your tests are failing, you have to write something that can satisfy them. Your encouragement function should be called <your_username>() such that to run the encouragement, one could type:
```
aide_tutorial.encouragements.<your_username>
```
Like you did for your test, please copy the TODO function in encouragements and make it your own, leaving the original TODO function at the end of the encouragements.py file. The final step is to ensure your tests now pass. You might have to change the function and/or the test case to get the test case to pass.

## Documentation
Now, make sure to document your code with doc strings. If you do this properly, your documented function declaration will eventually show up [here](http://aide-tutorial.readthedocs.io/en/stable/aide_tutorial.html#aide_tutorial.encouragements) when merged into master. Doc strings are special comments that our automatic documenting engine (Sphinx) can sense and turn into smart documentation. They drastically reduce state duplication (copy and pasting) and this step gets triggered when a build is pushed to master. The doc string is delineated by triple double quotes surrounding a comment directly after the function declaration. Here is an example doc string for a *funky* function.
```
import numpy as np
def funky(a,b):
    """
    Returns a random number in the funky range (between a and b)
    """
    return a+np.random.rand()*(b-a)
```

## Pushing to Git
Once you're satisfied with your code, your tests pass, and you're feeling encouraged, it's time to submit the code. 

In summary, AIDE uses a feature-branch -> version-branch -> master-branch progression. It is a slightly simpler version of the Git branching strategy recommended [here.](http://nvie.com/posts/a-successful-git-branching-model/) This means that first something (a feature or a hotfix) is introduced into a new branch. Only when the author is convinced that the feature is ready to integrate into the next version of production code, they submit a pull request to the next version branch. When AIDE is ready to deliver the next version of production code, the administrators will submit the version branch for a merge, and only after extensive testing and review, will merge into the master branch and update the various other code distribution avenues. For complete details, see the wiki page: "Tutorial: Shipping Out Production" 

For this tutorial, you will just need to push your code to the encouragements feature branch. To do this, you'll need to ensure you're on the encouragements branch. If `git status` reveals you are on master, switch to encouragements with:
```
git checkout encouragements
```
Now add encouragements.py and test_encouragements.py to git, commit, and push:
```
git add aide_tutorial/encouragements.py tests/test_encouragements.py
git commit -m "my commit message"
git push
```
If you are new to Git, this may be a bit overwhelming. Please ask for help in issues and we'll respond quickly. A good starting point for a high-level understanding of Git is [here.](https://www.sbf5.com/~cduan/technical/git/) Its quite possible that someone else has updated the remote version of the encouragements branch and git will ask you to pull the new version. If this is the case, you might have to [resolve a merge conflict.](https://help.github.com/articles/resolving-a-merge-conflict-using-the-command-line/)

## TravisCI and CodeCov
Once you push to the encouragements branch, you should be able to check up on whether the build passed and if the tests fully cover aide_tutorial in [TravisCI](https://travis-ci.org/AguaClara/aide_tutorial/branches) and [CodeCov,](https://codecov.io/gh/AguaClara/aide_tutorial/branches) respectively. 

**TravisCI** builds your package and runs the test cases in many different environments to make sure that your build will work wherever it needs to, across multiple systems. If all the builds pass, it is highly likely your code will work in many different systems, and signifies to the code reviewers that nothing is broken. 

**CodeCov** ensures that all functions and classes are fully covered by your unittests. CodeCov enforces that we are practicing good test driven development. 

If both TravisCI and CodeCov suggest the updated encouragements branch is passing and covered, you've successfully completed the tutorial! 

## Conclusion
Although the process to submit production code can seem long and arduous, it is necessary to maintain code quality. After a few contributions, I'm hoping you'll come to appreciate the various checks and safeguards that a development strategy like this imposes. If you have any recommendations, errors or comments about this tutorial, please write an issue in the aide_tutorial issues tracker. Now, have some cake from Susie.

         *                                             *
                                               *
                    *
                                  *
                                                            *
         *
                                                  *
             *
                           *             *
                                                     *
      *                                                               *
               *
                               (             )
                       )      (*)           (*)      (
              *       (*)      |             |      (*)
                       |      |~|           |~|      |          *
                      |~|     | |           | |     |~|
                      | |     | |           | |     | |
                     ,| |a@@@@| |@@@@@@@@@@@| |@@@@a| |.
                .,a@@@| |@@@@@| |@@@@@@@@@@@| |@@@@@| |@@@@a,.
              ,a@@@@@@| |@@@@@@@@@@@@.@@@@@@@@@@@@@@| |@@@@@@@a,
             a@@@@@@@@@@@@@@@@@@@@@' . `@@@@@@@@@@@@@@@@@@@@@@@@a
             ;`@@@@@@@@@@@@@@@@@@'   .   `@@@@@@@@@@@@@@@@@@@@@';
             ;@@@`@@@@@@@@@@@@@'     .     `@@@@@@@@@@@@@@@@'@@@;
             ;@@@;,.aaaaaaaaaa       .       aaaaa,,aaaaaaa,;@@@;
             ;;@;;;;@@@@@@@@;@      @.@      ;@@@;;;@@@@@@;;;;@@;
             ;;;;;;;@@@@;@@;;@    @@ . @@    ;;@;;;;@@;@@@;;;;;;;
             ;;;;;;;;@@;;;;;;;  @@   .   @@  ;;;;;;;;;;;@@;;;;@;;
             ;;;;;;;;;;;;;;;;;@@     .     @@;;;;;;;;;;;;;;;;@@@;
         ,%%%;;;;;;;;@;;;;;;;;       .       ;;;;;;;;;;;;;;;;@@;;%%%,
      .%%%%%%;;;;;;;@@;;;;;;;;     ,%%%,     ;;;;;;;;;;;;;;;;;;;;%%%%%%,
     .%%%%%%%;;;;;;;@@;;;;;;;;   ,%%%%%%%,   ;;;;;;;;;;;;;;;;;;;;%%%%%%%,
     %%%%%%%%`;;;;;;;;;;;;;;;;  %%%%%%%%%%%  ;;;;;;;;;;;;;;;;;;;'%%%%%%%%
     %%%%%%%%%%%%`;;;;;;;;;;;;,%%%%%%%%%%%%%,;;;;;;;;;;;;;;;'%%%%%%%%%%%%
     `%%%%%%%%%%%%%%%%%,,,,,,,%%%%%%%%%%%%%%%,,,,,,,%%%%%%%%%%%%%%%%%%%%'
       `%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%'
           `%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%'
                  """"""""""""""`,,,,,,,,,'"""""""""""""""""
                                 `%%%%%%%'
                                  `%%%%%'
                                    %%%     Susie Oviatt
                                   %%%%%
                                .,%%%%%%%,.
                           ,%%%%%%%%%%%%%%%%%%%,


