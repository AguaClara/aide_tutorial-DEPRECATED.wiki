# Setup the Git Repo
Make a new repo under the desired organization and clone into that repo on your own machine. Now cd into the repo for the next step. 

# Scaffold the Folder Structure
We use [python-lib-generator](https://www.npmjs.com/package/generator-python-lib) (4.0.16 used last) to make the initial folder structure for the empty Python Package. Download with NPM globally, and follow the instructions on the [linked NPM](https://www.npmjs.com/package/generator-python-lib) page to generate the empty scaffold. Here's a summary of the options I used to make the aide_tutorial repository:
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
This library only uses GitLab, so we need to change all instances of GitLab to GitHub. This can be done easily with sublime or any powerful text editor. Now ensure that all links in README.md and CONTRIBUTING.md work. 

# Ensure CodeCov and Travis-CI know about your repo and you're authorized to push
## CodeCov 
CodeCov is used to ensure our code is properly covered by tests. This is how we ensure code quality. You'll need to sign up for CodeCov with your github sign-in, and then install locally and set your usage token like [this](https://github.com/codecov/codecov-python/blob/master/README.md#usage). 
## TravisCI
TravisCI (Continuous Integration) automatically runs tests on a remote machine anytime a pull request is made, and then submits the result of the tests as a comment to the pull request, thus ensuring code quality before a push is made to production.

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
# Final Test
Once your confident all the tests have passed, make a new v0.0.0 branch and push your first commit to this branch. Check that travisCI and CodeCov have started testing and analyzing, respectively. 