# Background
The "fixer" (shorthand for the `fixer.py` file) is a command-line tool for doing manual fixes and interactions with the Maker.

# Runtime Options
This file's `-h` or `--help` (help) menu is shown below:

```console
# pipenv run python3 fixer.py --help
usage: fixer.py [-h] [-p PREFERENCE_FILE] [--card-type TYPE] [--title-card SOURCE DESTINATION]
                [--episode EPISODE_TEXT] [--season SEASON_TEXT] [--title TITLE_LINE [TITLE_LINE ...]]
                [--font FONT_FILE] [--font-size SCALE%] [--font-color #HEX] [--vertical-shift PIXELS]
                [--interline-spacing PIXELS] [--genre-card SOURCE GENRE DESTINATION]
                [--genre-card-batch SOURCE_DIRECTORY] [--sonarr-list-ids]
                [--tmdb-download-images API_KEY TITLE YEAR SEASON EPISODES DIRECTORY] [--delete-blacklist]
                [--add-translation TITLE YEAR DATAFILE LANGUAGE_CODE LABEL]

Manual fixes for the TitleCardMaker

optional arguments:
  -h, --help            show this help message and exit
  -p PREFERENCE_FILE, --preference-file PREFERENCE_FILE
                        Preference YAML file for parsing ImageMagick/Sonarr/TMDb options

Title Cards:     
  Manual TitleCardMaker interaction                      

  --card-type TYPE      Create a title card of a specific type
  --title-card SOURCE DESTINATION                                                                                       
                        Create a title card with the given source image, written to the given destination
  --blur                Blur the source image for this card
  --episode EPISODE_TEXT                                                                                                
                        The episode text for this card
  --season SEASON_TEXT  The season text for this card
  --title TITLE_LINE [TITLE_LINE ...]
                        The title text for this card
  --font FONT_FILE, --font-file FONT_FILE
                        A custom font file for this card
  --font-size SCALE%, --size SCALE%
                        A font scale (as percentage) for this card
  --font-color #HEX, --color #HEX
                        A custom font color for this card
  --vertical-shift PIXELS, --shift PIXELS
                        How many pixels to vertically shift the title text
  --interline-spacing PIXELS, --spacing PIXELS
                        How many pixels to increase the interline spacing of the title text
  --kerning SCALE%      Specify the font kerning scale (as percentage)
  --stroke-width SCALE%, --stroke SCALE%
                        Specify the font black stroke scale (as percentage)

Genre Cards:
  Manual genre card creation

  --genre-card SOURCE GENRE DESTINATION
                        Create a genre card with the given text
  --borderless          Make the specified Genre Card transparent
  --genre-card-batch SOURCE_DIRECTORY
                        Create all genre cards for images in the given directory based on their file names

Miscellaneous:
  --show-summary IMAGE_DIRECTORY LOGO
                        Create a ShowSummary for the given directory
  --delete-cards DIRECTORY [DIRECTORY ...]
                        Delete all images with the specified directory(ies)
  --delete-extension EXTENSION
                        Extension of images to delete with --delete-cards

Sonarr:
  --read-all-series FILE
                        Create a generic series YAML file for all the series in Sonarr
  --sonarr-list-ids     List all the ID's for all shows within Sonarr

TheMovieDatabase:
  Fixes for how the Maker interacts with TheMovieDatabase

  --tmdb-download-images TITLE YEAR SEASON EPISODES DIRECTORY
                        Download the best title card source image for the given episode
  --delete-blacklist    Delete the existing TMDb blacklist
  --add-translation TITLE YEAR DATAFILE LANGUAGE_CODE LABEL
                        Add title translations from TMDb to the given datafile
```

