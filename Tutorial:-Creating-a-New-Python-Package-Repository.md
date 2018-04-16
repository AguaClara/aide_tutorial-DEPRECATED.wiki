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

# Set the repository's dependencies
Within your repository, there should be a file called `setup.py`. Within `setup` in the file, there should be a variable called `install_requires` that is equal to a blank list. You should populate this list as shown [here](http://python-packaging-user-guide.readthedocs.io/requirements/), including bounds on versions if you are aware of version compatibility issues. Since requirements are pulled recursively, good place to start would be:
```python
install_requires=['aide_design']
```  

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
Once run, Sphinx will give you many options for the documentation. In general, I recommend choosing the default values (hit Enter) in most cases, but adding the extensions `autodoc`, `doctest`, `intersphinx`, `todo`, `coverage`, `imgmath`, `ifconfig`, and `viewcode`. 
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
You can add additional extensions later, if you don't choose them now. I also recommend using AguaClara for the author name. A sample of what you will see when you run `sphinx-quickstart` is given below:
```
Welcome to the Sphinx 1.6.3 quickstart utility.

Please enter values for the following settings (just press Enter to
accept a default value, if one is given in brackets).

Enter the root path for documentation.
> Root path for the documentation [.]: docs

You have two options for placing the build directory for Sphinx output.
Either, you use a directory "_build" within the root path, or you separate
"source" and "build" directories within the root path.
> Separate source and build directories (y/n) [n]: n

Inside the root directory, two more directories will be created; "_templates"
for custom HTML templates and "_static" for custom stylesheets and other static
files. You can enter another prefix (such as ".") to replace the underscore.
> Name prefix for templates and static dir [_]: _

The project name will occur in several places in the built documentation.
> Project name: <your_repository_name>
> Author name(s): AguaClara

Sphinx has the notion of a "version" and a "release" for the
software. Each version can have multiple releases. For example, for
Python the version is something like 2.5 or 3.0, while the release is
something like 2.5.1 or 3.0a1.  If you don't need this dual structure,
just set both to the same value.
> Project version []: <Name using [semantic versioning](https://semver.org/)>
> Project release []: <Same as the project version.>

If the documents are to be written in a language other than English,
you can select a language here by its language code. Sphinx will then
translate text that it generates into that language.

For a list of supported codes, see
http://sphinx-doc.org/config.html#confval-language.
> Project language [en]: en

The file name suffix for source files. Commonly, this is either ".txt"
or ".rst".  Only files with this suffix are considered documents.
> Source file suffix [.rst]: .rst

One document is special in that it is considered the top node of the
"contents tree", that is, it is the root of the hierarchical structure
of the documents. Normally, this is "index", but if your "index"
document is a custom template, you can also set this to another filename.
> Name of your master document (without suffix) [index]: index

Sphinx can also add configuration for epub output:
> Do you want to use the epub builder (y/n) [n]: n

Please indicate if you want to use one of the following Sphinx extensions:
> autodoc: automatically insert docstrings from modules (y/n) [n]: y
> doctest: automatically test code snippets in doctest blocks (y/n) [n]: y
> intersphinx: link between Sphinx documentation of different projects (y/n) [n]: y
> todo: write "todo" entries that can be shown or hidden on build (y/n) [n]: y
> coverage: checks for documentation coverage (y/n) [n]: y
> imgmath: include math, rendered as PNG or SVG images (y/n) [n]: y
> mathjax: include math, rendered in the browser by MathJax (y/n) [n]:
> ifconfig: conditional inclusion of content based on config values (y/n) [n]: y
> viewcode: include links to the source code of documented Python objects (y/n) [n]: y
> githubpages: create .nojekyll file to publish the document on GitHub pages (y/n) [n]: n

A Makefile and a Windows command file can be generated for you so that you
only have to run e.g. `make html' instead of invoking sphinx-build
directly.
> Create Makefile? (y/n) [y]: y
> Create Windows command file? (y/n) [y]: y

Creating file docs\conf.py.
Creating file docs\index.rst.
Creating file docs\Makefile.
Creating file docs\make.bat.

Finished: An initial directory structure has been created.
``` 
Other than that, I use all the default values in sphinx-quickstart. To auto-generate documentation for all modules and submodules, go to the root directory of your repository and run:
```
sphinx-apidoc -o docs/ <your_inner_package_directory>
```
Now you should see some additional rst files in your doc folder. Modify those as you see fit. To build the documentation locally, run the make file in docs with `make html` and sphinx will build your documentation. Note that when you push, ReadTheDocs will also use Sphinx to generate the same documentation [here.](http://aide-tutorial.readthedocs.io/)

# Create Test Files
Within the `tests` directory of your repository, you will want to write tests for your code. Information on this can be found [here](http://docs.python-guide.org/en/latest/writing/tests/).

# Final Test
Once your confident all the tests have passed, make a new v0.0.0 branch and push your first commit to this branch. Check that travisCI and CodeCov have started testing and analyzing, respectively. 

# Upload to pip
To upload the code to pip so it is available with a `pip install` command, see [here](http://peterdowns.com/posts/first-time-with-pypi.html). These instructions are slightly out of date, so refer to this [page](https://packaging.python.org/guides/migrating-to-pypi-org/#uploading) for details. Essentially, specifying the repository variables in your .pypirc is unnecessary (the instructions will point to a legacy system). Also, the registration step for both pypitest and pypi is now unnecessary, just upload directly. Be sure to register for an account on both pypitest and pypi, even though they look very similar (it's not a bad idea to use the same username/password for both in this case to avoid confusion).