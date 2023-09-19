**Table of contents**

* [Basics](#basics)
* [Project folder structure](#project-folder-structure)
* [Open the document](#open-the-document)
* [Build the document](#build-the-document)
* [Document preview](#document-preview)
* [Hovering and previewing features](#hovering-and-previewing-features)
* [Archiving (zip) / Sharing document source code](#archiving-zip--sharing-document-source-code)
* [Change document language](#change-document-language)
* [Preconfigured commands and environments](#preconfigured-commands-and-environments)
    * [Custom text size](#custom-text-size)
    * [Unnumbered sections](#unnumbered-sections)
    * [Section title page / Big section](#section-title-page--big-section)
    * [Center title and table of content](#center-title-and-table-of-content)
    * [Page break in table of contents](#page-break-in-table-of-contents)
    * [Underline, Strikethrough and Highlight text](#underline-strikethrough-and-highlight-text)
    * [Align columns with custom width](#align-columns-with-custom-width)
    * [Titled-Environment](#titled-environment)
    * [Box with remaining page size](#box-with-remaining-page-size)
    * [Gray box](#gray-box)
    * [Alert boxes (Note, Important and Warning)](#alert-boxes-note-important-and-warning)
* [Preconfigured Scripts/Tasks](#preconfigured-scriptstasks)
* [Recommended and preconfigured packages](#recommended-and-preconfigured-packages)
    * [Bibliography management](#bibliography-management) _(bibtex)_
    * [Include highlighted code](#include-highlighted-code) _(minted)_
    * [Include Markdown](#include-markdown)
* [Custom document font](#custom-document-font)
* [Update](#update)
* [Git History](#git-history)
* [GitHub Workflows](#github-workflows)
  * [Automatic document release](#automatic-document-release)
  * [Automatic updates](#automatic-updates)

# Basics

To understand the documentation of this template and to be able to use the provided functions, no basic knowledge is required. However, the template is basically a collection of tools and configurations only. Therefore, basic knowledge in LaTeX is still necessary to achieve the desired result. Knowledge about VS Code and about the Git version control is also recommended for the advanced use of the template.

To help you get started with LaTeX here is a collection of useful links:

<details>
  <summary>expand to see the collection</summary>

  * Getting Started
    * [Basics](https://en.wikibooks.org/wiki/LaTeX/Basics)
    * [Modular Documents](https://en.wikibooks.org/wiki/LaTeX/Modular_Documents)
    * [FAQ](https://en.wikibooks.org/wiki/LaTeX/FAQ)
    * [How to get help](https://en.wikibooks.org/wiki/LaTeX/How_to_get_help)

  * Common Elements
    * [Document Structure](https://en.wikibooks.org/wiki/LaTeX/Document_Structure)
    * [Text Formatting](https://en.wikibooks.org/wiki/LaTeX/Text_Formatting)
    * [Paragraph Formatting](https://en.wikibooks.org/wiki/LaTeX/Paragraph_Formatting)
    * [Colors](https://en.wikibooks.org/wiki/LaTeX/Colors)
    * [Fonts](https://en.wikibooks.org/wiki/LaTeX/Fonts)
    * [List Structures](https://en.wikibooks.org/wiki/LaTeX/List_Structures)
    * [Special Characters](https://en.wikibooks.org/wiki/LaTeX/Special_Characters)
    * [Internationalization](https://en.wikibooks.org/wiki/LaTeX/Internationalization)
    * [Rotations](https://en.wikibooks.org/wiki/LaTeX/Rotations)
    * [Tables](https://en.wikibooks.org/wiki/LaTeX/Tables)
    * [Title creation](https://en.wikibooks.org/wiki/LaTeX/Title_Creation)
    * [Page Layout](https://en.wikibooks.org/wiki/LaTeX/Page_Layout)
    * [Customizing Page Headers and Footers‎](https://en.wikibooks.org/wiki/LaTeX/Customizing_Page_Headers_and_Footers)
    * [Importing Graphics](https://en.wikibooks.org/wiki/LaTeX/Importing_Graphics)
    * [Floats, Figures and Captions](https://en.wikibooks.org/wiki/LaTeX/Floats,_Figures_and_Captions)
    * [Footnotes and Margin Notes](https://en.wikibooks.org/wiki/LaTeX/Footnotes_and_Margin_Notes)
    * [Hyperlinks](https://en.wikibooks.org/wiki/LaTeX/Hyperlinks)
    * [Labels and Cross-referencing](https://en.wikibooks.org/wiki/LaTeX/Labels_and_Cross-referencing)
    * [Initials](https://en.wikibooks.org/wiki/LaTeX/Initials)

  * Mechanics
    * [Errors and Warnings](https://en.wikibooks.org/wiki/LaTeX/Errors_and_Warnings)
    * [Lengths](https://en.wikibooks.org/wiki/LaTeX/Lengths)
    * [Counters](https://en.wikibooks.org/wiki/LaTeX/Counters)
    * [Boxes](https://en.wikibooks.org/wiki/LaTeX/Boxes)
    * [Rules and Struts](https://en.wikibooks.org/wiki/LaTeX/Rules_and_Struts)

  * Technical Text
    * [Mathematics](https://en.wikibooks.org/wiki/LaTeX/Mathematics)
    * [Advanced Mathematics](https://en.wikibooks.org/wiki/LaTeX/Advanced_Mathematics)
    * [Theorems](https://en.wikibooks.org/wiki/LaTeX/Theorems)
    * [Chemical Graphics](https://en.wikibooks.org/wiki/LaTeX/Chemical_Graphics)
    * [Algorithms](https://en.wikibooks.org/wiki/LaTeX/Algorithms)
    * [Source Code Listings](https://en.wikibooks.org/wiki/LaTeX/Source_Code_Listings)
    * [Linguistics](https://en.wikibooks.org/wiki/LaTeX/Linguistics)

  * Special Pages
    * [Indexing](https://en.wikibooks.org/wiki/LaTeX/Indexing)
    * [Glossary](https://en.wikibooks.org/wiki/LaTeX/Glossary)
    * [Bibliography Management](https://en.wikibooks.org/wiki/LaTeX/Bibliography_Management)
    * [More Bibliographies](https://en.wikibooks.org/wiki/LaTeX/More_Bibliographies)

</details>

# Project folder structure

The template uses a common folder structure to keep even larger documents organized. Therefore it is recommended to stick to this folder structure. However, it is not absolutely necessary.

```
LaTeX-Document/         
 +-- images/            # folder for your images, figures, ...
 +-- out/               # folder for temporary and log files
 |   +-- main.pdf       # finished pdf file (also saved in the out folder)
 +-- scripts/           
 +-- src/               # folder for additional tex files for modular documents
 +-- styles/            # folder for style and configuration files
 |   +-- commands.sty   # file to enable/disable predefined commands and environments
 |   +-- custom.sty     # style file for your own styles, commands and environments
 |   +-- history.sty    # style file for the git history
 |   +-- main.sty       # file for configurations, enable/disable predefined packages
 +-- main.tex           # main file for writing the document
 +-- references.bib     # file for bibtex references when enabled
```

# Open the document

To open the document for editing, you need to open the folder that contains the document files via vscode. One possibility would be to start vscode and select the entry `Open Folder` under the menu item `File`. 

# Build the document

The LaTeX document is typically build by calling the command `Build LaTeX project` from the Command Palette (<kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>P</kbd>) or from the `TeX` badge (<kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>X</kbd>). To compile the document directly, you can also use the run button in vscode or the keyboard shortcut <kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>B</kbd>.

The status of the current build is indicated by one of the following badges in the vscode status bar:
- `✓`: The document was created successfully
- `↻ Build`: The build is in progress
- `✗`: The build terminated with error

The current build log can be viewed in the `Output`-tab (<kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>U</kbd>) by selecting `Latex Compiler` in the dropdown. Alternatively, the log is also written to the file `out/main.log`.

If the created PDF is not updated even though no error occurred when creating the document, check that your filenames do not contain umlauts and run the `clean` task _(see section [Preconfigured Scripts/Tasks](#preconfigured-scriptstasks))_ to clean up temporary files.

# Document preview

You can view the preview of your document side-by-side with the file you are editing and see changes reflected as you edit. You can open the preview or switch between views, by calling the command `View LaTeX PDF` from the Command Palette (<kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>P</kbd>) or from the `TeX` badge (<kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>X</kbd>). To switch directly, you can also use the preview button in vscode or the keyboard shortcut <kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>V</kbd> in the editor.

If you want to preview your document in a separated window, you can do that with the browser by calling the command `View LaTeX PDF file in web browser`.

The preview will be updated automatically as soon as you save your `.tex` file. (for example using the keyboard shortcut <kbd>ctrl</kbd>+<kbd>S</kbd>) Depending on the size of the document, it may take some time for your changes to become visible as the document is first compiled in the background.

Keyboard shortcuts supported in the preview viewer are documented on the following page: https://github.com/mozilla/pdf.js/wiki/Frequently-Asked-Questions#faq-shortcuts

If the document preview does not update even though no error occurred when creating the document, check that your filenames do not contain umlauts and run the `clean` task _(see section [Preconfigured Scripts/Tasks](#preconfigured-scriptstasks))_ to clean up temporary files.

# Hovering and previewing features

You can hover over some LaTeX expressions to see additional information such as package documentation or citation details. Equations and references can also be directly previewed.

For more information about hovering and previewing features, see: https://github.com/James-Yu/LaTeX-Workshop/wiki/Hover

# Archiving (zip) / Sharing document source code

For effective collaboration on a document, it is recommended to use the Git version control system along with platforms like GitHub. However, if Git/GitHub is not an option, you can share the document as an archive/zip.

To do this, run the `archive` task _(see section [Preconfigured Scripts/Tasks](#preconfigured-scriptstasks))_ to pack all the required document files. You will get a zip file in your document root named `LaTeXDocument.zip` that can be share with collaborators.

> ℹ️ Information
>
> The Windows built-in zip feature does not pack all the required files, which may result in corrupted documents. Therefore, it is advisable to use the archiving task included in this template.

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

You may also need to install the related language extension. To do this, run Quick Open (<kbd>ctrl</kbd>+<kbd>P</kbd>) in VS Code, enter the following command and change it to your desired language: `ext install streetsidesoftware.code-spell-checker-german`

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

The template includes some preconfigured LaTeX commands and environments to simplify common scenarios. A few not-so-common ones are not enabled by default. To enable these, you must uncomment them in the `styles/commands.sty` file. You may also need to uncomment required packages, optionally you can add them yourself. Available commands and environments, along with their documentation, are listed below:

## Custom text size

Change the text size.

- **Enabled by default:** yes
- **Used packages:** none
- **Usage**: `\tsize<size>{<text>}`

Available text sizes: `tiny`, `script`, `footnote`, `small`, `normal`, `large`, `Large`, `LARGE`, `huge`, `Huge`

This results in the following command combinations:

- `\tsizetiny{<text>}`
- `\tsizescript{<text>}`
- `\tsizefootnote{<text>}`
- `\tsizesmall{<text>}`
- `\tsizenormal{<text>}`
- `\tsizelarge{<text>}`
- `\tsizeLarge{<text>}`
- `\tsizeLARGE{<text>}`
- `\tsizehuge{<text>}`
- `\tsizeHuge{<text>}`

## Unnumbered sections

Create a section that is not numbered.

- **Enabled by default:** yes
- **Used packages:** none
- **Usage**: `\unnumbered<section>{<title>}`

Available sections: `Part`, `Section`, `Subsection`, `Subsubsection`, `Paragraph`, `Subparagraph`

This results in the following command combinations:

- `\unnumberedPart{<title>}`
- `\unnumberedSection{<title>}`
- `\unnumberedSubsection{<title>}`
- `\unnumberedSubsubsection{<title>}`
- `\unnumberedParagraph{<title>}`
- `\unnumberedSubparagraph{<title>}`

## Section title page / Big section

Create a new "big" section where the title and chapter number take up a full page. Optionally, you can also label the section directly to refer to it later on.

- **Enabled by default:** yes
- **Used packages:** none
- **Usage**: `\bigsection[<section label>]{<section title>}`

## Center title and table of content

Make title, include table of contents and center both vertically on the page with a slight offset.

- **Enabled by default:** no
- **Used packages:** none
- **Usage**: `\maketitletoc`

This is convenient for small tables of contents because it improves the look. For tables of contents larger than one page, this command can lead to an undesirable look.

## Page break in table of contents

Add a page break to the table of contents.

- **Enabled by default:** yes
- **Used packages:** none
- **Usage**: `\tocbreak`

The command is used like a section or unnumberedSection command, however instead of adding a new section, a page break is added to the table of contents. 

## Underline, Strikethrough and Highlight text

Underline text, Strikethrough text or Highlight text with a yellow color.

- **Enabled by default:** yes
- **Used packages:** `luacolor`, `lua-ul`
- **Usage**:
  - **Underline**: `\ul{<text>}`
  - **Strikethrough**: `\st{<text>}`
  - **Highlight**: `\hl{<text>}`

## Align columns with custom width

Add right-aligned, centered, and left-aligned table columns with custom widths.

- **Enabled by default:** yes
- **Used packages:** `array`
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
- **Used packages:** `enumitem`
- **Usage**:
  ```latex
  \begin{titled}{<title>}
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

Create a new box environment in which you can use the `\restspace` command. Where `\restspace` is replaced with the height of the current page's available vertical space.

- **Enabled by default:** no
- **Used packages:** `tcolorbox`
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
- **Used packages:** `tcolorbox`
- **Usage**: `\graybox{<text>}`

## Alert boxes (Note, Important and Warning)

Create a simple prominent box with text for notes, warnings or important alerts.

- **Enabled by default:** yes
- **Used packages:** `tcolorbox`, `fontawesome`
- **Usage**:
  ```latex
  \begin{<alert box>}[<custom title>]
    <text>
  \end{<alert box>}
  ```
- **Example**:
  ```latex
  \begin{note}
    Highlights information that users should take into account, even when skimming.
  \end{note}
  ```

Available alert boxes: `note`, `important`, `warning`

![image](https://github.com/hampoelz/LaTeX-Template/assets/28979769/4ae6d929-ad88-436d-8f34-381ff2ade0ce)

Custom alert boxes can also be easily created. For this purpose the `alertbox` and `alerticonbox` environments are available:

### `alertbox` environment

Create a simple prominent box with a title and text for alerts.

- **Enabled by default:** yes
- **Used packages:** `tcolorbox`, `fontawesome`
- **Usage**:
  ```latex
  \begin{alertbox}{<color>}{<title>}
    <text>
  \end{alertbox}
  ```
- **Example**:
  ```latex
  \begin{alertbox}{teal}{Custom Alert Box}
    ...
  \end{alertbox}
  ```

Output of the example:

![image](https://github.com/hampoelz/LaTeX-Template/assets/28979769/ac2d73bc-2a5c-4c39-aa55-4de26765567a)

### `alerticonbox` environment

Create a simple prominent box with an icon, title and text for alerts.

- **Enabled by default:** yes
- **Used packages:** `tcolorbox`, `fontawesome`
- **Usage**:
  ```latex
  \begin{alerticonbox}{<color>}{<font awesome icon>}{<title>}
    <text>
  \end{alerticonbox}
  ```
- **Example**:
  ```latex
  \begin{alerticonbox}{teal}{\faCheck}{Custom Alert Box}
    With an Icon
  \end{alerticonbox}
  ```

Output of the example:

![image](https://github.com/hampoelz/LaTeX-Template/assets/28979769/256842d5-c856-473b-99d8-c185a3fd2e85)

# Preconfigured Scripts/Tasks

There are some pre-configured task in vscode. You can run tasks through Quick Open (<kbd>ctrl</kbd>+<kbd>P</kbd>) by typing `task`, space and the command name. For example, `task update template`.

The following vscode tasks are available:

- `clean`: Remove all temporary files
- `archive`: Pack all relevant document files into a zip archive file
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

Now you can add your sources to the file `references.bib`. The file already contains examples of how to add a book or a Wikipedia article as a source. To uncomment an example, add an `@` at the beginning of the source.

To help you get started, here are a few useful bibtex commands:

- `\cite{<cite_key>}`: Add a reference to the given source. Where the `<cite_key>` is the name of your source that you specified in the `references.bib` file.
- `\cite[<page>]{<cite_key>}`: Add a reference to the given source and refer to a certain page.
- `\printbibliography`: Print the bibliography of the sources you referred to.
- `\nocite{*}`: Include all entries from the database when you print the bibliography, regardless of whether they are referenced or not.

useful links:
- documentation: http://mirrors.ctan.org/biblio/bibtex/base/btxdoc.pdf
- wikibook: https://en.wikibooks.org/wiki/LaTeX/Bibliography_Management#BibTeX

## Include highlighted code

To enable code highlighting using the minted package, you need to uncommend the "source code formatting" section in the file `styles/main.sty`:

```latex
% -------- source code formatting --------
\PassOptionsToPackage{outputdir=\auxDir}{minted}\usepackage{minted}
```

Now you can add some syntax highlighted code with the `minted` environment:

```latex
\begin{minted}{<syntax>}
  ...
\end{minted}
```

For example, to highlight some Python source code, you can use the environment like this:

```latex
\begin{minted}{python}
  for x in "banana":
    print(x)
\end{minted}
```

To import source code from a file, you can use `\inputminted{<syntax>}{<file>}`.

> ℹ️ Information
>
> The minted package uses the Pygments python module for syntax highlighting.
> Therefore Python have to be installed on your system. You can download it from the [Python website](https://www.python.org/downloads/) or use your operating system's package manager.
>
> Some Python distributions do not include Pygments _(see some of the options under "Alternative Implementations" on the Python site)_. So you may need to install Pygments manually with pip: `pip install Pygments`.
>
> You can check if Pygments is installed on your system by running the command `pygmentize --help` in a console window.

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

# Custom document font

To set a custom font for your document, you must add the following font files to the fonts folder:

Required font files:
- `FontName-Bold.ttf`
- `FontName-BoldItalic.ttf`
- `FontName-Italic.ttf`
- `FontName-Regular.ttf`

Optional font files _(for mono font)_:
- `FontNameMono-Regular.ttf`
- `FontNameMono-Bold.ttf`

To apply the font to the document, you need to change the configuration under the "document fonts" section in the `styles/main.sty` file. Set `\setmainfont{}` and optionally `\setmonofont{}` to your `FontName`.

# Update

When new changes are pushed into the template repository, you can update your document with the built-in update script to easily apply the changes to your document.

Opening a document with vscode opens a new console window that automatically runs the `check template updates`-task and notifies you of new updates.

Finally, to update, the task `update template` must be executed (e.g. via Quick Open (<kbd>ctrl</kbd>+<kbd>P</kbd>) and enter `task update template`). You can now choose between the two options `run or continue` and `abort`:

- `run or continue`: Start the update process or continue after the update resulted in conflicts.
- `abort`: Cancel the update process and restore the state before the update. Can only be run after the update resulted in conflicts.

**Update conflicts**

If there are conflicts that cannot be resolved automatically, the update script prompts to resolve the conflicts manually.

Conflicts can be resolved via git command line tools or via the vscode merge editor.

Conflicting files are listed in the Version Control view (<kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>G</kbd> <kbd>G</kbd>), under the "Merge Changes" section. Clicking on an entry opens the merge editor. After the conflicts have been resolved, the merge can be accepted in the editor with the "Accept Merge"-Button or the changes can be staged in the source control view.

To finish the update, the `update template`-task must be run again with the `run or continue`-option.

useful links:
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

<br />
<br />

So to create a new entry in your timeline/table, you need to create a Git commit.

To do this, open the Version Control view (<kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>G</kbd> <kbd>G</kbd>). Under the first section "Changes" you will find a list of changed files since your last commit. If you click on a file, you will see the changes you have made to the file.

Now hover over a changed file in the list and click the `+` icon to add it to the commit. (also called staging) To add (stage) all changed files, move the mouse pointer over the "Changes" section title and click the `+` icon.

When you have staged the files/changes you want, just type a message describing the changes in the top text box. This message will be added to your timeline/table. Finally, click the "Commit" button to complete the commit.

Under the "Commits" section you will find all the commits of the document with additional information and actions.

useful links:
- vscode source control: https://code.visualstudio.com/docs/sourcecontrol/overview
- Git manual: https://git-scm.com/book/en/

# GitHub Workflows

## Automatic document release 

This template comes with a pre-configured GitHub workflow called "Automated Build" that will create and publish your document if the document is in a branch named `main`. By default the release part is disabled.

To enable it, create a new release in your Github repository and tag it with `build`.

## Automatic updates

A workflow called "Automated Update" is automatically started every day. This action creates a pull request when new updates are available. (As long as there are no merge conflicts) If the workflow fails, it is recommended to do the update manually via the update task as described in the section [Update](#update). By default, automatic pull requests are disabled.

To enable this feature, you must enable the permission for the workflow to create pull requests in your repository settings located under "Actions" > "General" > "Workflow permissions".

However, due to GitHub limitations, updates that modify workflow files cannot be committed automatically. Also, workflows that would be triggered on new pull requests are not triggered automatically in this case. To work around these GitHub restrictions, you can add a secret variable called `UPDATE_TOKEN` with a personal access token (PAT) to your repository. This PAT must have access to the "workflow" and "repo" scopes.