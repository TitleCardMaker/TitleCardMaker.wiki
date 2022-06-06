# Background
This is the only required YAML section for setting up the TitleCardMaker, and lists the primary source directory to use, any number of series YAML files to create cards for, as well as some optional global values that apply to all created cards.

# Complete Example
```yaml
options:
  source: /source/
  series:
  - /series/tv_4k.yml
  - /series/tv.yml
  - /series/anime.yml
  card_type: standard
  card_extension: jpg
  source_priority: tmdb, plex
  filename_format: "{full_name} - S{season:02}E{episode:02} - {title}"
  card_extension: jpg
  validate_fonts: true
  zero_pad_seasons: false
  hide_season_folders: false
```

# Attributes
| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Source Directory](#source-directory) | `source` | Any valid directory | - | :heavy_check_mark: |
| [Series YAML Files](#series-yaml-files) | `series` | Any YAML file, or a list of YAML file(s) | - | ❌ |
| [Card Type](#card-type) | `card_type` | Any **known** TitleCard identifier - see [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Card-Types) | `standard` | ❌ |
| [Source Priority](#source-priority) | `source_priority` | Any order/combination of `tmdb` and `plex` | `tmdb, plex` | ❌ |
| [Card Filename Format](#card-filename-format) | `filename_format` | A valid Python [formatting string](https://www.freecodecamp.org/news/python-f-strings-tutorial-how-to-use-f-strings-for-string-formatting/) | `{full_name} - S{season:02}E{episode:02}` | ❌ |
| [Card Extension](#card-extension) | `card_extension` | One of `jpg`, `jpeg`, `png`, `tiff`, or `gif` | `jpg` | ❌ |
| [Font Validation](#font-validation) | `validate_fonts` | Boolean (`true` or `false`) | `true` | ❌ |
| [Zero Pad Season Folders](#zero-pad-season-folders) | `zero_pad_seasons` | Boolean (`true` or `false`) | `false` | ❌ |
| [Hide Season Folders](#hide-season-folders) | `hide_season_folders` | Boolean (`true` or `false`) | `false` | ❌ |

## Source Directory
The source directory specified is the default location for which all source data and images will be searched for and stored by the Maker. For example, if specified as:

```yaml
options:
  source: /user/source/
```

And I have listed specified the creation of cards for "Mr. Robot" (2015), the Maker will use the directory `/user/source/Mr. Robot (2015)/` for datafiles and images regarding this series.

## Series YAML Files
Separate YAML files are used to specify for which series to create title cards for, as well as outline specifically how those cards are to be created. This can be file, or a list of files which will be parsed in the listed order - i.e. either of the below examples are valid:

```yaml
options:
  series: /yaml/all_tv.yml
  ### OR 
  series:
  - /yaml/tv_4k.yml
  - /yaml/anime.yml
  - ...
```

The exact structure and contents of this file are outlined [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files).

## Card Type
The default card type/style to use for title card creation. The default value of `standard` uses the `StandardTitleCard` class, which is based off Reddit user [/u/UniversalPolymath](https://www.reddit.com/user/UniversalPolymath)'s style of title card - an example of which is:

<img src="https://preview.redd.it/7ieu5h0fwvs71.jpg?width=3200&format=pjpg&auto=webp&s=8d82de7562cc258f649a3ff726f21971df902fb9" width="600">

While the general formatting remains the same, this card style supports customizing many aspects of each card, including the font, color, and size of the episode title, as well as the season name and episode text. For example, this same 'type' of card can also produce:

<img src="https://preview.redd.it/a6e04h0fwvs71.jpg?width=3200&format=pjpg&auto=webp&s=9015ced06ac3a97b45b8fe1f807ce7b2721c9e44" width="600">

However, the Maker is designed to permit the creation of __any style of card__. To showcase this, I have also implemented Reddit user [/u/Olivier_286](https://www.reddit.com/user/Olivier_286)'s Star Wars style cards, seen below.

<img src="https://i.ibb.co/cTwGGyn/The-Mandalorian-2019-S01-E03.jpg" width="600">

The specifics of creating new types of cards and adding them to the Maker are detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Card-Types).

## Source Priority
The Maker will attempt to automatically gather source images (the images used in the title cards) from a variety of sources. This option can be used to specify which sources to look for images from, as well as the relative priority of them. 

Currently there are only two "interfaces" for source images, `tmdb`, and `plex` - these can be combined in the following configurations:

| `source_priority` | Description |
| :---: | :---: |
| `plex` | Only get sources images from Plex |
| `tmdb` | Only get source images from TMDb |
| `plex, tmdb` | Get source images from Plex first, then TMDb |
| `tmdb, plex` | Get source images from TMDb first, then Plex<sup>1</sup> |

> <sup>1</sup> Plex will only be queried for source images _after_ that episode has been "permanently blacklisted" - i.e. has failed more than the [specified retry count](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes#retry-count). 

## Card Filename Format
The format for naming title cards. The default value of `{full_name} - S{season:02}E{episode:02}` results in cards titled as `ShowName (Year) - SxxEyy`, which is the recommended Plex naming convention for media. If you'd like to modify the names of these cards to match your specific media naming conventions, then the following format options are available:

> The example values will be using Mr. Robot Season 4 Episode 1, titled "401 Unauthorized"

| Option | Description | Example Value | Notes |
| :---: | :---: | :---: | :--- |
| `{name}` | The series name | `Mr. Robot` | - | 
| `{full_name}` | The series name and year (in parenthesis) | `Mr. Robot (2015)` | - |
| `{year}` | The series year | `2015` | Can be zero-padded (but why?) |
| `{season}` | The episode's season number | `4` | Can be zero-padded like so `{season:02}` |
| `{episode}` | The episode's episode number | `1` | Can be zero-padded like so `{episode:02}` |
| `{title}` | The episode's title<sup>1</sup> | `401 Unauthorized` | - |
| `{abs_number}` | The episode's absolute episode number<sup>2</sup> | `33` | Can be zero-padded like so `{abs_number:02}` |

> <sup>1</sup>The episode title is modified so that any _bad_ characters (like `:`, `/`, `\`, etc.) are removed/replaced.

> <sup>2</sup>If an episode does _not_ have an absolute ordering, then `0` is used instead.

## Card Extension
The image extension to use for all cards created by the TitleCardMaker. I have never tested anything except `jpg`, `jpeg`, and `png`, but theoretically Plex can take any image format when loading these.

There is no real reason, beyond minor performance differences and filesize, to select one extension over another.

## Font Validation
Whether to globally validate all characters for a font (both custom and generic) before creating a title card. This is enabled by default, but can be [overwritten](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#validation) for each series.

This is described in greater detail [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Fonts#font-validation).

## Zero Pad Season Folders
Whether to zero-pad the season folders when creating title cards. This is disabled by default. 

The below table shows how season folders will be created depending on if this option is enabled or not.

| Season Number | Not Zero-Padded | Zero-Padded |
| :---: | :---: | :---: |
| 0 | `Specials` | `Specials` |
| 1 | `Season 1` | `Season 01` |
| 2 | `Season 2` | `Season 02` |
| ... | ... | ... |
| 10 | `Season 10` | `Season 10` |

## Hide Season Folders
Whether to omit season sub-folders when creating title cards. This setting applies to the archive folder structure as well. This is disabled by default.

If enabled (i.e. `hide_season_folders: true`), then all cards will be created directly under their main media/archive folder.

> NOTE: This option overrides whether or not seasons are [zero-padded](#zero-pad-season-folders).