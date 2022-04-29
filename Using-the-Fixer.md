# Background
The "fixer" (shorthand for the `fixer.py` file) is a command-line tool for doing manual fixes and interactions with the Maker.

# Runtime Options
This file's `-h` or `--help` (help) menu is shown below:

```console
# pipenv run # python3 fixer.py --help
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
  --episode EPISODE_TEXT
                        Specify this card's episode text
  --season SEASON_TEXT  Specify this card's season text
  --title TITLE_LINE [TITLE_LINE ...]
                        Specify this card's title text
  --font FONT_FILE, --font-file FONT_FILE
                        Specify this card's custom font
  --font-size SCALE%, --size SCALE%
                        Specify a custom font scale (as percentage)
  --font-color #HEX, --color #HEX
                        Specify a custom font color to use for this card
  --vertical-shift PIXELS, --shift PIXELS
                        How many pixels to vertically shift the title text
  --interline-spacing PIXELS, --spacing PIXELS
                        How many pixels to increase the interline spacing of for title text

Genre Cards:
  Manual genre card creation

  --genre-card SOURCE GENRE DESTINATION
                        Create a genre card with the given text
  --genre-card-batch SOURCE_DIRECTORY
                        Create all genre cards for images in the given directory based on their file names

Sonarr:
  --sonarr-list-ids     Whether to list all the ID's for all shows within Sonarr

TheMovieDatabase:
  Fixes for how the Maker interacts with TheMovieDatabase

  --tmdb-download-images API_KEY TITLE YEAR SEASON EPISODES DIRECTORY
                        Download the best title card source image for the given episode
  --delete-blacklist    Whether to delete the existing TMDb blacklist
  --add-translation TITLE YEAR DATAFILE LANGUAGE_CODE LABEL
                        Add title translations from TMDb to the given datafile
```

## Manual Title Card Creation
The fixer can be used to "manually" create title cards. This section of the fixer allows for the customization of these cards.

### `--card-type`
Specify the card type of the title card to create. This must be a [valid card type](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Card-Types#existing-card-types).

### `--title-card`
Specify the input (source) image, and destination card filename. If either filename has spaces, it needs to be surrounded in quotes (`" "`). An example of this option:

```console
--title-card "in image.jpg" "out card.jpg"
```

### `--episode`
The episode text to use for manual title card creation. If the episode text has spaces, it needs to be surrounded in quotes (`" "`). If unspecified, `EPISODE` is used. An example of this option:

```console
--episode "CHAPTER 1"
```

### `--season`
The season text to use for manual title card creation. If the season text has spaces, it needs to be surrounded in quotes (`" "`). If unspecified, _no_ season text is used. An example of this option:

```console
--season "SEASON 1"
```

### `--title`
The title text to use for manual title card creation. If the title has spaces, it needs to be surrounded in quotes (`" "`); and if the title is multiple lines, these need to be specified with spaces. An example of this option:

```console
--title "Top Line:" "Bottom Line"
```

### `--font`, `--font-file`
The custom font file to use for manual title card creation. Paths with spaces need to be surrounded in quotes (`" "`). If unspecified, the generic font for the specified [card type](#--card-type) is used.