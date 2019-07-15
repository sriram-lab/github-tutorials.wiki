## Installing Linux on Windows

[Linux](https://en.wikipedia.org/wiki/Linux) is a powerful open-source operating system with many programs, tools, and services (ie Git). If you have never used Linux before, that's fine! This tutorial is written assuming the user (you) has zero experience using the Linux command line.

### Installing the Windows Subsystem for Linux (WSL)
Microsoft has a [very straightforward guide](https://docs.microsoft.com/en-us/windows/wsl/install-win10) to installing Linux on Windows. However, this process can take between 5 minutes to several hours, depending on how well you follow the instructions (personally, I have experienced both while installing WSLs). I will describe the steps AND emphasize certain points in this tutorial.

1. Search for the `PowerShell` command prompt. **Before** clicking on the app, right-click the app and choose to run as an Administrator.

2. In the window, copy and paste the following command. It will prompt you to restart your computer to finish the installation:

`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`

There are many flavors of Linux OSs, and once you have finished restarting your computer, you will need to choose one to install. While I personally run a [Fedora OS](https://getfedora.org/) on my own laptop, I recommend starting with [Ubuntu](https://ubuntu.com/), and will be writing Ubuntu-specific commands for the remainder of the tutorial. 

3. We're going to download Ubuntu 18.04 using the DOS command line. Search for the `Command prompt`, run as an Administrator, and download the file you need using curl:

`curl.exe -L -o ubuntu-1804.appx https://aka.ms/wsl-ubuntu-1804`

4. The file should be downloaded in your current working directory (more on that later). To finish the installation, you can type the following command to finish the installation:

`Add-AppxPackage .\ubuntu-1804.appx`

5. Once you have finished your installation, search for the Ubuntu app and open it. You will be prompted to create a new user account and password.

6. You should have the bare minimum Linux OS installed! Congrats on making it this far. However, you should update your package catalog and upgrade your installed packages after your initial install, and **make updating/upgrading a regular habit**. To do this, type in the following to your Ubuntu terminal and follow the subsequent prompts:

`sudo apt-get update; sudo apt-get upgrade; sudo apt autoclean`

## Considerations for macOS
Luckily the macOS and Linux kernels are very similar, and so most Linux commands will work on the macOS `Terminal`. However, before using Git, I recommend installing [Homebrew](https://brew.sh/), a package manager that is similar to the Debian [apt](https://wiki.debian.org/Apt) package manager.

1. The only step you need to download Homebrew is the following command:

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
`

However, I do recommend reading the [documentation](https://docs.brew.sh/) and playing around with other tools available with brew.

## Installing Git
We will be doing everything from here on in the Linux terminal. 

1. The next step is installing Git, which you can do by typing in the following:

`sudo apt-get install git-all`

This should install all the essential packages for using Git. 

2. Now that we have Git running on our system, we can customize some of the Git parameters. First, we will set the user name and email address. Input the relevant information for your user name and email address (ie your actual name instead of... well, "Your Name"):

`git config --global user.name "Your Name"`

`git config --global user.email "youremail@email.com`

Next, we will set the text editor that will be used when writing messages in Git. The easiest and most intuitive one to get started with is `nano`, but you can feel free to use other popular ones such as `vim` or `emacs` if you're comfortable with those editors. However, for simplicity, I will be writing this tutorial using `nano` as the editor.

4. To set the text editor as `nano`, type in the following:

`git config --global core.editor nano`

5. This was a brief intro to some of the parameters you can input for your Git setup. To see other configuration files that you can change, including text colors, type in:

`git config --list`

6. There will be some commands that you use fairly frequently, but will not know all the parameters for. To find out more about a specific git command, you can type in the `-h` or `--help` arguments in any command. For example:

`git add -h` 

will return

```
usage: git add [<options>] [--] <pathspec>...

    -n, --dry-run         dry run
    -v, --verbose         be verbose

    -i, --interactive     interactive picking
    -p, --patch           select hunks interactively
    -e, --edit            edit current diff and apply
    -f, --force           allow adding otherwise ignored files
    -u, --update          update tracked files
    --renormalize         renormalize EOL of tracked files (implies -u)
    -N, --intent-to-add   record only the fact that the path will be added later
    -A, --all             add changes from all tracked and untracked files
    --ignore-removal      ignore paths removed in the working tree (same as --no-all)
    --refresh             don't add, only refresh the index
    --ignore-errors       just skip files which cannot be added because of errors
    --ignore-missing      check if - even missing - files are ignored in dry run
    --chmod (+|-)x        override the executable bit of the listed files
```

Congrats! We've gone over how to install Linux to our machine, and how to install Git as well as simple Git usage. Next, we'll go over how to start using Git and GitHub together for tracking specific projects or repositories.

## Additional reading
  * Most of the [introduction to Git was summarized from this page](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
  * Super useful step-by-step guide to [installing Linux onto Windows](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
  * [Useful commands for the Linux terminal](https://docs.microsoft.com/en-us/windows/wsl/install-win10), some of which will be covered in the [Bare minimum Linux commands](https://github.com/sriram-lab/github/wiki/The-bare-minimum-Linux-commands) page
