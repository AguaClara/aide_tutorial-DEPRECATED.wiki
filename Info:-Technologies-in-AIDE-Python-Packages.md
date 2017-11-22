<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Development Technologies Used](#development-technologies-used)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Development Technologies Used
This page gives a short summary of all of the development technologies we use to ensure we are producing high quality, well-tested code.

<<<<<<< HEAD:Technologies-in-AIDE-Python-Packages.md
* **Auto documentation** - [Sphinx](http://www.sphinx-doc.org/en/stable/) automatically build documentation. The build triggers ReadTheDocs to build and host the documentation online. For instance, here is the current documentation for [aide_tutorial](http://aide-tutorial.readthedocs.io/en/)
* **Code coverage** - [CodeCov](https://codecov.io) tracks all the functions and classes and ensures that all code is properly covered by tests. Here is the report for [aide_tutorial](https://codecov.io/gh/AguaClara/aide_tutorial)
* **Code Testing** (Continuous Integration) - [TravisCI](https://travis-ci.org/) will test code once pushed to github, and report back as a comment on the commit. [aide_tutorial](https://travis-ci.org/AguaClara/aide_tutorial)
=======
* **Auto** documentation - [Sphinx](http://www.sphinx-doc.org/en/stable/) automatically build documentation. The build triggers ReadTheDocs to build and host the documentation online. For instance, here is the current documentation for [aide_tutorial](http://aide-tutorial.readthedocs.io/en/). Sphinx can and should be run locally before pushing altered documentation (including any changed doc strings.) Sphinx can do multiple useful things with its [extensions.](http://www.sphinx-doc.org/es/stable/ext/builtins.html). All global settings related to Sphinx can be found in any AIDE repo in /docs/setup.conf.  
* **Code coverage** - [CodeCov](https://codecov.io) tracks all the functions and classes and ensures that all code is properly covered by tests. Here is the report for [aide_tutorial](https://codecov.io/gh/AguaClara/aide_tutorial), for instance. All global settings related to codecov can be changed team-wide by navigating to codecov [team YAML](https://docs.codecov.io/v4.3.6/docs/codecov-yaml#section-team-yaml)
* **Code Testing** (Continuous Integration) - [TravisCI](https://travis-ci.org/) will test code once pushed to github, and report back as a comment on the commit. [aide_tutorial](https://travis-ci.org/AguaClara/aide_tutorial). All global settings related to TravisCI can be changed for each repository in the .travis.yml file 

>>>>>>> 8d6ba68047bb52e733050e1edeaf873f4165e11f:Info:-Technologies-in-AIDE-Python-Packages.md
