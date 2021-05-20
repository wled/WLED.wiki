# Managing a Forked Branch

If you plan to submit a PR bigger than a simple change in one file, here is a short intro about how to do a clean PR.

* Fork the WLED repository in Github (by clicking the "Fork" button in the upper-right corner of GitHub)
* Clone your repository locally via `git clone https://github.com/<github_user>/WLED.git` (replacing `<github_user>` with your GitHub Username) and work on your local copy
* Add the upstream repository via `git remote add upstream https://github.com/Aircoookie/WLED.git`
* Ensure you are on the `master` branch via `git checkout master`
* Create and change to a new branch via `git checkout -b <temp_branch>` (replacing `<temp_branch>` with the name you want to use for your temporary branch) to create a working branch where you can push commits
* Set the upstream branch via `git push --set-upstream origin <temp_branch>` (replacing `<temp_branch>` with the name you used in the previous step)
* Work on your local version and push as many commits as you want

When you think it is ready to merge and submit a PR:

* Return to the `master` branch via `git checkout master`.  This will not erase any committed changes you have made.
* Ensure your `master` branch is up-to-date with the latest changes via `git pull upstream master`
* Update your fork of WLED by running `git push`
* Create a new branch to be used for your PR via `git checkout -b <pr_branch>` (replacing `<pr_branch>` with a new branch name, which must be different from `<temp_branch>`)
* Set the upstream branch via `git push --set-upstream origin <pr_branch>` (replacing `<pr_branch>` with the name you used in the previous step)
* Merge the edits but be sure to remove the history of your local commits via `git merge --squash <temp_branch>` (replacing `<temp_branch>` with the branch name you used earlier)
* Create a new commit containing all of your merged changes via `git commit -m "<Message>"` (replacing `<Message>` with information regarding the contents of your changes)

Now you have a clean single commit from which you can create the PR on the WLED Github