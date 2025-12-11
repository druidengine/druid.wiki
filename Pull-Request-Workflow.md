The pull request (PR) workflow used in this project follows a standard pattern common to many Git-based open-source repositories, and it should feel familiar to experienced contributors. Instead of pushing directly to the main development branch, contributors work from their own forks — personal copies of the repository where they can make changes freely. When a contribution is ready for review, the contributor opens a pull request from a branch in their fork to a branch in the main (often called *upstream*) repository.

Once submitted, the pull request becomes visible to the community. Other contributors and maintainers can review the proposed changes, give feedback, request revisions, or approve the work. After the review process is finished and the changes meet the project’s standards, a core maintainer will merge the pull request into the target branch, contributing an official part of the project’s history.

In the following sections, we’ll walk through an example to illustrate how this workflow operates from start to finish. But before that, it’s helpful to understand how this project’s Git repository is organized.

# Git source repository

## Repository Branch Organization
Our Git branches are organized to support stable engine releases, feature development, and continuous integration. Contributors should target the appropriate branch based on the type of change.

### `main` branch
The `main` branch hosts active development for the next major engine version. It moves quickly, may be unstable at times, and serves as the default target for most pull requests. All new features, refactors, optimizations, and internal improvements should be based on this branch unless specifically noted otherwise.

# Forking
The first step is to fork the [druid](https://github.com/druidengine/druid) repository. To do so, you will need to have a GitHub account and be logged in. In the top right corner of the repository's GitHub page, you should see the **`Fork`** button as shown below:
<img alt="image" src="https://github.com/user-attachments/assets/61a07376-bade-4538-ba26-9c1d72c0efd6" />

Click it, and you should be redirected to a GitHub page to create your own fork. Next, click the **`Owner`** button to make the destination namespace of the new fork. Select your username as the destination:
<img alt="image" src="https://github.com/user-attachments/assets/bbf66d36-deaa-4e3d-be9d-fff94adbbceb" />

Finally, click the **`Create fork`** button at the bottom-right corner to create the new fork. GitHub will create a copy of the druid repo at the previously specified namespace `https://github.com/<your-username>/druid`:
<img alt="image" src="https://github.com/user-attachments/assets/4ff2013a-d9c3-4f65-bd74-c6fbccb8f81b" />

GitHub will redirect you to the newly created fork GitHub page. Ensure the fork was created successfully. Check that the top-left corner has **`<your-username> / druid`**:
<img alt="image" src="https://github.com/user-attachments/assets/81932a52-9d27-4b9f-b0e1-4e9e0c9937c6" />

# Cloning
You can then clone your fork. To clone your fork from GitHub, use the following command:
```bash
git clone https://github.com/<your-username>/druid.git
```

After, move into the druid directory using the `cd` command:
```bash
cd druid
```

Set up a reference to the original repository that was forked by using the following commands:
```bash
git remote add upstream https://github.com/druidengine/druid
git fetch upstream
```

This will create a reference named upstream pointing to the original druidengine/druid repository. This will be useful when you'd like to pull new commits from its main branch to update your fork. You only need to do the above steps once, as long as you keep that local druid folder (which you can move around if you want, the relevant metadata is hidden in its .git subfolder).

# Branching
By default, git clone should put you on the main branch of your fork (origin). To start your own feature development, create a feature branch:
```bash
git branch <feature-branch-name>
git checkout <feature-branch-name>
```

These commands are equivalent to:
```bash
git checkout -b <feature-branch-name>
```

To go back to the main branch, use:
```
git checkout main
```

To see the current branch, use the following command:
```bash
git branch
```

Please always go back to the main branch before creating a new branch, since your current branch will serve as the base for the new one. Alternatively, you can specify a custom base branch after the new branch's name:
```bash
git checkout -b <feature-branch-name> main
```

# Updating your branch
You don't need to update your branch the first time after you fork the upstream repository; however, if you find that your fork's main branch is behind the upstream's main branch, other contributors' pull requests may have been merged in the meantime. 

To avoid conflicts between your new feature and the latest changes in the upstream branch, you should update your local branch by pull from upstream:
```bash
git pull --rebase upstream main
```

Using --rebase ensures that any local commits you’ve made are replayed on top of the updated upstream history. This keeps your branch clean and makes your pull request reflect only your changes relative to the current upstream master.
During the rebase, Git may pause if your commits touch code that has also changed upstream. In that case, resolve the merge conflicts in your text editor, stage the fixes, and continue with:
```bash
git rebase --continue
```

Please just repeat if additional conflicts appear until the rebase finishes.
If anything feels confusing during a rebase (it happens to everyone early on), you can safely stop and return to your previous state using:
```bash
git rebase --abort
```
This restores your branch to its state before the rebase.

# Making Changes
By default, changes are unstaged. The staging area is a layer between your working directory (where you make your modifications) and the local Git repository (which contains commits and metadata in the `.git` folder). To bring changes from the working directory to the Git repository, you need to stage them with the `git add` command and then commit them with the `git commit` command.

There are various commands you should know to review your current work, before staging, while it is staged, and after it has been committed. Please see the [Git Cheat Sheet](https://git-scm.com/cheat-sheet).

# Pushing changes to Remote

# Issuing a Pull Request

# Modifying a Pull Request

# Rebasing

# Deleting a Git Branch
Once the pull request is merged, there is one last step: delete the pull request branch. There will not be any issues if you do not, but it is good practice. This will need to be done twice, once locally and again for the remote branch on GitHub.

To delete the pull request branch, use this command:
```bash
git branch -d <branch-name>
```

Next, to delete the remote branch on GitHub, use this command:
```bash
git push origin -d <branch-name>
```