# Introduction
This wiki entry will detail how to use and query the proposed time-tracking solution, [glass](https://github.com/timeglass/glass). Once set up, glass will run as a daemon (i.e. in the background without user intervention) and will watch for changes in the files in your codebase. Then, time spent working on particular files will be aggregated and appended to the user's git commit messages. In addition, it provides a querying system which will be useful for RA's and developers to understand how much time they have spent working. 

# Basic Setup
[Download](https://github.com/timeglass/glass/releases/tag/v0.6.0) and install the tool based on your operating system. Once that has happened, navigate to the `aide_tutorial` directory via the command line (i.e. the terminal for Mac/Linux users, and Git-Bash for Windows users). Run `glass init` in the directory to start glass. That's all you have to do! Now, your time spent working on a file will be included in your git commit messages. For further information on glass, check out the [official](https://github.com/timeglass/glass) glass page.

# Developer Usage
## Editing Time Submissions
You can edit your commit message and update glass's time summary. This should only be done if you feel glass did not track your time spent adequately. This may happen as glass has known bugs. 

There are two ways to do this: you can amend a previous commit (say you committed, saw what time glass reported, and wanted to change it retroactively) or you can do it for a new commit. For a previous commit, run `git commit --amend`. This will bring up a text editor where you can edit what glass logged your time as. For a new commit, run `git commit` without the `-m` flag and this will bring up the same screen where you can change the logged time. 

## Editing Time Submissions After Pushing to GitHub
In general, you should be 150% certain of what you are committing when you push to GitHub. It is a good developer practice to double-check your git log and the changes you made. If somehow you have pushed to GitHub with a time log that you feel is incorrect, there are (dangerous) ways to fix it. You should talk to Alyssa or Aadil if this happens. 

(I don't think we should provide a fix for this; if this happens they should just tell someone / make a GitHub issue with the commit in question and we can handle it manually. We probably should not promote rewriting git history as it can do some really nasty things to the git metadata and will require everyone who is working on that project to have to deal with those things).

# Querying
We will need to query the time data in order to get an idea of how much total time developers are spending on their projects. Glass provides a nice [guide](https://github.com/timeglass/glass/blob/master/docs/query.md) explaining all of their major query operations. 

The one I imagine to be most useful is where we want to see how much time a developer has spent since a particular date. That can be done with: 

```sh
git log --author=<developer-username> --since="aug 31" --pretty=%H | glass sum
```

For more queries, check out the official guide. 