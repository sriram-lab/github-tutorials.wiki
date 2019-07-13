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

