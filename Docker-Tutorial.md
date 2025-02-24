# Introduction

> [!WARNING]
> This documentation is for v1 - the command line - of TitleCardMaker. If you are a Sponsor and would like to set up the v2 - the UI - see [here](https://titlecardmaker.com/).

The TitleCardMaker can also be installed with Docker. The benefit of using a Docker container is that all the required packages and software are already installed for you (skipping steps 1-7 of to the regular setup process). 

The following steps will walk you through a fresh installation using the [docker container](https://hub.docker.com/repository/docker/collinheist/titlecardmaker), and creation of the following Title Cards (for demonstrative purposes):

<img src="https://user-images.githubusercontent.com/17693271/162633928-9c943ede-b309-4cf0-9798-9a196ed8791e.jpg" width="400">
<img src="https://user-images.githubusercontent.com/17693271/162633951-c6e7b6fd-1115-45ce-b16c-7282f7eb2198.jpg" width="400">
<img src="https://user-images.githubusercontent.com/17693271/162633910-dec80bdb-37e3-488f-8012-6e6dc885c9cd.jpg" width="400"> 

# Sample Docker Compose
<details><summary>Expand</summary>

```yaml
---
version: "2.1"
services:
  titlecardmaker:
    image: collinheist/titlecardmaker:TAG_HERE    # master or develop
    container_name: TitleCardMaker
    environment:
      - PUID=1000                                 # Your GID/UID
      - PGID=1000
      - TZ=America/Detroit                        # your time zone
      - TCM_MISSING=/config/missing.yml
      - TCM_RUNTIME=22:00
      - TCM_FREQUENCY=12h
    volumes:
      - FULL_INSTALL_DIRECTORY\config:/config    # Change these
      - FULL_INSTALL_DIRECTORY\config:/maker/logs
    restart: unless-stopped
```

</details>

# Steps
0. [Prerequisites](#step-0-prerequisites)
1. [Installing Docker](#step-1-installing-docker)
2. [Choosing an Installation Directory](#step-2-choosing-an-installation-directory)
3. [Identifying Your Media Directories](#step-3-identifying-your-media-directories)
4. [Choosing the Right Container](#step-4-choosing-the-right-container)
5. [Creating the Global Preferences File](#step-5-creating-the-global-preferences-file)
6. [Creating the Series YAML File](#step-6-creating-the-series-yaml-file)
7. [Creating Data Files](#step-7-creating-data-files)
8. [Adding Source Images](#step-8-adding-source-images)
9. [Creating the Docker Container](#step-9-creating-and-running-the-docker-container)
10. [The Results](#step-10-the-results)
11. [Syncing with Sonarr, Plex, or Emby](#step-11-syncing-with-sonarr-plex-or-emby)
12. [Patting Yourself on the Back](#step-12-patting-yourself-on-the-back)

> NOTE: Sonarr is not required by the Maker, however if unused you will have to manually enter all episode titles for each show (which is __very__ tedious). I strongly recommend you install this - but installation will not be covered here. See [here](https://sonarr.tv/), even if you're not using it to gather your media itself.

<details><Summary><h1>Step 0. Prerequisites</h1></Summary>
<details><Summary>Referring to Files</summary>

Throughout this process, I will often write file or directories as `/some/document` (using the forward slash `/`). Although this is the correct way to specify filepaths on Linux and MacOS, Windows users should _interpret_ these as their Windows counterparts - i.e. `\some\document`.

I also do not know your specific file layout, so a lot of the file references here are relative to the TitleCardMaker directory created in [step 6](#step-6-installing-the-titlecardmaker). This means when I write `source/some file` (for example) that is _within_ the `TitleCardMaker` directory, wherever you choose to install that.
</details>

<details><summary>Running Commands</summary>

Text that is written as..

```console
some_command
```

Is a command, and is intended to be run in the _terminal_ (sometimes called _console_).

For MacOS and Linux, this is the `Terminal` application:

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

<details><Summary><h1>Step 1. Installing Docker</h1></Summary>

First check if Docker is installed:

```console
docker version --format '{{.Server.Version}}'
```

If this doesn't print some version number like `xx.yy.zz`, you'll need to install Docker.

---

</details>

<details><Summary><h1>Step 2. Choosing an Installation Directory</h1></Summary>

<details><summary>Background</summary>

Docker containers aren't "installed" like a typical program in that you don't put a Docker container into a specific folder; instead, think of it as installing a completely _separate_ file system on your machine.

Because the container's filesystem is separated from your machine's, you need to pass your local configuration and media files into the Docker container. This will allow the Maker to access your files. This is done by "mounting" or "mapping" (interchangeable terms) a "volume".

</details>

<details><summary>Selecting a Folder</summary>

Identify where you want to store all the configuration files for the Maker (such as your preferences, source files, etc.) For this example, I'll be installing the Maker at `/Documents/TitleCardMaker/`. 

Get the __complete__ filepath of this installation directory (such as `/Documents/TitleCardMaker/` or `C:\Documents\TitleCardMaker`). This is the volume we'll mount into the docker container, so take note of it for [Step 5](#step-5-creating-the-global-preferences-file).

</details>

---

</details>

<details><Summary><h1>Step 3. Identifying Your Media Directories</h1></Summary>

If you want the Maker to create title cards and store them alongside their associated media (i.e. video and card files in the same folders), then you will also need to mount your media directories into the Maker. This is __not required or recommended__, and putting all your cards in a local `card` folder WILL be easier.

For this example, I'll assume my media is at `/Documents/Media/`. Get the __complete__ filepath of this directory. This is another volume we'll mount into the docker container, so take note of it for [Step 5](#step-5-creating-the-global-preferences-file). This will be mounted to `/Media` in the container.

> NOTE: If your libraries are in separate folders or drives, that's no problem. You can mount any number of volumes when creating the Docker container. Just take note of each of these directories for the following steps.

---

</details>

<details><Summary><h1>Step 4. Choosing the Right Container</h1></Summary>

There are two choices/tags of docker container to use, both are outlined below:

| Docker Tag | Description | Note |
| :---: | :---: | :--- |
| `latest` | The most up-to-date (stable) release of the Maker | Recommended for most users |
| `master` | The most up-to-date (stable) release of the Maker | Recommended for most users |
| `develop` | The work-in-progress (unstable) release of the Maker | Not recommended _unless_ you want to work with or test new features |

These tags are identical to the branches you see here on GitHub (`latest` being the same as `master`).

---

</details>

<details><Summary><h1>Step 5. Creating the Global Preferences File</h1></Summary>

<details><summary>Starting Point</summary>

Copy the below text and save it at `TitleCardMaker/config/preferences.yml` in your chosen installation folder.

```yaml
options:
  source: /config/source/
  series: /config/tv.yml
  episode_data_source: sonarr
  
plex:
  url: YOUR_PLEX_URL
  token: YOUR_PLEX_TOKEN

sonarr:
  url: YOUR_SONARR_URL
  api_key: YOUR_SONARR_API_KEY

tmdb:
  api_key: YOUR_TMDB_API_KEY
```
</details>

> NOTE: Although not explicitly covered in this tutorial, Emby and Jellyfin can be used instead of (or alongside) Plex. The setup is practically the same, but an example of the Emby settings can be found [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Emby).

<details><summary>Plex</summary>

Adding your Plex configuration details allows the Maker to automatically refresh the metadata of a show after it's created title cards.

If you are _not_ using Plex, or do not want the Maker to automatically set the title cards within Plex, delete the entire `plex` section. If you still want Plex to pull in the cards the "manual way" (i.e. matching filenames), you will need to configure Plex to [use local assets](https://github.com/CollinHeist/TitleCardMaker/wiki/Plex-Attributes#configuring-plex-to-use-local-assets)

If you _are_ using Plex, replace `YOUR_PLEX_URL` with the URL of your Plex server; and `YOUR_PLEX_TOKEN` with your Plex X-Token - the process to get this is detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Plex-Attributes#finding-the-x-plex-token).
</details>

<details><summary>Sonarr</summary>

Adding your Sonarr configuration details allows the Maker to automatically get episode titles, and improves the accuracy and speed of the automated image gathering process.

If you are _not_ using Sonarr, delete the entire `sonarr` section. In this case, you'll also need to change the `episode_data_source` setting under `options` to either `tmdb` or `plex` (see more [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#episode-data-source)).

If you _are_ using Sonarr, replace `YOUR_SONARR_URL` with the URL of your Sonarr URL; and `YOUR_SONARR_API_KEY` with your Sonarr's API key. This API key can be accessed via Settings > General > Security > API Key (see below). For each series you want to get episodes from, you need to make sure to add it within Sonarr.

<img src="https://i.ibb.co/fH5wtSK/Screen-Shot-2022-03-06-at-10-33-08-PM.jpg" width="800">
</details>

<details><summary>TMDb</summary>

Adding an API key for TMDb allows the Maker to automatically download source images for title cards, logos for [summaries](https://github.com/CollinHeist/TitleCardMaker/wiki/Archive-Attributes#summary-options) and cards, and [translated episode titles](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes#title-translation).

If you are _not_ using TMDb, delete the entire `tmdb` section. In this case, you'll need to find and download your own source images (or set TCM to grab them from Plex), which is covered in [Step 10](#step-10-adding-source-images).

If you _are_ using TMDb, replace `YOUR_TMDB_API_KEY` with your personal API key from TMDb. To get the API key, follow [TMDb's instructions](https://developers.themoviedb.org/3/getting-started/introduction).

</details>

---

</details>

<details><Summary><h1>Step 6. Creating the Series YAML File</h1></Summary>

The following YAML is an __example__ which showcases many of the commonly used features of TCM. After the tutorial can (and probably should be) removed or modified.

<details><summary>Starting Point</summary>

Copy the below text and save it at `TitleCardMaker/config/tv.yml`.

```yaml
libraries:
  TV:
    path: /Media/TV/

  Anime:
    path: /Media/Anime/
    card_type: anime

series:
  Mr. Robot (2015):
    library: TV
    font:
      color: "#CE3F39"
      file: /config/fonts/MR ROBOT.ttf
    seasons:
      0: "specials_0.0"
      1: "season_1.0"
      2: "season_2.0"
      3: "season_3.0"
      4: "season_4.0"
  
  "Demon Slayer: Kimetsu no Yaiba (2019)":
    library: Anime
    translation:
      language: ja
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

For the example, we'll assume you have two Plex libraries called "TV" and "Anime", and that they live under the `Media` directory. This directory comes from step 3 (rename these to fit your server).

There is a lot of detail here. All aspects are explained in greater detail [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files).

</details>

---

</details>

<details><Summary><h1>Step 7. Creating Data Files</h1></Summary>

> NOTE: If you have properly assigned your [episode data source](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#episode-data-source), you can skip this step as TCM will create data files for you. This is the case for 99.9% of users.

Data files are where episode data is stored for creating title cards. These are described in detail [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Data-Files). If you enable Sonarr, the Maker will automatically create and update these for you. 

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

<details><summary>Demon Slayer - Kimetsu no Yaiba</summary>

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

<details><Summary><h1>Step 8. Adding Source Images</h1></Summary>

If you've enabled TMDb, then the Maker will (attempt to) download the images for each episode automatically. For this example, download the following images manually:

- Download [Mr. Robot S01E02](https://www.themoviedb.org/t/p/original/rjM4hZGeTSG1ckxWa91DBUIWD5S.jpg) and save it at `source/Mr. Robot (2015)/s1e2.jpg`
- Download [Demon Slayer - Kimetsu no Yaiba S03E10](https://www.themoviedb.org/t/p/original/9vq4YJdsQ53D4CqQQumRHg6gLgg.jpg) and save it at `source/Demon Slayer - Kimetsu no Yaiba (2019)/s3e10.jpg`
- Download [The Mandalorian S01E02](https://i.ibb.co/dKNrk1d/s1e2.jpg) and save it at `source/The Mandalorian (2019)/s1e2.jpg`

---

</details>

<details><Summary><h1>Step 9. Creating and Running the Docker Container</h1></Summary>

After you've selected a tag, your installation directory, and any media directories, we're ready to create and run the container. The container created here will run immediately, and then every 12 hours starting at 10:00 PM (feel free to change these).

> NOTE: See a more detailed list of the available docker variables [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Running-the-TitleCardMaker#docker-options)

<details><summary>Linux and MacOS</summary>

From the command line, execute the following (the command has been broken into multiple lines for easier reading):

```console
docker run -dit \
--name TitleCardMaker \
-v "FULL_INSTALL_DIRECTORY/config":"/config" \
-v "FULL_INSTALL_DIRECTORY/log":"/maker/logs" \
-v "MEDIA_DIRECTORY":"/Media" \
-e TCM_MISSING="/config/missing.yml" \
-e TCM_RUNTIME="22:00" \
-e TCM_FREQUENCY="12h" \
collinheist/titlecardmaker:TAG_HERE
```

Replace `FULL_INSTALL_DIRECTORY` with the complete path from [Step 2](#step-2-choosing-a-installation-directory); `MEDIA_DIRECTORY` with the complete path from [Step 3](#step-3-identifying-your-media-directories); and `TAG_HERE` with your chosen tag (`master` or `develop`) from [Step 4](#step-4-choosing-the-right-container). If you have and are mounting more than one Media directory, follow the same structure (`-v "MEDIA_DIR":"/MediaDirName"`) as the other mounts.

> NOTE: If you wish to use a specific group and user ID (GID/UID), then those can be passed to this command as well, like `-e PGID="314" -e PUID="314"`

In my example, this command looks like:

```console
docker run -dit \
--name TitleCardMaker \
-v "/Documents/TitleCardMaker/config":"/config" \
-v "/Documents/TitleCardMaker/log":"/maker/logs" \
-v "/Documents/Media/":"/Media" \
-e TCM_MISSING="/config/missing.yml" \
-e TCM_RUNTIME="22:00" \
-e TCM_FREQUENCY="12h" \
collinheist/titlecardmaker:master
```
</details>

<details><summary>Windows</summary>

From the command line, execute the following (the command has been broken into multiple lines for easier reading):

```console
docker run -dit `
--name TitleCardMaker `
-v "FULL_INSTALL_DIRECTORY\config":"/config" `
-v "FULL_INSTALL_DIRECTORY\log":"/maker/logs" `
-v "MEDIA_DIRECTORY":"/Media" `
-e TCM_MISSING="/config/missing.yml" `
-e TCM_RUNTIME="22:00" `
-e TCM_FREQUENCY="12h" `
collinheist/titlecardmaker:TAG_HERE
```

> NOTE: The line-continuation character (\`) is optional, and is only present for easier reading. If you are using Shell instead of PowerShell, the equivalent character is `^`.

Replace `FULL_INSTALL_DIRECTORY` with the complete path from [Step 2](#step-2-choosing-a-installation-directory); `MEDIA_DIRECTORY` with the complete path from [Step 3](#step-3-identifying-your-media-directories); and `TAG_HERE` with your chosen tag (`master` or `develop`) from [Step 4](#step-4-choosing-the-right-container). If you have and are mounting more than one Media directory, follow the same structure (`-v "DIR":"DIR"`) as the other mounts.

In my example, this command looks like:

```console
docker run -dit `
--name TitleCardMaker `
-v "C:\Documents\TitleCardMaker\config":"/config" `
-v "C:\Documents\TitleCardMaker\log":"/maker/logs" `
-v "C:\Documents\Media\":"/Media" `
-e TCM_MISSING="/config/missing.yml" `
-e TCM_RUNTIME="22:00" `
-e TCM_FREQUENCY="12h" `
collinheist/titlecardmaker:master
```
</details>

---

</details>

<details><Summary><h1>Step 10. The Results</h1></Summary>

If you've enabled Sonarr, this will modify the datafiles we just created and add all the episode info from Sonarr. However, existing episode data is not overwritten in this process.

The Maker will then systematically create title cards for each show we defined in [step 7](#step-7-creating-the-series-yaml-file). These will be located under `media/TV/Mr. Robot (2015)/Season 1/Mr. Robot (2015) - S01E02.jpg`, `media/Anime/Demon Slayer - Kimetsu no Yaiba (2019)/Season 3/Demon Slayer - Kimetsu no Yaiba (2019) - S03E10.jpg`, and `media/TV/The Mandalorian (2019)/Season 1/The Mandalorian (2019) - S01E02.jpg`.

If you've enabled Sonarr, it will also create title cards for all other episodes of those series.

---

</details>

<details><Summary><h1>Step 11. Syncing with Sonarr, Plex, or Emby</h1></Summary>

The manual creation of series YAML files (the files that list which series to create title cards for), detailed in [step 6](#step-6-creating-the-series-yaml-file), can be quite tedious if you have hundreds of series you want to create cards for. To make this easier, TCM can "sync" to either Sonarr, Plex, or Emby and create a generic series YAML file for you.

If you're using Sonarr, I'd personally recommend that over Plex/Emby, as their API's are relatively slow and Sonarr's tags can be utilized to create more customized behavior. Setting up this sync behavior is detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/YAML-Sync).

---

</details>

<details><Summary><h1>Step 12. Patting Yourself on the Back</h1></Summary>

<img src="https://external-content.duckduckgo.com/iu/?u=http%3A%2F%2Fi.imgur.com%2FCncnJmJ.gif&f=1&nofb=1" height="200"/>

Feel free to reach out on [the discord](https://discord.gg/bJ3bHtw8wH) if there has been any hitches along the way, or you have any questions or suggestions! And if you feel so inclined, support the project on [GitHub](https://github.com/sponsors/CollinHeist) or [BuyMeACoffee](https://www.buymeacoffee.com/CollinHeist)!

---

</details>