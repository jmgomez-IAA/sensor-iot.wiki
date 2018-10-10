Welcome to the sensor-iot wiki!

Git strategies for the project:

https://nvie.com/posts/a-successful-git-branching-model/

https://medium.freecodecamp.org/how-to-use-git-efficiently-54320a236369
To create a branch based on branch
git checkout -b new_branch base_branch

To merge two branches with a commit message.
 git checkout branch_stable
 git merge --no-ff modified_branch

To create a push of all the branches:
git push origin --all