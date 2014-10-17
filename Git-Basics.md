Here is an [interactive Git tutorial](https://try.github.io/levels/1/challenges/1).

You can also skim through [this guide](http://www.vogella.com/tutorials/Git/article.html).

Another [good guide](https://learn.sparkfun.com/tutorials/using-github-to-share-with-sparkfun) by SparkFun.

# Git Basic Workflow
This is an example of what you should do each time you sit down to work on the code. Committing often is preferable to committing infrequently. A good rule of thumb is to commit each time you finish a "feature" or when you finish one particular task in the code you are working on.
- `$ git pull origin master` *(Ensures you have the latest copy of the code on your computer.)*
- Do your work. For example, change `file1.c` and `file2.h`.
- `$ git pull origin master` *(Again, checks for any new commits from other contributors.)*
- `$ git add file1.c file2.h` *(Tells git that you want to commit these, and only these, files.)*
- `$ git commit -m "Enter a good commit message here. (See below)"` *(Commits your changes)*
- `$ git push origin master` *(Pushes your new commit to master branch of the online repository)*

If you are using a GUI, you won't need to use these terminal commands but the process is similiar. It is very important to be sure to only commit the files that you want changed. If a bunch of XML configuration files were automagically changed by MPLAB, for example, you should not commit those changes.

# Common Problems
[Git Flight Rules](https://github.com/k88hudson/git-flight-rules) Contains answers to many common git questions.

## Automatic Merge Commits
If you try to commit and something like [this](https://github.com/mass/illini-motorsports/commit/e204ba79dc1cd5ac46f447cf9ac181b125d58260) automatically shows up, you haven't pulled the latest version of the repo. To fix this problem, abort the commit and run this command: `$ git pull --rebase`. This will "rewind" your changes, pull the latest version of the repo, and apply your changes on top of that.

# Branching
When starting work on a new board's code or a large overhaul of an existing one, it's best to do the work on a separate branch. This way, we can ensure that the `master` branch always has code that compiles and ideally is in a working or semi-working condition. If the change you are going to make is small or can be done in one or two commits, it is fine to do the work on the `master` branch.

## Example:
```
$ git pull origin master
$ git branch new-branch
$ git checkout new-branch
```
Now you can do all work on and commit to the new branch. When the code is finished, click the "Compare and Pull-Request" button on Github. If the branch can be automagically merged, merge `new-branch` into `master` and delete `new-branch`. If there are merge conflicts, you will have to merge `master` into `new-branch` and fix the conflicts before coming back to the pull request page and finishing the merge.
