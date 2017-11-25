![Atom Logo](http://www.prototypingwithframer.com/wp-content/uploads/2015/07/atom-logo.jpg)



# Learning Objectives
* Understand the difference between an IDE and a text editor
* Understand how Atom plugins work and be able to search, install, and use the
plugins as necessary
* Update Atom so that it is in sync with the official AguaClara sync-settings file
* Learn Atom basics such as: linting files, opening projects, refactoring variable
and function names, find and replace text,, opening the terminal, running code
with Hydrogen

# Atom: Text Editor or IDE?
Which program a coder decides to write their code in defines the tools at their
disposal. This program could be a simple text editor, such as Notepad, Textedit
or Sublime, that is light on tools but blazingly fast. But on the other hand,
text editors often don't have the tools that would make your life simpler.
Alternatively, a coder could use a fully featured Integrated Development
Environment (IDE) that comes equipped with tools for running code directly
within the IDE itself, intelligently refactoring code, and complex file linting.
If the IDE has too many tools, it's apt to be computationally slow, confusing
and buggy. Atom attempts to strike the text editor/IDE balance by letting users
define exactly how many tools they need by installing open-source packages that
extend the Atom platform. Vanilla Atom starts as a blazingly fast text editor,
but begins to lean towards the usefulness of an IDE as you add plugins to suit
your needs. You could even write your own plugin! Atom's catch phrase says it
all:

**"A hackable text editor for the 21st Century."**

We use Atom at AguaClara for several reasons:
* Atom is supported by Github and therefore a stable platform that natively works
with our Version Control System (VCS)
* Atom is open source, and thus is inline with AguaClara's commitment to open
source technology
* AguaClara can customize Atom to its unique coding environment and share that customization with all students to enable easy collaboration
* Atom is blazingly fast

[**To read more about why we chose atom and how to do most anything in Atom,
check out the Atom Flight
Manual!**](http://flight-manual.atom.io/getting-started/sections/why-atom/)

# Setting Up Atom for AguaClara Development
Below are the steps for installing atom and syncing your settings/ package list
with the most recent AguaClara Atom configuration.
1. Download [Atom here](https://atom.io/) and follow the installer instructions
2. Install the sync-settings plugin by following the installation and the first
three steps of the setup section of the [sync-settings
readme](https://atom.io/packages/sync-settings). (Note you can install either
through the command line OR through Atom directly.)
3. We will use the `Sync Settings: Fork` command in Atom to sync your Atom
settings to the official settings for AguaClara. To run a command in Atom, open
the command palette by pressing `cmd + shift + P` on mac, or `cntrl + shift + P`
on Windows, and search for the `Sync Settings: Fork` command. Atom should prompt
for a Gist ID. This ID will point to the [AguaClara Atom Settings
Gist](https://gist.github.com/ethan92429/8cb1fed2721e41873e9bcb315c804579).
Enter `8cb1fed2721e41873e9bcb315c804579` for the Gist ID.
4. Now sync-settings should pop up a few messages about the progress of
installing the new settings and the required packages. The packages commonly
don't install until you restart Atom, so go ahead and do that until you see
messages about the various packages install.

# Atom Basics
Please add to [this issue](https://github.com/AguaClara/aide_tutorial/issues/12) to suggest things you'd like to add to this tutorial.
Either things you want to know how to do in Atom that you think would be useful,
or things you know how to do in Atom that you would like to share.
