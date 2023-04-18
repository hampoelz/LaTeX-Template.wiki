## **Supported Operating Systems:**
- [x] [Windows](#windows)
  - [Automatic Setup](#automatic-setup-windows)
  - [Manual Setup](#manual-setup-windows)
- [x] [Linux](#linux)
  - [Manual Setup](#manual-setup-linux)

# Windows

## Automatic Setup (Windows)

This project includes a script that will install and configure all the necessary software on first run and set up your document based on this template. No administrative permissions are required.

_Depending on what programs you have already installed up to ~5 GB could be downloaded and installed._

The script can be run multiple times to set up multiple documents.

1. Navigate to the folder where you want to create a new document _(Note: The script will create a new subfolder there for the document files)_
3. Copy and paste the following command into the File Explorer address bar or into a console and press <kbd>Enter</kbd>:

```ps
cmd /v /c "set "NAME=LaTeXDocument" && curl -s https://raw.githubusercontent.com/hampoelz/LaTeX-Template/main/scripts/install.bat -o "!NAME!.bat" && ".\!NAME!.bat""
```

Name the folder of document files directly by replacing `LaTeXDocument` at the beginning of the command with the name you want.

> _Troubleshooting:_
> - _Installation gets stuck on a Texlive package: Try to press <kbd>Enter</kbd>_
> - _Building the document is not possible after successful installation: Try to restart VS Code._

_See [Usage](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage) section to learn more about how to use the template._

## Manual Setup (Windows)

**Required software**:

- [git](https://gitforwindows.org/) _≥ v2.22_
- [vs-code](https://code.visualstudio.com/)
- a TeX distribution _([texlive](https://www.tug.org/texlive/) or [miktex](https://miktex.org/) for example)_
- [latexmk](https://ctan.org/pkg/latexmk/)
- [luatex](https://ctan.org/pkg/luatex)
- [lacheck](https://ctan.org/pkg/lacheck)

> **It is not recommended to use MikTeX!** If you still want to use MikTeX, make sure you have a [perl](https://www.perl.org/) distribution _([strawberry-perl](https://strawberryperl.com/) for example)_ installed on your system.

After everything is installed, set up your document based on this template:

1. The first thing you need to do is create a new folder where the document will come
2. Initialize a new Git repository in this folder using the `git init` command
3. Run the following command:

```ps
curl -s https://raw.githubusercontent.com/hampoelz/LaTeX-Template/main/scripts/update.bat -o ..\update.bat && ..\update.bat && del ..\update.bat
```

Open the folder with vscode and you can start writing.

_See [Usage](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage) section to learn more about how to use the template._

# Linux

## Manual Setup (Linux)

**Required software**:

- [git](https://git-scm.com/) _≥ v2.22_
- [perl](https://www.perl.org/)
- [vs-code](https://code.visualstudio.com/)
- [texlive-full](https://www.tug.org/texlive/)
- [jq](https://stedolan.github.io/jq/) _(only required on devices with ARM architecture)_

It is recommended to use an **ArchLinux-based distribution**, as the latest packages are available there:

```bash
# Install git, perl, jq and texlive
sudo pacman -S git perl jq texlive-most texlive-latexextra texlive-bibtexextra biber

# Install vs-code
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/visual-studio-code-bin.git
cd visual-studio-code-bin
makepkg -si
```

If you're using a **Debian-based distribution**, use these commands to install everything:

> ⚠️ Warning
>
> The `texlive-full` package takes up around 6GB of disk space, you can save around 3GB by installing texlive without docs, lang packs and cjk packs. Below you will find a tutorial.
 
```bash
# Install git, perl and jq
sudo apt install git perl jq
 
# Install vs-code
# credits: https://code.visualstudio.com/docs/setup/linux
sudo apt install wget gpg
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
sudo sh -c 'echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" /etc/apt/sources.list.d/vscode.list'
rm -f packages.microsoft.gpg

sudo apt install apt-transport-https
sudo apt update
sudo apt install code

# Install texlive-full ...
sudo apt install texlive-full

# ... or install texlive-full without docs, lang packs and cjk packs ...
# credits: https://gist.github.com/shivams/0e62b79aaef345560c11aa1862b7029c
sudo apt install `sudo apt --assume-no install texlive-full | awk '/The following additional packages will be installed/{f=1;next} /Suggested packages/{f=0} f' | tr ' ' '\n' | grep -vP 'doc$' | grep -vP 'texlive-lang' | grep -vP 'latex-cjk' | tr '\n' ' '`

# ... and install the language packs selectively. For example:
sudo apt install texlive-lang-english texlive-lang-european texlive-lang-german
```

After everything is installed, you can now set up your document based on this template:

1. Create a folder
2. Initialize a new Git repository in this folder
3. Run the following command:

```bash
curl -s https://raw.githubusercontent.com/hampoelz/LaTeX-Template/main/scripts/update.sh -o ../update.sh && bash ../update.sh && rm ../update.sh
```

Open the folder with vscode and you can start writing.

_See [Usage](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage) section to learn more about how to use the template._