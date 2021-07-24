# Using SourceTree

Since I keep getting confused about certain git commands within SourceTree, I have decided to write an article laying out some common tasks as a reference for when I forget them.

## Updated Feature Branch with Changes to Development Branch

This task seems to always confuse me.  I will probably need to reference this more than anything else.  Some times you will have changes in the development branch that are not integrated into your feature branch due to merged pull requests.  Below are the steps you need to follow in order to accomplish this.

- Check out the feature branch you want to update
- Right click on the Development Branch
- Select "Rebase current changes onto Development"
- Mission Accomplished

I need this set of instructions because I always get it backwards.  I always think that the onto means my target branch.  That is not the case.

## Interactive Rebase

Some times when working on a branch we may tend to try some experimental things.  We might end up with a messy sequence of commits.  Instead of merging these messy commits into our develop and master branches, we might want to clean them up.  It makes each list of commits easier to follow for each feature.  In order to perform a successful interactive rebase in SourceTree, you must:

- Ensure that none of the commits you want to rebase have been pushed to the remote
- From the History Workspace, right click on the commit you want to start the rebase (typically earliest commit unique to your branch)
- Select "Rebase children of <commit Id> interactively...
- From the interactive rebase window, you can edit a commit message and merge commits together with "Squash with previous"
- Note that when Squashing two commits together, the primary commit message will inherit the commit message from the more recent commit