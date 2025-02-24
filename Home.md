# Introduction

> [!WARNING]
> This documentation is for v1 - the command line - of TitleCardMaker. If you are a Sponsor and would like to set up the v2 - the UI - see [here](https://titlecardmaker.com/).

The following steps will walk you through a fresh installation, and creation of the following Title Cards (for demonstrative purposes):

<img src="https://user-images.githubusercontent.com/17693271/162633928-9c943ede-b309-4cf0-9798-9a196ed8791e.jpg" width="400">
<img src="https://user-images.githubusercontent.com/17693271/162633951-c6e7b6fd-1115-45ce-b16c-7282f7eb2198.jpg" width="400">
<img src="https://user-images.githubusercontent.com/17693271/162633910-dec80bdb-37e3-488f-8012-6e6dc885c9cd.jpg" width="400"> 

# Steps
0. [Prerequisites](#step-0-prerequisites)
1. [Installing Python](#step-1-installing-python)
2. [Installing Git](#step-2-installing-git)
3. [Installing Pip](#step-3-upgrading-pip)
4. [Installing Pipenv](#step-4-installing-pipenv)
5. [Installing ImageMagick](#step-5-installing-imagemagick)
6. [Installing the TitleCardMaker](#step-6-installing-the-titlecardmaker)
7. [Installing the Required Python Packages](#step-7-installing-the-required-python-packages)
8. [Creating the Global Preferences File](#step-8-creating-the-global-preferences-file)
9. [Creating the Series YAML File](#step-9-creating-the-series-yaml-file)
10. [Creating Data Files](#step-10-creating-data-files)
11. [Adding Source Images](#step-11-adding-source-images)
12. [Running the Maker](#step-12-running-the-maker)
13. [Running the Maker on a Schedule](#step-13-running-the-maker-on-a-schedule)
14. [Syncing with Sonarr, Plex, or Emby](#step-14-syncing-with-sonarr-plex-or-emby)
15. [Patting Yourself on the Back](#step-15-patting-yourself-on-the-back)

> [!NOTE]
> Sonarr is not required by the Maker, however if unused you will have to manually enter all episode titles for each show (which is __very__ tedious). I strongly recommend you install this - but installation will not be covered here. See [here](https://sonarr.tv/), even if you're not using it to gather your media itself.

<details><Summary><h1>Step 0. Prerequisites</h1></Summary>
<details><Summary>Referring to Files</summary>

Throughout this process, I will often write file or directories as `/some/document` (using the forward slash `/`). Although this is the correct way to specify filepaths on Linux and MacOS, Windows users should _interpret_ these as their Windows counterparts - i.e. `\some\document`.

I also do not know your specific file layout, so a lot of the file references here are relative to the TitleCardMaker directory created in [step 6](#step-6-installing-the-titlecardmaker). This means when I write `source/some file` (for example) that is _within_ the `TitleCardMaker` directory, wherever you choose to install that.
</details>

<details><summary>Running Commands</summary>

Text that is formatted as:

```console
some_command
```

Is a command, and is intended to be run in the _terminal_ (sometimes called _console_). For MacOS and Linux, this is the `Terminal` application:

<img src="https://user-images.githubusercontent.com/17693271/162634123-99d69c60-750d-485b-88bf-865f7b6552ca.jpg" width="300">

And on Windows this is `Powershell`:

<img src="https://user-images.githubusercontent.com/17693271/162634215-9aee9a90-b5ce-4aa5-9b83-ab7bbaf3192b.jpg" width="300">

</details>

<details><summary>YAML</summary>

There will also be text, often referred to as [YAML](https://github.com/CollinHeist/TitleCardMaker/wiki/FAQ-and-Terminology#what-is-yaml) that will be written like (notice the highlighting and use of colons `:`):

```yaml
stuff:
  other_stuff: 123
```

This is YAML, and can be written as normal text in whatever plain text editor you have (such as `Notepad` or `TextEdit`).

> NOTE: When writing things text in YAML files with a colon followed by a space (`: `), this _must_ be entered in quotes. So for example: `Avatar: The Last Airbender` would need to be entered as `"Avatar: The Last Airbender"`

> NOTE: It is important, when writing your own YAML and copying the YAML from this tutorial, that you use the spacing as shown. YAML files use indents to detect what information is _underneath_ or "an attribute of" other info.

</details>

---

</details>

<details><Summary><h1>Step 1. Installing Python</h1></Summary>

Python version 3.9 is __required__ to use the Maker. First check if Python is already installed:

```console
python3 --version
```

If this doesn't print `Python 3.9.x`, you'll need to install Python.

<details><summary>Linux</summary>

Doing this for any arbitrary Linux distribution is not feasible for me to describe here, but there are likely many articles that can help with this.
</details>

<details><summary>MacOS</summary>

Follow [this guide](https://docs.python-guide.org/starting/install3/osx/) on installing using homebrew.
</details>

<details><summary>Windows</summary>

Go to the [python homepage](https://www.python.org/downloads/windows/) and download the latest __installer version__ of `3.9.x`, the 64-bit version. Run the installer, and be sure to select the `Add to Path` checkbox during installation.

Then you will need to enable Powershell scripts, follow the instructions [here](https://windowsloop.com/enable-powershell-scripts-execution-windows-10) to do this.

</details>

---

</details>

<details><Summary><h1>Step 2. Installing Git</h1></Summary>

First check if git is already installed:

```console
git --version
```

If this doesn't print some variation of `git version x.xx.xx`, you'll need to install git.

<details><summary>Linux</summary>

Follow [these instructions](https://git-scm.com/download/linux).
</details>

<details><summary>MacOS</summary>

Follow [these instructions](https://git-scm.com/download/mac), I personally recommend using homebrew.
</details>

<details><summary>Windows</summary>

1. Download the 64-bit Standalone Installer from [here](https://git-scm.com/download/win).
2. Run the installer, and click through until you get to the "Choosing the default editor used by Git" step. I _strongly_ recommend changing the default editor to something other than Vim (such as Sublime Text, Notepad++).
3. Continue clicking through until you get to the "Adjusting your PATH environment" step and make sure that the (Recommended) option of "Git from the command line and also from 3rd-party software" option is selected.
4. Finish the installation.

</details>

---

</details>

<details><Summary><h1>Step 3. Upgrading Pip</h1></Summary>

Pip is the Python _package_ manager, and is used to install the Python dependencies for the Maker. Execute the following command to upgrade pip:

```console
python3 -m pip install --upgrade pip
```

---

</details>

<details><Summary><h1>Step 4. Installing Pipenv</h1></Summary>

Pipenv is used to create virtual environments which are used to keep Maker packages separate from the rest of your filesystem. To install this, execute the following command:

```console
pip3 install pipenv
```

---

</details>

<details><Summary><h1>Step 5. Installing ImageMagick</h1></Summary>

The below sections describe installing ImageMagick _globally_ on the host machine. An alternative to each of these is [using docker](#docker-container).

<details><summary>Linux</summary>

Depending on your Linux distro, you might be able to use whatever package manager comes installed. Some of the common installations are detailed [here](https://www.xmodulo.com/install-imagemagick-linux.html). For example, on Debian, and Ubuntu, the following command works:

```console
sudo apt-get install imagemagick
```
</details>

<details><summary>MacOS</summary>

Follow the ImageMagick installation and setup instructions listed [here](https://imagemagick.org/script/download.php).
</details>

<details><summary>Windows</summary>

Download the Windows Binary Release from the [ImageMagick website](https://imagemagick.org/script/download.php#windows).

During the installation, be sure to check the `Add application directory to your system path` and `Install legacy utilities (e.g. convert)` boxes (see below). The other options are, well, optional.

<img src="https://user-images.githubusercontent.com/17693271/164367692-ebe28965-50bd-4db5-8e7b-259605119f37.png" width="400">
</details>

<details><summary>Docker Container</summary>

ImageMagick can also be installed in a Docker container. The installation of Docker is not covered here. The container I use is [dpokidov/imagemagick](https://hub.docker.com/r/dpokidov/imagemagick/). 

You will __need__ to mount/pass the necessary volumes 1:1 for both the Maker _and_ your Media directories, in order for the Maker to work. For example, if you have installed the Maker at `/Documents/TitleCardMaker/`, and your Media is at `/Documents/Media/`, then you can mount using either of these commands:

```bash
docker run --name="ImageMagick" --entrypoint="/bin/bash" -dit -v /Documents/:/Documents/ dpokidov/imagemagick
docker run --name="ImageMagick" --entrypoint="/bin/bash" -dit -v /Documents/TitleCardMaker/:/Documents/TitleCardMaker/ -v /Documents/Media/:/Documents/Media/ dpokidov/imagemagick
```

The specific directories shown above might not be (and probably aren't) applicable to your installation, you just need to make sure the following directories are mounted:

- Your installation directory for the TitleCardMaker
- All locations where you want the Maker to create cards (i.e. your media libraries)

</details>

---

</details>

<details><Summary><h1>Step 6. Installing the TitleCardMaker</h1></Summary>

In your command interface (Terminal or Powershell), change directories into wherever you want to install the TitleCardMaker with `cd` (I show installing at `~/Documents/` in this example), and then execute the following commands:

```bash
cd ~/Documents
git clone https://github.com/CollinHeist/TitleCardMaker/
cd TitleCardMaker
```

This will create a folder `TitleCardMaker` folder within the current directory. The following steps assume you remain in the directory in which TitleCardMaker was installed.

> NOTE: If you ever want to update TCM, navigate to this same installation directory and execute `git pull origin`

---

</details>

<details><Summary><h1>Step 7. Installing the Required Python Packages</h1></Summary>

To create a virtual environment and install all of the Maker's required packages, execute the following command:

```console
pipenv install
```

At this point, we can verify the required packages have been installed by executing the following command:

```console
pipenv run python3 main.py --run
```

This should print some variation of: `[CRITICAL] Preference file "...preferences.yml" does not exist`, but indicates that the Maker has been setup correctly.

If the print out has "weird" characters - like `←[33;20m` or `←[0m` - at the beginning/end of the print statements, this means your console program does not support color printing. Fix this by adding `--no-color` or `-nc` to your run commands. 

> NOTE: If you get an error when executing `pipenv` commands, try prefacing the command with `python3 -m pipenv ...`

---

</details>

<details><Summary><h1>Step 8. Creating the Global Preferences File</h1></Summary>

<details><summary>Starting Point</summary>

Copy the below text and save it as `preferences.yml` in the TitleCardMaker folder.

```yaml
options:
  source: ./source/
  series: ./tv.yml
  episode_data_source: sonarr
  
plex:
  url: YOUR_PLEX_URL
  token: YOUR_PLEX_TOKEN

sonarr:
  url: YOUR_SONARR_URL
  api_key: YOUR_SONARR_API_KEY

tmdb:
  api_key: YOUR_TMDB_API_KEY

imagemagick:
  container: ImageMagick
```

</details>

> NOTE: Although not explicitly covered in this tutorial, Emby can be used instead of (or alongside) Plex. The setup is practically the same, but an example of the Emby settings can be found [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Emby).

<details><summary>Plex</summary>

Adding your Plex configuration details allows the Maker to automatically refresh the metadata of a show after it's created title cards. This can also be used to automatically create cards for _all_ series in your Plex library, but that behavior is detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Plex-Attributes#yaml-sync).

If you are _not_ using Plex, or do not want the Maker to automatically set the title cards within Plex, delete the entire `plex` section. If you still want Plex to pull in the cards the "manual way" (i.e. matching filenames), you will need to configure Plex to [use local assets](https://github.com/CollinHeist/TitleCardMaker/wiki/Plex-Attributes#configuring-plex-to-use-local-assets)

If you _are_ using Plex, replace `YOUR_PLEX_URL` with the URL of your Plex server; and `YOUR_PLEX_TOKEN` with your Plex X-Token - the process to get this is detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Plex-Attributes#finding-the-x-plex-token).

</details>

<details><summary>Sonarr</summary>

Adding your Sonarr configuration details allows the Maker to automatically get episode titles (these can also come from Plex or TMDb), and improves the accuracy and speed of the automated image gathering process. This can also be used to automatically create cards for _all_ series in Sonarr, but that behavior is detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Sonarr-Attributes#yaml-sync).

If you are _not_ using Sonarr, delete the entire `sonarr` section. In this case, you'll also need to change the `episode_data_source` setting under `options` to either `tmdb` or `plex` (see more [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#episode-data-source)).

If you _are_ using Sonarr, replace `YOUR_SONARR_URL` with the URL of your Sonarr URL; and `YOUR_SONARR_API_KEY` with your Sonarr's API key. This API key can be accessed via Settings > General > Security > API Key (see below). For each series you want to get episodes from, you need to make sure to add it within Sonarr.

<img src="https://i.ibb.co/fH5wtSK/Screen-Shot-2022-03-06-at-10-33-08-PM.jpg" width="800">

> NOTE: The provided Sonarr URL should be the API v3 type of URL, so if you access Sonarr at `http://192.168.0.1:8989`, then you should provide `http://192.168.0.1:8989/api/v3/` as the URL

</details>

<details><summary>TMDb</summary>

Adding an API key for TMDb allows the Maker to automatically download source images for title cards (these can also come directly from Plex), logos for [summaries](https://github.com/CollinHeist/TitleCardMaker/wiki/Archive-Attributes#summary-options), and [translated episode titles](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes#title-translation).

If you are _not_ using TMDb, delete the entire `tmdb` section. In this case, you'll need to find and download your own source images (or , which is covered in [Step 11](#step-11-adding-source-images).

If you _are_ using TMDb, replace `YOUR_TMDB_API_KEY` with your personal API key from TMDb. To get the API key, follow [TMDb's instructions](https://developers.themoviedb.org/3/getting-started/introduction).

</details>

<details><summary>ImageMagick</summary>

If you _are_ using ImageMagick within a standalone docker container, then this section is required. You can leave it as-is if you named your container `ImageMagick` (as shown [here](#https://github.com/CollinHeist/TitleCardMaker/wiki/ImageMagick-Attributes#docker-container)).

If are are _not_ using ImageMagick within a docker container, then you can delete the entire `imagemagick` section.

</details>

---

</details>

<details><Summary><h1>Step 9. Creating the Series YAML File</h1></Summary>

<details><summary>Starting Point</summary>

Copy the below text and save it as `tv.yml` in the TitleCardMaker folder.

```yaml
libraries:
  TV:
    path: ./media/TV/

  Anime:
    path: ./media/Anime/
    card_type: anime

series:
  Mr. Robot (2015):
    library: TV
    font:
      color: "#CE3F39"
      file: ./fonts/MR ROBOT.ttf
    seasons:
      0: "specials_0.0"
      1: "season_1.0"
      2: "season_2.0"
      3: "season_3.0"
      4: "season_4.0"
  
  "Demon Slayer: Kimetsu no Yaiba (2019)":
    library: Anime
    translation:
    - language: ja
      key: kanji
    seasons:
      1: Finding my Life's Purpose
      2: Mugen Train
      3: Entertainment District

  The Mandalorian (2019):
    library: TV
    card_type: star wars
    episode_text_format: "Chapter {abs_number}"
```

Create a folder called `fonts` in your TitleCardMaker installation directory, and then download the Mr. Robot font from [here](https://fontmeme.com/fonts/mr-robot-font/), and save it at `fonts/MR ROBOT.ttf`.

</details>

<details><summary>Explanation</summary>

For the example, we'll assume you have two Plex libraries called "TV" and "Anime", and that they live under the `Media` directory.

There is a lot of detail here. All aspects are explained in greater detail [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files).

</details>

---

</details>

<details><Summary><h1>Step 10. Creating Data Files</h1></Summary>

> NOTE: If you have properly assigned your [episode data source](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#episode-data-source), you can skip this step as TCM will create data files for you. This is the case for 99.9% of users.

Data files are where episode data is stored for creating title cards. These are described in detail [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Data-Files). Depending in your [episode data source](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#episode-data-source), the Maker will automatically create and update these for you. 

For this example, we'll be creating them manually to create the three cards shown at the beginning. Start by creating a folder called `source` underneath your TitleCardMaker installation directory.

<details><summary>Mr. Robot</summary>

Create a folder underneath `source` called `Mr. Robot (2015)`. Within *that* folder, copy the below text and save it in a text file called `data.yml`:

```yaml
data:
  Season 1:
    2:
      title: eps1.1_ones-and-zeroes.mpeg
```

</details>

<details><summary>Demon Slayer: Kimetsu no Yaiba</summary>

Create a folder underneath `source` called `Demon Slayer - Kimetsu no Yaiba (2019)`. Within *that* folder, copy the below text and save it in a text file called `data.yml`:

```yaml
data:
  Season 3:
    10:
      title: Never Give Up
      kanji: 絶対諦めない
```

</details>

<details><summary>The Mandalorian</summary>

Create a folder underneath `source` called `The Mandalorian (2019)`. Within *that* folder, copy the below text and save it in a text file called `data.yml`:

```yaml
data:
  Season 1:
    2:
      title: "Chapter 2: The Child"
      abs_number: 2
```

</details>

---

</details>

<details><Summary><h1>Step 11. Adding Source Images</h1></Summary>

> NOTE: If you enabled TMDb, you can skip this step as TCM will download source images for you. This is the case for 99.9% of users.

Generally, TCM will download source images automatically. For this example, download the following images manually:

- Download [Mr. Robot S01E02](https://www.themoviedb.org/t/p/original/rjM4hZGeTSG1ckxWa91DBUIWD5S.jpg) and save it at `source/Mr. Robot (2015)/s1e2.jpg`
- Download [Demon Slayer - Kimetsu no Yaiba S03E10](https://www.themoviedb.org/t/p/original/9vq4YJdsQ53D4CqQQumRHg6gLgg.jpg) and save it at `source/Demon Slayer - Kimetsu no Yaiba (2019)/s3e10.jpg`
- Download [The Mandalorian S01E02](https://i.ibb.co/dKNrk1d/s1e2.jpg) and save it at `source/The Mandalorian (2019)/s1e2.jpg`

---

</details>

<details><Summary><h1>Step 12. Running the Maker</h1></Summary>

With all the required files created, the only thing left is to run the Maker! Execute the following command:

```console
pipenv run python main.py --run
```

If you've enabled Sonarr, this will modify the datafiles we just created and add all the episode info from Sonarr. However, existing episode data is not overwritten in this process.

The Maker will then systematically create title cards for each show we defined in [step 9](#step-9-creating-the-series-yaml-file). These will be located under `media/TV/Mr. Robot (2015)/Season 1/Mr. Robot (2015) - S01E02.jpg`, `media/Anime/Demon Slayer - Kimetsu no Yaiba (2019)/Season 3/Demon Slayer - Kimetsu no Yaiba (2019) - S03E10.jpg`, and `media/TV/The Mandalorian (2019)/Season 1/The Mandalorian (2019) - S01E02.jpg`.

> NOTE: If you get an error when executing `pipenv` commands, try prefacing the command with `python3 -m pipenv ...`

If you get an error during this command that looks something like `UnicodeDecodeError: 'utf-8' codec can't decode byte...`, then make sure all your files are being saved in `UTF-8` encoding. This is necessary for any file with Unicode - so characters like `é`, or `絶` - and is especially important on Windows and Synology DSM (as their default encoding is _not_ UTF-8).

---

</details>

<details><Summary><h1>Step 13. Running the Maker on a Schedule</h1></Summary>

The above command will run the Maker once and then stop. If you'd like to configure the Maker to automatically run on a set interval (starting at a set time), you can use the following command:

```console
pipenv run python main.py --runtime 22:00 --frequency 12h
```

This runs the Maker every 12 hours, starting at 22:00 (10:00 PM local time). These can be adjusted, see [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Running-the-TitleCardMaker#-t---time---runtime) for details.

---

</details>

<details><Summary><h1>Step 14. Syncing with Sonarr, Plex, or Emby</h1></Summary>

The manual creation of series YAML files (the files that list which series to create title cards for), detailed in [step 9](#step-9-creating-the-series-yaml-file), can be quite tedious if you have hundreds of series you want to create cards for. To make this easier, TCM can "sync" to either Sonarr, Plex, or Emby and create a generic series YAML file for you.

If you're using Sonarr, I'd personally recommend that over Plex/Emby, as their API's are relatively slow and Sonarr's tags can be utilized to create more customized behavior. Setting up this sync behavior is detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/YAML-Sync).

---

</details>

<details><Summary><h1>Step 15. Patting Yourself on the Back</h1></Summary>

<img src="https://external-content.duckduckgo.com/iu/?u=http%3A%2F%2Fi.imgur.com%2FCncnJmJ.gif&f=1&nofb=1" height="200"/>

Feel free to reach out on [the discord](https://discord.gg/bJ3bHtw8wH) if there has been any hitches along the way, or you have any questions or suggestions! And if you feel so inclined, support the project on [GitHub](https://github.com/sponsors/CollinHeist) or [BuyMeACoffee](https://www.buymeacoffee.com/CollinHeist)!

---

</details>