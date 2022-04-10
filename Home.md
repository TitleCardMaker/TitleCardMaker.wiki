# Getting Started
> NOTE: Using the TitleCardMaker requires no knowledge of Python, ImageMagick, or programming in general. _However_ it does require at least a basic understanding of using the command line to execute commands. If you get stuck, reach out for help on [the discord](https://discord.gg/bJ3bHtw8wH) to get started.

1. Install the TitleCardMaker, ImageMagick, Python, and Sonarr (if needed). These processes are described [below](#installation).
2.  In the same directory you installed the Maker (alongside `main.py`, `fixer.py`, `requirements.txt`, etc.), create a file called `preferences.yml`
3. Paste the given [complete example](https://github.com/CollinHeist/TitleCardMaker/wiki/Configuring-the-TitleCardMaker#complete-example) inside `preferences.yml` and make the following modifications:
   * Do you want to keep an [archive](https://github.com/CollinHeist/TitleCardMaker/wiki/Archive-Attributes) of title cards?
     * If not, delete the entire `archive:` section
   * Do you want the Maker to automatically refresh Plex after new cards are made?
     * If not, delete the entire `plex:` section
     * If yes, change the `url` and `token` values to match your setup - see [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Plex-Attributes#plex-token) for details on how to get the token
   * Do you want the Maker to use Sonarr for episode titles?
     * If not, delete the entire `sonarr:` section
     * If yes, change the `url` and `api_key` values to match your setup - see [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Sonarr-Attributes) for details
   * Do you want the Maker to use TMDb to get episode images automatically?
     * If not, delete the entire `tmdb:` section
     * If yes, change the `api_key` value to your own API key - see [here](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes#obtaining-an-api-key) for details
   * Do you have ImageMagick running in a docker container?
     * If not, delete the entire `imagemagick` section
     * If yes, change the `container` value to either the name or ID of your docker container - see [here](https://github.com/CollinHeist/TitleCardMaker/wiki/ImageMagick-Attributes#docker-container) for details
4. Alongside `preferences.yml`, create a file `tv.yml`, and enter the following:
```yaml
libraries:
  YOUR_LIBRARY_NAME_HERE:
    path: /your/media/path/

series:
  TV_SHOW_NAME:
    year: SERIES_YEAR
    library: YOUR_LIBRARY_NAME_HERE
```
5. Make the following modifications to `tv.yml`:
  * Modify `YOUR_LIBRARY_NAME_HERE` to the library name within Plex the given series is under (i.e. `TV` or `Anime`)
  * Modify `TV_SHOW_NAME` to the name of the series that you want to create cards for (like `Breaking Bad`) 
  * Modify `xxxx` to the year of the series you are creating cards for (such as `2008`)
  * Add/edit any of the sections detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files) to customize fonts, season titles, etc.
6. If you left Sonarr enabled (__Step 3__), then the Maker will create a file called `data.yml` for you within the `source` directory for the show(s) you entered in __Step 5__. This file will be populated with episode numbers and titles.
   * If you're not using Sonarr, for each show specified in __Step 5__, create a [datafile](https://github.com/CollinHeist/TitleCardMaker/wiki/Data-Files) with episode number and titles, so the Maker knows what cards to make.
7. If you left TMDb enabled (__Step 3__), then the Maker will then attempt to download title card images during __Step 8__.
   * If you disabled TMDb, then within the `source` directory for each show specified in __Step 5__, place images you'd like to use. These need to be named as `s{season}e{episode}` - i.e. the source image for a title card of season 1 episode 3 for Breaking Bad would be located at `source/Breaking Bad (2008)/s1e3.jpg`
8. [Run](https://github.com/CollinHeist/TitleCardMaker/wiki/Running-the-TitleCardMaker) the TitleCardMaker.
   * Depending on how many series you've specified, the first run can take a while. Each standard card takes about 5 seconds to create (on my system).
9. Explore [customization options](https://github.com/CollinHeist/TitleCardMaker/wiki/Configuring-the-TitleCardMaker). 
10. [Join the Discord](https://discord.gg/bJ3bHtw8wH) to get support, make suggestions, or anything else.
11. *(Optional and technical) If you're inspired to create your own _types of cards_ (not just your own cards), see [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Card-Types#creating-a-custom-card-type) for details.*

# Installation
## TitleCardMaker
### Using Git
Using Git is preferred. Navigate to your desired directory, and execute the following command:

```console
# git clone https://github.com/CollinHeist/TitleCardMaker/
```

### Without Git
Download this repo, unzip it, and extract those contents to whatever location you want the program to live. 

> This method isn't recommended, as there is no easy way to get new versions of the Maker.

## Python
The Maker requires [Python](https://www.python.org/) version of at least 3.8+. All package management is done via [pipenv](https://pypi.org/project/pipenv/), or pip with the `requirements.txt` file. Installing the required packages is accomplished with one of the following commands:

```console
# pipenv install
```

```console
# pip3 install -r requirements.txt
```

## Pipenv
To use `pipenv`, which is the recommended execution method, it must first be installed from `pip`. Execute the following command:

```console
# pip3 install pipenv
```

## ImageMagick
ImageMagick is required to create all cards. Check their [website](https://imagemagick.org/) for installation details. If your OS does not support a standalone installation, the maker supports the use of a docker container - I personally use [imagemagick-docker](https://hub.docker.com/r/dpokidov/imagemagick/). Just make sure you specify this container within the [preferences file](https://github.com/CollinHeist/TitleCardMaker/wiki/ImageMagick-Attributes).

## Sonarr
Sonarr is not required by the Maker, however if unused you will have to manually enter all episode titles for each show (which is __very__ tedious). I strongly recommend you install this (see [here](https://sonarr.tv/)), even if you're not using it to gather your media itself.