The pull request (PR) workflow used in this project follows a standard pattern common to many Git-based open-source repositories, and it should feel familiar to experienced contributors. Instead of pushing directly to the main development branch, contributors work from their own forks — personal copies of the repository where they can make changes freely. When a contribution is ready for review, the contributor opens a pull request from a branch in their fork to a branch in the main (often called *upstream*) repository.

Once submitted, the pull request becomes visible to the community. Other contributors and maintainers can review the proposed changes, give feedback, request revisions, or approve the work. After the review process is finished and the changes meet the project’s standards, a core maintainer will merge the pull request into the target branch, contributing an official part of the project’s history.

In the following sections, we’ll walk through an example to illustrate how this workflow operates from start to finish. But before that, it’s helpful to understand how this project’s Git repository is organized.

# Git source repository
## Using Git Effectively in Druid
The Druid ecosystem depends on Git as its main version control system. Since development involves multiple interconnected modules, maintaining a clear commit history and consistent branch workflows is crucial. To contribute effectively, we strongly recommend becoming familiar with the Git command-line interface. While graphical Git clients are available, they often promote workflows that conflict with our contribution standards—such as too many merge commits or broken-up change sets. Therefore, GUI tools should be used with caution.

Specifically, GitHub’s in-browser editor is discouraged for code contributions. Although it works for small text fixes or documentation adjustments, it requires one commit per file and each change, creating noisy, hard-to-review pull requests. Keeping a clear and understandable history makes the review process simpler for everyone and helps ensure changes merge smoothly across the system.

## Repository Branch Organization
Our Git branches are organized to support stable engine releases, feature development, and continuous integration. Contributors should target the appropriate branch based on the type of change.

### `main` branch
The `main` branch hosts active development for the next major engine version. It moves quickly, may be unstable at times, and serves as the default target for most pull requests. All new features, refactors, optimizations, and internal improvements should be based on this branch unless specifically noted otherwise.

### Stable branches

### Feature branches




# Forking and Cloning

# Branching

# Updating your branch

# Making Changes

# Pushing changes to Remote

# Issuing a Pull Request

# Modifying a Pull Request

# Rebasing

# Deleting a Git Branch