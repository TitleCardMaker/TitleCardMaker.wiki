# Introduction
The following steps will walk you through a fresh installation, and creation of the following Title Cards (for demonstrative purposes):

<img src="https://user-images.githubusercontent.com/17693271/162633928-9c943ede-b309-4cf0-9798-9a196ed8791e.jpg" width="400">
<img src="https://user-images.githubusercontent.com/17693271/162633951-c6e7b6fd-1115-45ce-b16c-7282f7eb2198.jpg" width="400">
<img src="https://user-images.githubusercontent.com/17693271/162633910-dec80bdb-37e3-488f-8012-6e6dc885c9cd.jpg" width="400"> 

# Steps
0. [Prerequisites](#step-0-prerequisites)
1. [Installing Python](#step-1-installing-python)
2. [Installing Git](#step-2-installing-git)
3. [Upgrading Pip](#step-3-upgrading-pip)
4. [Installing Pipenv](#step-4-installing-pipenv)
5. [Installing ImageMagick](#step-5-imagemagick)
6. [Installing TitleCardMaker](#step-6-install-titlecardmaker)

# Step 0. Prerequisites
## Running Commands
Text that is formatted as (Notice the preceding `#`):

```console
# some_command
```

Is a command, and is intended to be run in the _terminal_ (sometimes called _console_). For MacOS and Linux, this is the `Terminal` application:

<img src="https://user-images.githubusercontent.com/17693271/162634123-99d69c60-750d-485b-88bf-865f7b6552ca.jpg" width="300">

And on Windows this is `Powershell`:

<img src="https://user-images.githubusercontent.com/17693271/162634215-9aee9a90-b5ce-4aa5-9b83-ab7bbaf3192b.jpg" width="300">

## Other Text
There will also be text, often referred to as [YAML](https://github.com/CollinHeist/TitleCardMaker/wiki/FAQ-and-Terminology#what-is-yaml) that will be written like (notice the highlighting and use of colons `:`):

```yaml
stuff:
  other_stuff: 123
```

This is YAML, and can be written as normal text in whatever plain text editor you have (such as `Notepad` or `TextEdit`).

# Step 1. Installing Python
Python version 3.9 is __required__ to use the Maker. First check if Python is already installed:

```console
# python3 --version
```

If this doesn't print `Python 3.9.x`, you'll need to install Python. 
## Linux
Doing this for any arbitrary Linux distribution is not feasible for me to describe here, but there are likely many articles that can help with this.

## MacOS
Follow [this guide](https://docs.python-guide.org/starting/install3/osx/) on installing using homebrew.

## Windows
Go to the [python homepage](https://www.python.org/downloads/windows/) and download the latest __installer version__ of `3.9.x`, the 64-bit version. Run the installer, and be sure to select the `Add to Path` checkbox during installation.

Then you will need to enable Powershell scripts, follow the instructions [here](https://windowsloop.com/enable-powershell-scripts-execution-windows-10) to do this.

# Step 2. Installing Git
First check if git is already installed:

```console
# git --version
```

If this doesn't print some variation of `git version x.xx.xx`, you'll need to install git. 
## Linux
Follow [these instructions](https://git-scm.com/download/linux).

## MacOS
Follow [these instructions](https://git-scm.com/download/mac), I personally recommend using homebrew.

## Windows
1. Download the 64-bit Standalone Installer from [here](https://git-scm.com/download/win).
2. Run the installer, and click through until you get to the "Choosing the default editor used by Git" step. I _strongly_ recommend changing the default editor to something other than Vim (such as Sublime Text, Notepad++).
3. Continue clicking through until you get to the "Adjusting your PATH environment" step and make sure that the (Recommended) option of "Git from the command line and also from 3rd-party software" option is selected.
4. Finish the installation.

# Step 3. Upgrading Pip
Pip is the Python _package_ manager, and is used to install the Python dependencies for the Maker. Execute the following command to upgrade pip:

```console
$ python3 -m pip install --upgrade pip
```

# Step 4. Install Pipenv
Pipenv is used to create virtual environments which are used to keep Maker packages separate from the rest of your filesystem. To install this, execute the following:

```console
$ pip3 install pipenv
```
# Step 5. Install ImageMagick
ImageMagick is required to make all title cards. 
## Linux
### Package Manager
Depending on your Linux distro, you might be able to use whatever package manager comes installed. Some of the common installations are detailed [here](https://www.xmodulo.com/install-imagemagick-linux.html). For example, on Debian, and Ubuntu, the following command works:

```console
$ sudo apt-get install imagemagick
```

### Docker Container
If this is not available (or not desired), then ImageMagick can also be installed in a Docker container. The installation of Docker is not covered here. The container I use is [dpokidov/imagemagick](https://hub.docker.com/r/dpokidov/imagemagick/). 

## MacOS


## Windows


# Step 6. Install TitleCardMaker
In your command interface (Terminal or Powershell), change directory into wherever you want to install the TitleCardMaker with `cd` (I show installing at `~/Documents` in this example), and then execute the following commands:

```bash
$ cd ~/Documents
$ git clone https://github.com/CollinHeist/TitleCardMaker/
$ cd TitleCardMaker
```

This will create a folder `TitleCardMaker` folder within the current directory.