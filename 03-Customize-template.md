**Table of contents**

* [Introduction](#introduction)
* [Required changes](#required-changes)
* [Optional changes](#optional-changes)
* [Updates](#updates)
* [Usage](#usage)
* [Recommendations](#recommendations)
  * [Branch protection](#branch-protection)
  * [Squash merging](#squash-merging)

# Introduction

You can create your own LaTeX template based on this project, customize everything and add your own functions, and then base your documents on it as if you were using this project as a template. Your document will then be updated based on the template you created, and you can update your template based on this template.

1. Create a new repository on GitHub and clone it
2. Set up a new document in your repo by running one of the commands in the repo folder:
   ```bash
   # Windows:
   curl -s https://raw.githubusercontent.com/hampoelz/LaTeX-Template/main/scripts/update.bat -o ..\update.bat && ..\update.bat && del ..\update.bat
   
   # Linux:
   curl -s https://raw.githubusercontent.com/hampoelz/LaTeX-Template/main/scripts/update.sh -o ../update.sh && bash ../update.sh && rm ../update.sh
   ```
3. Change some configurations in the install and update scripts as described [below](#required-changes)
4. Commit and push changes

# Required changes

> ℹ️ Note
>
> In the required steps you just have to replace `LaTeX-Template` with `<username>/<repo_name>`, which is your own information about the newly created repository.
> For example, in my case it would be `hampoelz/CustomTemplate`.

### File "`scripts/install.bat`"
_(for Windows usage)_

Update the `gh_repo` variable _(line 11)_:
```diff
diff -u scripts/install.bat
@@ -10,4 +10,4 @@
  10
- 11 set "gh_repo=hampoelz/LaTeX-Template"
+ 11 set "gh_repo=<username>/<repo_name>"
  12 set "remote_branch=main"
  13
```
<br />

### File "`scripts/update.bat`"
_(for Windows usage)_

Update the `gh_repo` variable _(line 13)_:
```diff
diff -u scripts/update.bat
@@ -12,4 +12,4 @@
  12
- 13 set "gh_repo=hampoelz/LaTeX-Template"
+ 13 set "gh_repo=<username>/<repo_name>"
  14 set "remote_branch=main"
  15
```

<br />

### File "`scripts/update.sh`"
_(for Linux usage)_

Update the `gh_repo` variable _(line 13)_:
```diff
diff -u scripts/update.sh
@@ -12,4 +12,4 @@
  12
- 13 gh_repo="hampoelz/LaTeX-Template"
+ 13 gh_repo="<username>/<repo_name>"
  14 remote_branch="main"
  15
```

<br />

# Optional changes

- `ignore_SHAs`: Commits from the template that are not transferred when updating or creating a document.
- `commit_msg`: Commit message used when changes are pulled from the template into the document.
- `commit_descr`: Description added to the commit message.
- `remote_branch`: Branch of the template repository from which changes are pulled.

_More detailed infos are available soon!_

# Updates

To update your custom template with the latest changes from this project, run one of the following commands from your template's root folder:

```bash
# Windows:
curl -s https://raw.githubusercontent.com/hampoelz/LaTeX-Template/main/scripts/update.bat -o ..\update.bat && ..\update.bat && del ..\update.bat

# Linux:
curl -s https://raw.githubusercontent.com/hampoelz/LaTeX-Template/main/scripts/update.sh -o ../update.sh && bash ../update.sh && rm ../update.sh
```

# Usage

In short, you can use the same [Getting Started Tutorial](01-Getting-Started) for your custom template, you just need to replace `hampoelz/LaTeX-Template` with `<username>/<repo_name>` again in the commands.

As an example at the [Automatic Setup (Windows)](01-Getting-Started#automatic-setup-windows) tutorial:

```diff
- cmd /c curl -s https://raw.githubusercontent.com/hampoelz/LaTeX-Template/main/scripts/install.bat -o "LaTeXDocument.bat" && ".\LaTeXDocument.bat"
+ cmd /c curl -s https://raw.githubusercontent.com/<username>/<repo_name>/main/scripts/install.bat -o "LaTeXDocument.bat" && ".\LaTeXDocument.bat"
```

# Recommendations

The following sections are only recommendations, so note that the examples can be adapted to your own needs.

## Branch protection

The updater uses commit SHAs from your template to determine how up-to-date your document is. If you change the commit history, for example by rebase or a force push, the updater will not work as intended.

To avoid such issues, it is recommended to protect your main branch to allow changes only by pull requests:

1. Open the `Settings`->`Branches` page of your template's Github repository
2. Add a new rule for your main branch and enable the following options:
   * [x] Require a pull request before merging
   * [x] Require status checks to pass before merging _(select the status check `Build`)_
     * [x] Require branches to be up to date before merging
   * [x] Do not allow bypassing the above settings

_For more information about branch protection, see https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/defining-the-mergeability-of-pull-requests/about-protected-branches_

## Squash merging

To avoid unnecessary commits, the pull requests should be squash merged to combine all commits from the head branch into a single commit in the base branch. Be aware, that this will create a new commit with a new SHA. However, this is only a recommendation and you should decide for yourself which merge strategy option makes the most sense for each individual merge.

When updating your template, make sure that you do not remove the picked commits SHAs from the commit message! This would cause the updater not to work as intended.

In order not to accidentally use a different merge option, you can only allow squash merges:

1. Open the `Settings` page of your template's Github repository
2. Enable/Disable the following options in the "Pull Requests" section:
   * [ ] Allow merge commits
   * [x] Allow squash merging
     * Default to pull request title and commit details
   * [ ] Allow rebase merging