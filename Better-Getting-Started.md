# Introduction
The following steps will walk you through a fresh installation, and creation of the following Title Cards (for demonstrative purposes):

<img src="https://user-images.githubusercontent.com/17693271/162633928-9c943ede-b309-4cf0-9798-9a196ed8791e.jpg" width="400">
<img src="https://user-images.githubusercontent.com/17693271/162633951-c6e7b6fd-1115-45ce-b16c-7282f7eb2198.jpg" width="400">
<img src="https://user-images.githubusercontent.com/17693271/162633910-dec80bdb-37e3-488f-8012-6e6dc885c9cd.jpg" width="400"> 

# Steps
0. [Prerequisites](#step-0-prerequisites)
1. [Installing Python](#step-1-installing-python)
2. [Installing Git](#step-2-installing-git)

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
Python version 3.9 is __required__ to use the Maker. 
## Linux
First check if Python is already installed:

```console
# python3 --version
```

If this doesn't print `Python 3.9.x`, you'll need to install Python. Doing this for any arbitrary Linux distribution is not feasible for me to describe here, but there are likely many articles that can help with this.

## MacOS
First check if Python is already installed:

```console
# python3 --version
```

If this doesn't print `Python 3.9.x`, you'll need to install Python. Follow [this guide](https://docs.python-guide.org/starting/install3/osx/)  on installing using homebrew.

## Windows
First check if Python is already installed:

```console
# python3 --version
```

If this doesn't print `Python 3.9.x`, you'll need to install Python. Go to the [python homepage](https://www.python.org/downloads/windows/) and download the latest __installer version__ of `3.9.x`, likely the 64-bit version. Run the installer, and be sure to select the `Add to Path` checkbox during installation.

Then you will need to enable Powershell scripts, follow the instructions [here](https://windowsloop.com/enable-powershell-scripts-execution-windows-10) to do this.

# Step 2. Installing Git
