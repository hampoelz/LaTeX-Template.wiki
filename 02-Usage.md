**Table of contents**

* [Project folder structure](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#project-folder-structure)
* [Build the document](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#build-the-document)
* [Document preview](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#document-preview)
* [Hovering and previewing features](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#hovering-and-previewing-features)
* [Change document language](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#change-document-language)
* [Preconfigured commands and environments](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#preconfigured-commands-and-environments)
    * [Custom text size](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#custom-text-size)
    * [Center title and table of content](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#center-title-and-table-of-content)
    * [Highlight text](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#highlight-text)
    * [Align columns with custom width](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#align-columns-with-custom-width)
    * [Titled-Environment](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#titled-environment)
    * [Box with remaining page size](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#box-with-remaining-page-size)
    * [Gray box](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#gray-box)
* [Preconfigured Scripts/Tasks](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#preconfigured-scripts-tasks)
* [Recommended and preconfigured packages](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#recommended-and-preconfigured-packages)
    * [Bibliography management](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#bibliography-management)
    * [Include highlighted code](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#include-highlighted-code)
    * [Include Markdown](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#include-markdown)
* [Update](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#update)
* [Git History](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#git-history)
* [Automatic document release](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#automatic-document-release)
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

# Build the document

The LaTeX document is typically built by calling the command `Build LaTeX project` from the Command Palette (<kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>P</kbd>) or from the `TeX` badge (<kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>X</kbd>). To compile the document directly, you can also use the run button in vscode or the keyboard shortcut <kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>B</kbd>.

The status of the current build is indicated by one of the following badges in the vscode status bar:
- `🗸`: The document was created successfully
- `↻ Build`: The build is in progress
- `✗`: The build terminated with error

The current build log can be viewed in the `Output`-tab (<kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>U</kbd>) by selecting `Latex Workshop` in the dropdown. Alternatively, the log is also written to the file `out/main.log`.

# Document preview

You can view the preview of your document side-by-side with the file you are editing and see changes reflected as you edit. You can open the preview or switch between views, by calling the command `View LaTeX PDF` from the Command Palette (<kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>P</kbd>) or from the `TeX` badge (<kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>X</kbd>). To switch directly, you can also use the preview button in vscode or the keyboard shortcut <kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>V</kbd> in the editor.

If you want to preview your document in a separated window, you can do that with the browser by calling the command `View LaTeX PDF file in web browser`.

The preview will be updated automatically as soon as you save your `.tex` (for example using the keyboard shortcut <kbd>ctrl</kbd>+<kbd>S</kbd>). Depending on the size of the document, it may take some time for your changes to become visible as the document is first compiled in the background.

Keyboard shortcuts supported in the preview viewer are documented on the following page: https://github.com/mozilla/pdf.js/wiki/Frequently-Asked-Questions#faq-shortcuts

# Hovering and previewing features

You can hover over some LaTeX expressions to see additional information such as package documentation or citation details. Equations and references can also be directly previewed.

For more information about hovering and previewing features, see: https://github.com/James-Yu/LaTeX-Workshop/wiki/Hover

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

The template includes some preconfigured LaTeX commands and environments to simplify common scenarios. A few not-so-common ones are not enabled by default. To enable these, you must uncomment them in the `styles/commands.sty` file. Available commands and environments, along with their documentation, are listed below:

## Custom text size

Change the text size.

- **Enabled by default:** yes
- **Required packages:** none
- **Usage**: `\tsize<size>{<Text>}`

Available text sizes: `tiny`, `script`, `footnote`, `small`, `normal`, `large`, `Large`, `LARGE`, `huge`, `Huge`

This results in the following command combinations:

- `\tsizetiny{<Text>}`
- `\tsizescript{<Text>}`
- `\tsizefootnote{<Text>}`
- `\tsizesmall{<Text>}`
- `\tsizenormal{<Text>}`
- `\tsizelarge{<Text>}`
- `\tsizeLarge{<Text>}`
- `\tsizeLARGE{<Text>}`
- `\tsizehuge{<Text>}`
- `\tsizeHuge{<Text>}`

## Center title and table of content

Make title, include table of contents and center both vertically on the page with a slight offset.

- **Enabled by default:** no
- **Required packages:** none
- **Usage**: `\maketitletoc`

## Highlight text

Highlight text with a yellow color.

- **Enabled by default:** yes
- **Required packages:** `xcolor`
- **Usage**: `\hl{<Text>}`

## Align columns with custom width

Add right-aligned, centered, and left-aligned table columns with custom widths.

- **Enabled by default:** yes
- **Required packages:** array
- **Usage**:
  ```latex
  \begin{tabular}{ L{<width>} C{<width>} R{<width>} }
    ...
  \end{tabular}
  ```

Available column types:

- `L{<width>}` _(left aligned column with custom width)_
- `C{<width>}` _(center aligned column with custom width)_
- `R{<width>}` _(right aligned column with custom width)_

## Titled-Environment

Indent the content of the environment by the length of a given title.

- **Enabled by default:** no
- **Required packages:** `enumitem`
- **Usage**:
  ```latex
  \begin{titled}{<Title>}
    ...
  \end{titled}
  ```
- **Example**:
  ```latex
  \begin{titled}{lorem ipsum: }
    Lorem ipsum\\
    Lorem ipsum\\
    ...
  \end{titled}
  ```

Output of the example:
```
lorem ipsum: Lorem ipsum  
             Lorem ipsum  
             ...  
```

## Box with remaining page size

Create a new box environment with the `\restspace` command in it with the height set to the rest of the current page's available vertical space.

- **Enabled by default:** no
- **Required packages:** `tcolorbox`
- **Usage**:
  ```latex
  \begin{restofpage}[<options>]
    ...
  \end{restofpage}
  ```
- **Example**:
  ```latex
  \begin{restofpage}[frame style, boxrule=0.5pt]
    \includegraphics[height=\restspace]{images/lorem_picsum.jpg}
  \end{restofpage}
  ```

## Gray box

Create a simple gray box with text for a few notes.

- **Enabled by default:** no
- **Required packages:** `tcolorbox`
- **Usage**: `\graybox{<Text>}`

# Preconfigured Scripts/Tasks

There are some pre-configured task in vscode. You can run tasks through Quick Open (<kbd>ctrl</kbd>+<kbd>P</kbd>) by typing `task`, space and the command name. For example, `task update template`.

The following vscode tasks are available:

- `clean`: Remove all temporary files
- `update template`: Pull template changes to your document 
- `check template updates`: Check if the template contains new changes
- `install requirements`: Install and configure all required software (Windows only)

# Recommended and preconfigured packages

Some useful packages can be activated in the file `styles/main.sty` under the "Enable or disable packages" section. To activate a package, uncomment the corresponding line. In some cases, multiple lines need to be uncommented. Related lines are marked with `|`.

## Bibliography management

To enable bibliography management using bibtex, you need to uncommend the "bibliography management" section in the file `styles/main.sty`:

```latex
% ------- bibliography management --------
\usepackage[                            % ┝ easier and more flexible bibliography management
 backend=biber,                         % |
 style=iso-numeric,                     % | or iso-authoryear
]{biblatex}                             % |
\addbibresource{references.bib}         % |
```

Now you can add your sources to the file `references.bib`. The file already contains examples of how to add a book or a Wikipedia article as a source.

To help you get started, here are a few useful bibtex commands:

- `\cite{<cite_key>}`: Add a reference to the given source. Where the `<cite_key>` is the name of your source that you specified in the `references.bib` file.
- `\cite[<page>]{<cite_key>}`: Add a reference to the given source and refer to a certain page.
- `\printbibliography`: Print the bibliography of the sources you referred to.
- `\nocite{*}`: Include all entries from the database when you print the bibliography, regardless of whether they are referenced or not.

usefull links:
- bibtex wiki: https://en.wikibooks.org/wiki/LaTeX/Bibliography_Management#BibTeX
- using bibtex: http://mirrors.ctan.org/biblio/bibtex/base/btxdoc.pdf

## Include highlighted code

To enable code highlighting using the minted package, you need to uncommend the "source code formatting" section in the file `styles/main.sty`:

```latex
% -------- source code formatting --------
\PassOptionsToPackage{outputdir=\auxDir}{minted}\usepackage{minted}
```

Now you can add some syntax highlighted code with the `minted` environment:

```latex
\begin{minted}[<syntax>]
  ...
\end{minted}
```

For example, to highlight some Python source code, you can use the environment like this:

```latex
\begin{minted}[python]
  for x in "banana":
    print(x)
\end{minted}
```

To import source code from a file, you can use `\inputminted{<language>}{<file>}`.

> ℹ️ Information
>
> The minted package uses the Pygments python module for syntax highlighting.
> Therefore Python have to be installed on your system. You can download it from the [Python website](https://www.python.org/downloads/) or use your operating system's package manager.
>
> Some Python distributions do not include Pygments _(see some of the options under "Alternative Implementations" on the Python site)_. So you may need to install Pygments manually with pip: `pip install Pygments`.

## Include Markdown

To enable Markdown support, you need to uncommend the "markdown support" line of the "markdown support" section in the file `styles/main.sty`:

```latex
% ----------- markdown support -----------

    % ::::::: configuration ::::::::
    % \PassOptionsToPackage{smartEllipses}{markdown}                  % enable ellipses
    % \PassOptionsToPackage{hashEnumerators}{markdown}                % enable additional list declarations
    % \PassOptionsToPackage{pipeTables,tableCaptions}{markdown}       % enable tables
    % \PassOptionsToPackage{fencedCode}{markdown}                     % enable inline code-blocks
    % \PassOptionsToPackage{inlineFootnotes}{markdown}                % enable inline footnotes
    % \PassOptionsToPackage{hybrid}{markdown}                         % enable LaTeX in markdown
    %::::::::::::::::::::::::::::::

\usepackage{markdown}\def\markdownOptionOutputDir{\auxDir}          % markdown support
```

The Markdown integration offers a few configuration options to add support for tables, footnotes, and more. Depending on the requirements, the lines in the "markdown support" section under "configuration" can be uncommented for configuration.

Now you can write parts of your LaTeX document with the Markdown markup language:

```latex
\begin{markdown}
  ...
\end{markdown}
```

To include external markdown files, you can use `\markdownInput{<file>}`.

# Update

When new changes are pushed into the template repository, you can update your document with the built-in update script to easily apply the changes to your document.

Opening a document with vscode opens a new console window that automatically runs the `check template updates`-task and notifies you of new updates.

Finally, to update, the task `update template` must be executed (e.g. via Quick Open (<kbd>ctrl</kbd>+<kbd>P</kbd>) and enter `task update template`). You can now choose between the two options `run or continue` or `abort`:

- `run or continue`: Start the update process or continue after the update resulted in conflicts.
- `abort`: Can only be run after the update resulted in conflicts. It cancels the update process and restores the state before the update.

**Update conflicts**

If there are conflicts that cannot be resolved automatically, the update script prompts to resolve the conflicts manually.

Conflicts can be resolved via git command line tools or via the vscode merge editor.

Conflicting files are listed in the Version Control view (<kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>G</kbd> <kbd>G</kbd>), under the "Merge Changes" section. Clicking on an entry opens the merge editor. After the conflicts have been resolved, the merge can be accepted in the editor with the "Accept Merge"-Button or the changes can be staged in the source control view.

To finish the update, the `update template`-task must be run again with the `run or continue`-option.

usefull links:
- vscode source control: https://code.visualstudio.com/docs/sourcecontrol/overview
- vscode merge editor: https://code.visualstudio.com/updates/v1_69#_3-way-merge-editor
- _git mergetool: https://git-scm.com/docs/git-mergetool_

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