## `--preference-file`, `-p`
Specify the [preference file](https://github.com/CollinHeist/TitleCardMaker/wiki/Configuring-the-TitleCardMaker) to read for any related fix commands (notably ImageMagick).

## Manual Title Card Creation
The fixer can be used to "manually" create title cards. This section of the fixer allows for the customization of these cards.

> NOTE: A majority of the font customization arguments are explained in greater detail [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Fonts).

### `--card-type`
Specify the card type of the title card to create. This must be a [valid card type](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Card-Types#existing-card-types).

### `--title-card`
Specify the input (source) image, and destination card filename. Paths with spaces need to be surrounded in quotes (`" "`). An example of this option:

```console
--title-card "in image.jpg" "out card.jpg"
```

### `--blur`
Whether to blur the provided source image. See [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Plex-Attributes#unwatched-action) for an example/motivaton for this effect.

### `--episode`
The episode text to use for manual title card creation. Episode text with spaces need to be surrounded in quotes (`" "`). If unspecified, `EPISODE` is used. An example of this option:

```console
--episode "CHAPTER 1"
```

### `--season`
The season text to use for manual title card creation. Season text with spaces need to be surrounded in quotes (`" "`). If unspecified, _no_ season text is used. An example of this option:

```console
--season "SEASON 1"
```

### `--title`
The title text to use for manual title card creation. Titles with spaces need to be surrounded in quotes (`" "`); and if the title is multiple lines, these need to be specified with spaces. An example of this option:

```console
--title "Top Line:" "Bottom Line"
```

### `--font`, `--font-file`
The custom font file to use for manual title card creation. Paths with spaces need to be surrounded in quotes (`" "`). If unspecified, the generic font for the specified [card type](#--card-type) is used.

### `--font-size`, `--size`
The font size scalar to use for manual title card creation. This must be specified as `SCALE%` (i.e. `105%`). If unspecified, no scaling (`100%`) is used.

### `--font-color`, `--color`
The custom font color to use for manual title card creation. This must be a valid [imagemagick color](https://imagemagick.org/script/color.php). If unspecified, the default font color for the specified [card type](#--card-type) is used.

### `--vertical-shift`, `--shift`
How many pixels to vertically offset the title text for manual title card creation. A positive value moves the text up, negative down. If unspecified, a value of 0 is used.

### `--interline-spacing`, `--spacing`
How many pixels to offset the interline spacing between lines of title text for manual title card creation. A positive value adds spacing between lines, negative decreases spacing. If unspecified, a value of 0 is used.

### `--kerning`
How much to scale the kerning for letters of title text. If unspecified, no scaling (`100%`) is used.

### `--stroke-width`
How much to scale the stroke width for title text. If unspecified, no scaling (`100%`) is used.

## Genre Cards
Genre cards are images that can (currently) only be created by the fixer, and are intended as collection posters for either manual use or with Plex Meta Manager. An example of a genre card, as created by the fixer, and how they can be showcased in Plex are shown below:

<img src="https://user-images.githubusercontent.com/17693271/166091004-c8cf6afe-7cdf-4ba2-b16d-8a1c13236df8.jpg" height="400"/> <img src="https://user-images.githubusercontent.com/17693271/166091075-ddc34b0d-e267-4359-99ad-b73f210f2bc8.jpg" height="400"/>

### `--genre-card`
Specify the input (source) image, and destination genre card filenames, as well as the genre text to use. This is specified as:

```console
$ --genre-card in_image.jpg GENRE_TEXT out_card.jpg
```

### `--borderless`
Make the created genre card borderless. This removes the white border, and allows for transparent genre cards such as:

<img src="https://user-images.githubusercontent.com/17693271/166403655-224271cf-af65-41b5-9190-fd50fd347e3d.png" height="400"/>

If omitted _and_ a transparent image is provided, a transparent image will NOT be created. A white background is used instead.

> NOTE: If using to create transparent genre cards, be sure to specify an output file type that supports transparency (such as `.png` or `.gif`).

### `--genre-card-batch`
Specify the directory of images to 'batch' create multiple genre cards at once. All image files (ending in `jpg`, `jpeg`, `png`, `tiff`, or `gif`) under the given directory are used. For each image, the filename is interpreted as the genre text.

For example, with the given directory:

```
genre_cards
├── Action.jpg
├── Adventure.gif
└── News.png
```

Using the following command:

```console
$ --genre-card-batch ./genre_cards/
```

Will create three genre cards with text `ACTION`, `ADVENTURE`, and `NEWS` as text. These cards have `-GenreCard` added to their filenames (i.e. `Action-GenreCard.jpg`).

### `--font-size`, `--size`
The font size scalar to use for genre text. This must be specified as `SCALE%` (i.e. `105%`). If unspecified, no scaling (`100%`) is used.

## Miscellaneous Arguments
### `--show-summary`
Create a [ShowSummary](https://github.com/CollinHeist/TitleCardMaker/wiki/Archive-Attributes#summary-options) for an arbitrary directory. The first argument is the directory to make a summary of. The Maker will search recursively for images, so they can be in any sub-directories. The second argument is the logo file to use at the top of the summary.

An example of using this argument is below:

```console
# pipenv run python fixer.py --show-summary ./some_directory/ logo_file.png
```

### `--delete-cards`
Delete all cards (images) within any specified directories. This argument takes any number of directories, and will ask for confirmation before any cards are deleted. Files are looked for recursively, so any images in any sub-folders of the specified directories will be identified.

An example of using this argument to delete all images in multiple folders is shown below:

```console
# pipenv run python fixer.py --delete-cards ./images/folder_1/ ./images/folder_2/ "./images/folder with spaces/"
```

> NOTE: This argument is used in conjunction with `--delete-extension` argument.

### `--delete-extension`
Extension of image files to delete with `--delete-cards`. If unspecified, `.jpg` is used.

## Sonarr Functionality
### `--sonarr-list-ids`
Prints an output of all ID's and associated series used by [Sonarr](https://github.com/CollinHeist/TitleCardMaker/wiki/Sonarr-Attributes). If this looks like nonsense, then you can safely ignore this.

An example printout of this is:

```console
$ pipenv run python fixer.py --sonarr-list-ids
2 : Attack on Titan                                                                                                     
    Shingeki no Kyojin                                                                                                  
    Shingeki no Kyojin S2                                                                                               
    Shingeki no Kyojin Season 2                                                                                         
    Shingeki no Kyojin S3                                                                                               
    Shingeki no Kyojin Season 3                                                                                         
    Attack on Titan S3                                                                                                  
    Shingeki no Kyojin S4                                                                                               
    Shingeki no Kyojin: The Final Season                                                                                
    Attack on Titan - S4                                                                                                
    Attack on Titan S2                                                                                                  
    Attack on Titan: The Final Season                                                                                   
    Shingeki no Kyojin (The Final Season Part 2)                                                                        
    Ataque a los Titanes                                                                                                
    L'attacco dei giganti                                   
3 : Beastars                                                                                                            
    Beastars 2                                                                                                          
    Beastars S2
...
702 : Don't Trust the B---- in Apartment 23
      Dont Trust the Bitch in Apartment 23
703 : Ghosts (US)
      Ghosts 2021
      Ghosts (2021)
...
```

> NOTE: Notice how some series ID's (all in this example) have more than one listed name. This is because Sonarr stores a main _title_, as well as a series of _alternate titles_ for identifying a given series. These all share the same ID.

### `--read-all-series`
Read all series from [Sonarr](https://github.com/CollinHeist/TitleCardMaker/wiki/Sonarr-Attributes) and generate a _very_ basic [series YAML file](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files) that contains each entry. For example:

```console
# pipenv run python fixer.py --read-all-series output_file.yml
```

Will write to `output_file.yml` in the local directory a file that looks like: 

```yaml
libraries:
  Anime:
    path: /volume1/Media/Anime
  TV Shows:
    path: /volume1/Media/TV Shows
series:
  30 Rock:
    library: TV Shows
    media_directory: /volume1/Media/TV Shows/30 Rock (2006)
    year: 2006
  '86: Eighty Six':
    library: Anime
    media_directory: /volume1/Media/Anime/86 - Eighty Six (2021)
    year: 2021
  # etc..
```

It is _highly_ recommended that you edit this file before using it in the Maker, as the specified filepaths and library names are likely incorrect.

## TMDb Functionality
### `--tmdb-download-images`
Download the source images for the given season of the given series into the specified directory. For example:

```console
# pipenv run python fixer.py --tmdb-download-images "Breaking Bad" 2008 1 11 ./breaking_bad/
```

Would download images source images for Season 1 of Breaking Bad into `./breaking_bad/`; named like `s1e1.jpg`, `s1e2.jpg`, etc.

### `--delete-blacklist`
Delete the current blacklist used by the Maker. This can be useful if a set of requests was blacklisted a while ago, but you'd like to check if those requests would still fail - i.e. if there was no source image for some title cards, but perhaps they've since been uploaded.

This is _rarely_ necessary for 99% of users. The specifics of blacklisting are detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes#retry-count).

### `--add-translation`
Manually add the TMDb translations to the given datafile. This is identical to adding the given translation code/key to the series' YAML entry, as detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#title-translation-language).