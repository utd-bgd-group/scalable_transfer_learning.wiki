# [Installation and Usage](https://github.com/utd-bgd-group/scalable_transfer_learning/wiki/%E5%AE%89%E8%A3%85%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)
# [Test Plan](https://github.com/utd-bgd-group/scalable_transfer_learning/wiki/Test-Plan)


## How to Fork a Repository and Create Pull Requests (v2.0)

1. Identify the Github Repository that you want to contribute to, and click the "Fork" button to create a clone of the repository in your own Github account

2. This will create an exact copy of the repository in your own account

3. Choose the SSH URL so that it will ask for your SSH key passphrase instead of the username and password each time you git push or git pull. Next, we will clone this repository to our local machine:
  ```bash
  $ git clone [ssh-url] [folder-name]
  $ cd [folder-name]
  ```

4.  Before we start working on a feature, make sure that the utd-bgd-group:master and our local master are **in-sync**, if they are not in-sync, we need to pull the latest code from utd-bgd-group:master, and merge with our local master). 
  ```bash
  $ git remote add group git@github.com:utd-bgd-group/scalable_transfer_learning.git
  $ git pull group master
  ```
  Next, we will create a new git branch for each new feature. This is a good practice because in the future if we further update the branch after some discussions, the pull request will be automatically updated. Let's create a new branch to make a very simple change to amend the readme.md file:
  ```bash
  $ git checkout -b [new-feature]
  ```

5. After making the relevant additions to build the new features, we will just commit the new changes and checkout to the git master branch:
  ```bash
  $ git add .
  $ git commit -m "information added in readme"
  $ git checkout master
  ```

6. At this point, we will push the branch to the remote repository. For this we will first check the branch name with the new feature as well as the git remote repository aliases. Then we will push the changes using git push [git-remote-alias] [branch-name]

  **Note:** It's highly recommended that all collaborators squash all local commits into one single commit before push to origin.
  ```bash
  $ git branch
  * master
  readme
  $ git remote -v
  origin  git@github.com:[forked-repo-owner-username]/[repo-name].git (fetch)
  origin  git@github.com:[forked-repo-owner-username]/[repo-name].git (push)
  $ git push origin readme
  ```

7. In our forked repository Github page, we will change to **the branch with the new feature** and then hit the "Pull Request" button.

8. After submitting the pull request, it will directly take us to the original repository's pull request page. We will see our pull request, both as a new issue as well as a new pull request.

9. After the discussion, it might be possible that the forked repository's owner might want to add changes to the new feature. In this case, we will checkout to the same branch in our local machine, commit it, and push it back to Github. When we visit the pull request page of the original repository, it will be automatically updated!

* [Git使用流程中文版](http://www.ruanyifeng.com/blog/2015/08/git-use-process.html)
* [How to clear messy commit history on Github](http://stackoverflow.com/questions/13716658/how-to-delete-all-commit-history-in-github)

