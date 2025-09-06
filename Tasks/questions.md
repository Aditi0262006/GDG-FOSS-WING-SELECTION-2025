### Answer the following questions in you own words.

> It's not necessary that you havee to know and answer all the questions. Just answer the ones
> you know and write in your own words.

1. Give the difference between the remotes - upstream and origin - with an example.

You answer:
The origin is the name given to the repository that I forked and cloned from someone else's account to my account. It denotes the copy of the main project on my account that I'll clone on my device and make changes to. All the changes I make in origin are updated on my forked repository on my account. Whereas the upstream is the original project repository from where I forked the project on my account. We always push the changes to origin and not to upstream instead we integrate the changes to our forked repository from the upstream by using commands like pull or fetch to keep our remote origin updated to all the latest changes made on the upstream.
Example : Just as in this case the main project was on the github account whilstsomebody so that's the upstream but then I forked it to get a copy of the same on my Github account and cloned it to make changes locally, so, that's the origin, now all what changes I'll be making will be pushed on my account and then I'll have to create a pull request to submit all the changes, I made in the origin, into the upstream.

2. You have two branches A and B and you have currently made some changes in branch A.
You want to move into branch B but do not want to commit the current changes in branch A.
What will you do?

You answer:
To resolve this issue we can use the stash command in git which allows us to save the changes without commiting them. For that once we make changes in branch A we can just pass the 'git stash' command this will temporarily store all the changes made without committing it and we can then switch to branch B. Also when done with branch B and if we now want some more changes in A or to restore the stashed ones, we simply pass the 'git stash list' and 'git stash apply' and all the previously made changes will again be visible in the branch A files.
Also if just simply switching a branch and there are different files in both branches A and B then we can also use the 'git checkout' command but if the same files exist then checkout doesn't allow switching without commiting or stashing. So it's always preferred to use stash in such cases.

3. You were assigned a work to implement a feature and create a PR to your organization's remote repository.
For this you made a branch (say A) and made some changes and commited them. Now you moved to some other branch 
(say B) to do some other assigned work. But later you realisd that have to complete the task assigned earlier 
first and commited some changes in branch B which are meant for branch A. How will you use git to bring the 
changes from branch B to branch A?

You answer:

3. What is the difference between fetching changes and pulling changes?

Your answer:
The difference between fetching and pulling changes majorly lies in whether the changes are downloaded at your working directory or not. When we use the fetch command the changes are not downloaded to the local repo there are just showed if the remote repo has been changed and then if we want those changes to be updated on our local repo we will have to merge those changes to our local repo to be shown on the working directory but when we use the pull command all the latest changes that have been made in the remote repository are updated on our local working directory at once when used the pull command. Pull command is basically like an advanced form of fetch command i.e. PULL = FETCH + MERGE. Fetch is kind of safe and non intrusive as it doesn't directly change your local project but if you want them instantly, using pull is more considerable.

Example : Consider a case if there's an upstream remote X with 16 lines of code in it. I've forked and cloned it to make changes locally but now the maintainer has deleted the line number 9 from the main project so now if I pass the fetch command it will display that the main project has been changed but I won't see the changes on my device, for that I'll have to pass another merge command and  then the changes will be visible on my device as well but instead of doing this if I use the pull command, all the changes will be shown and get downloaded at the same time on my device

4. What does -i flag stand for? What is it's significance in git?

You answer:
The -i flag stands for interactive commands. I've mostly seen it being used along as 'git add -i'. The 'git add .' directly stages all the files altogether in a single commit but when we use -i flag along with it, it shows all the file status(changed, staged, unstaged) and allows staging and commits separately instead of a single commit.

5. You are working in an organization that follows very strict guidelines for PRs and commits.
You made three commits in your PR and the maintainer says you were supposed to make a single commit.
What will you do in this case?

You answer:
We can use the git squash command in such cases where we have to combine many commits into a single commit. Squash is used for works similar to merge and rebase just with a slight difference. For that we'll first switch to the feature branch using 'git checkout<branch>' then we'll use the 'git rebase -i HEAD~3' (3 as there are 3 commits to squash) now for any two of the commits, pass 'squash<commit> -m "" ' and then 'git push origin <branch> --force' (force as branch commit history is changed). Now there will be a single commit with a new message if required as those two commits have been squashed to the one commit among the 3 commits previously.


6. Explain `git merge` and `git rebase` with example(s).

You answer:
Both of these are used when you want to link back the side or feature branches to the main branch.
Merge -  It creates a different merge commit to commit all the feature branch commits to the main branch, it's more like creating a knot between branches. Here the branching is retained.
Example: If there's a main branch with a X commit and then we create a feature branch with A,B commits and also parallely we made Y commit in the main branch so now to if we apply the git merge then a merge commit(new, knot) Z will be created that will be linked to the Y and B commits.  
--X--Y--Z--
  '-A-B-'
Rebase - Unlike merge, it directly applies one branch over the other main branch i.e. there is no different merge commit or knots. Here the branching history is not retained so it's like a linear commit all throughout the main branch.
Example: In the previous merge eg. If we apply the git rebase, then the new merge commit Z won't be made; instead the entire branch will be applied ahead of the X and Y commits. It would look like --X--Y--A--B--

7. Write the flow how you create a repository and push changes to it. Also mention the commands used at each step.

You answer:
-> git init : initializes a git repo
-> git remote add origin <" your project url"> : this will link a local repo to the remote repo(we can also make a repository manually by forking and cloning it)
-> git add . : Adds new files or changed files to staged area
-> git commit -m "" : saves the added or changed files with a proper commit message if required.
-> git push -u origin main : push all the changes made in the local repo to the original repo

8. How would you prevent a file or folder from getting tracked by git?

Your answer:

9. You did not implement the step you mentioned in question 8 and now you have committed and pushed your database's
secret key to the github. How will you remove the key from your git's commit history to avoid any misuse?

You answer:

---