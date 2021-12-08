Welcome to the santa-s-kitchen-helper wiki!

### How to pull!
Here is a small step-by-step on how to handle pulling, commiting, pushing and merging in order to limit the amount of merge conflicts we get.

1. Make sure you are working on your own branch. You can always do `git status` to make sure you are on the right branch
1. Always pull from main before starting, that way you make sure that your own branch is up to date. Command: `git pull origin main`
1. Code away to your heart's content
1. Add the files you have changed.  Quick way is `git add .`
1. Commit your changes, here it may be a good idea to check the branch again, just to be sure. Do a `git status` follow by a `git commit -m "message"` (try to be specific here and explain what this commit does, rather make multiple commits with small changes and specific message than one big commit)
1. Push your changes to GitHub on your own branch using `git push` (Here git may tell you to first set your upstream origin. Enter the command suggested by git to do so. This will only happen the first time)
1. Now head over to GitHub and click on the Pull requests tab. Here you should get a notification that there has been changes to a branch. Click the green button to make a pull request from this branch.
1. Here you can add comments, and if you want someone in particular to review the code you can add that in the menu to the right. Otherwise just make sure you are targeting the main branch and create the pull request. Someone will then review it and merge it if there is no conflict.

### In case of a conflict
If you get a merge conflict when creating your pull request, the easiest way to handle it is to go back to your workspace and do the following
1. Make a `git pull origin main` to get the latest data from the main branch.
1. It will now tell you that there is a conflict. You will get a side by side review of the differences in the code. You have three options: Keep version one, version two or both. Technically there is a fourth options which is to manually correct everything to make sure all changes get saved they we want them to.
1. Once the conflict is resolved and everything is the way we want it to be. simply add, commit and push to your branch. 
1. Hop on back to GitHub, and the conflict should be magically resolved and your pull request ready for merging.
