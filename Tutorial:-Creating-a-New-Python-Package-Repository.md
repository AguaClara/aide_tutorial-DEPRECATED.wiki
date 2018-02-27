<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Setup the Git Repo](#setup-the-git-repo)
- [Scaffold the Folder Structure](#scaffold-the-folder-structure)
- [Change GitLab to GitHub](#change-gitlab-to-github)
- [Ensure CodeCov and Travis-CI know about your repo and you're authorized to push](#ensure-codecov-and-travis-ci-know-about-your-repo-and-youre-authorized-to-push)
  - [CodeCov](#codecov)
  - [TravisCI](#travisci)
- [Create virtual environment](#create-virtual-environment)
- [Final Test](#final-test)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Setup the Git Repo
Make a new (empty) repo under the desired organization and clone into that repo on your own machine. Now cd into the repo for the next step. 

# Scaffold the Folder Structure
Begin by installing [Node.js and NPM](https://docs.npmjs.com/getting-started/installing-node) if you do not already have them installed. If you do, be sure to update them with the command `npm i -g npm`. We use [python-lib-generator](https://www.npmjs.com/package/generator-python-lib) (4.0.16 used last) to make the initial folder structure for the empty Python Package (following instructions based on the [generator's page](https://www.npmjs.com/package/generator-python-lib)). 

Begin by installing Yeoman (which will run the generator) with `npm i -g yo`. Then download the generator for Yeoman with NPM globally using `npm install -g generator-python-lib`.

To generate the empty scaffold, run `yo python-lib` within your local repository. Before running the generator, the repository should be empty. Here's a summary of the options that I used and should generally be used when creating a Python package repository for the AguaClara Team:
```
E:/Users/Ethan/AguaClara/AIDE/aide_tutorial$yo python-lib          

     _-----_     
    |       |    ╭──────────────────────────╮
    |--(o)--|    │   Welcome to the python  │
   `---------´   │    library generator!    │
    ( _´U`_ )    ╰──────────────────────────╯
    /___A___\   /
     |  ~  |     
   __'.___.'__   
 ´   `  |° ´ Y ` 

? Name of your project aide_tutorial
? Your full name AguaClara
? Your e-mail address aguaclara@cornell.edu
? Your GitLab username AguaClara
? Your CI provider Travis CI
? Your website (optional): http://aguaclara.cornell.edu/
? Which license do you want to use? MIT
   create .coveragerc
   create .pylintrc
   create requirements-dev.txt
   create requirements.txt
   create setup.py
   create tox.ini
   create .travis.yml
   create .gitattributes
   create .gitignore
   create aide_tutorial/__init__.py
   create aide_tutorial/utils.py
   create tests/test_utils.py
   create CONTRIBUTING.md
   create README.md
   create tests/__init__.py
   create LICENSE
```

# Change GitLab to GitHub
This library only uses GitLab, so we need to change all instances of GitLab to GitHub. This can be done easily with sublime or any powerful text editor. If you are using Atom, you can open the folder and type `CTRL+SHIFT+f`, which will allow you to find and replace all instances of 'gitlab' with 'github'. Now ensure that all links in README.md and CONTRIBUTING.md work. 

# Finish up with python-lib
Do all the things mentioned within the python-lib readme [here](https://www.npmjs.com/package/generator-python-lib), but make sure to make the virtual environment with conda as mentioned below. 

# Ensure CodeCov and Travis CI know about your repo and you're authorized to push
CodeCov and Travis CI are extensions to GitHub, and you can join them by logging into them through GitHub. You will need permissions on GitHub in order to use these features on a repository.
## CodeCov 
CodeCov is used to ensure our code is properly covered by tests. This is how we ensure code quality. You'll need to sign up for CodeCov with your github sign-in, and then install locally and set the usage token you're given for your repository like [this](https://github.com/codecov/codecov-python/blob/master/README.md#usage). 
## TravisCI
Travis CI (Continuous Integration) automatically runs tests on a remote machine anytime a pull request is made, and then submits the result of the tests as a comment to the pull request, thus ensuring code quality before a push is made to production. Within Travis CI, you will need to flick the repository switch on for the repository. Be sure to search for the repository under the AguaClara organization rather than your personal account.

# Create virtual environment
You should have a virtual environment for each python package you're developing on to ensure you are using the correct dependency versions and to isolate your package. You can either use Conda or Pip. We use Conda. 

You can use conda to create this virtual environment with the following command:
```
conda create python=3.6.0 -n aide_tutorial
```
You can then use your pip within the new virtualenv to install all dependencies specified in requirements-dev.txt with:
```
pip install -r requirements-dev.txt
```
Once your development dependencies are install you can run your library's unit tests:
```
python setup.py test
```
Now continue following the python-lib-generator from [here](https://gitlab.com/hyper-expanse/generator-python-lib/blob/master/README.md#L79)
# Auto Documentation
You'll want to install Sphinx into the repository (This is installed when you run generator-python-lib, but if you need to install sphinx onto your machine, go [here](http://www.sphinx-doc.org/stable/install.html).) Do this by running:
```
sphinx-quickstart
```
I recommend using AguaClara for the author name, and electing to use the following extensions:
```
extensions = [
    'sphinx.ext.autodoc',
    'sphinx.ext.doctest',
    'sphinx.ext.intersphinx',
    'sphinx.ext.todo',
    'sphinx.ext.coverage',
    'sphinx.ext.imgmath',
    'sphinx.ext.ifconfig',
    'sphinx.ext.viewcode',
]
``` 
Other than that, I use all the default values in sphinx-quickstart. To auto-generate documentation for all modules and submodules, go to the root directory and run:
```
sphinx-apidoc -o docs/ <your_inner_package_directory>
```
Now you should see some additional rst files in your doc folder. Modify those as you see fit. To build the documentation locally, run the make file in docs with `make html` and sphinx will build your documentation. Note that when you push, ReadTheDocs will also use Sphinx to generate the same documentation [here.](http://aide-tutorial.readthedocs.io/)

# Final Test
Once your confident all the tests have passed, make a new v0.0.0 branch and push your first commit to this branch. Check that travisCI and CodeCov have started testing and analyzing, respectively. 

# Upload to Pip
To upload the code to pip so it is available with a `pip install` command, see [here](http://peterdowns.com/posts/first-time-with-pypi.html)