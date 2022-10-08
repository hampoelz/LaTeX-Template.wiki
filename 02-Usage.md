# Project folder structure

```
LaTeX-Document/         
 +-- images/            # put your figures in here
 +-- out/               # temporary and log files
 |   +-- main.pdf       # output pdf is also saved in the out folder
 +-- scripts/           
 +-- src/               # additional tex files eg. for sections
 +-- styles/            
 |   +-- commands.sty   # enable/disable predefined commands and environments
 |   +-- custom.sty     # place for your own styles
 |   +-- history.sty    # style file for the git history
 |   +-- main.sty       # configurations, enable/disable predefined packages
 +-- main.tex           # main file for writing the document
 +-- references.bib     # file for bibtex references when enabled
```

# Change document language

You can change the language of the document as well as the language of the spell checker:

**Spell Check Language:** In the file `.vscode/settings.json`, change the property `cSpell.language` to your language [ISO 639-1](https://en.wikipedia.org/wiki/ISO_639-1) code:
```diff
diff -u .vscode/settings.json
@@ -3,4 +3,4 @@
  3     "git.pullTags": false,
  4     "git.mergeEditor": true,
- 5     "cSpell.language": "en",
+ 5     "cSpell.language": "de",
  6     "latex-workshop.latex.outDir": "%DIR%/out",
```
<br />

**Document Language:** In the file `styles/main.sty`, change the configuration `\usepackage[english]{babel}` to your language:
```diff
diff -u styles/main.sty
@@ -26,7 +26,7 @@
  26 % ========================================
  27 %              Configurations             
  28 % ========================================
  29 
  30 % --------------- language ---------------
- 31 \usepackage[english]{babel}
+ 31 \usepackage[german]{babel}
  32 
```
<br />

In multilingual documents, just use a list of the required languages. For example `"cSpell.language": "en,de"` and `\usepackage[english,german]{babel}`

# Preconfigured commands and environments

Coming Soon

# Preconfigured Tasks

There are some pre-configured task in vscode. You can run tasks through Quick Open (`Ctrl+P`) by typing `task`, space and the command name. For example, `task update template`.

The following vscode tasks are available:

- `clean`: Remove all temporary files
- `update template`: Pull template changes to your document 
- `check template updates`: Check if the template contains new changes
- `install requirements`: Install and configure all required software (Windows only)

# Git History

The template includes a pre-configured timeline and table that can visualize the Git history of the project inside the document.

If your document is uploaded to a publicly accessible GitHub repository, the visualized commits are automatically linked to the Github repo and the committer's profile picture is displayed.

You can include the timeline or the table with the following LaTeX commands:

- Timeline: `\IncludeHistoryTimeline`
- Table: `\IncludeHistoryTable`

For configurations look at the `main.sty` file. You can change the title of the generated timeline, set the maximum number of commits to show in the history, and specify commits to ignore.

Example of the git history timeline and table:

<img src="https://user-images.githubusercontent.com/28979769/185455755-6f28a102-b14a-40e9-a774-b19faf260cb1.png" alt="timeline" width="600" />

<img src="https://user-images.githubusercontent.com/28979769/185666600-d7de15ac-d80f-48d8-8345-83ec0f1bc8d7.png" alt="table" width="600" />

# Automatic document release 

This template comes with a pre-configured GitHub workflow that will create and publish your document if the document is in a branch named `main`. By default the release part is disabled.

To enable it, use git to create a new tag called `build`.

If you are not familiar with the Git CLI, you can also create a new release in your Github repository and tag it with `build`.