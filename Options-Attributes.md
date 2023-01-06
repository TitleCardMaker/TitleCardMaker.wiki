# Background
This is the only required YAML section of your [global preferences file](https://github.com/CollinHeist/TitleCardMaker/wiki/Configuring-the-TitleCardMaker) (`preferences.yml`) for setting up the TitleCardMaker, and lists the primary source directory to use, any number of series YAML files to create cards for, as well as some optional global values that apply to all created cards.

# Complete Example
```yaml
# preferences.yml
options:
  source: /source/
  series:
  - /series/tv_4k.yml
  - /series/tv.yml
  - /series/anime.yml
  execution_mode: serial
  card_type: standard
  card_extension: jpg
  episode_data_source: sonarr
  image_source_priority: tmdb, plex
  filename_format: "{full_name} - S{season:02}E{episode:02} - {title}"
  card_extension: jpg
  validate_fonts: true
  season_folder_format: "Season {season:02}"
  sync_specials: false
  language_codes:
  - es
  - fr

archive:     # Archive options ...
plex:        # Plex options ...
sonarr:      # Sonarr options ...
tautulli:    # Tautulli options ...
tmdb:        # TMDb options ...
imagemagick: # Imagemagick options ...

```

# Attributes
| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Source Directory](#source-directory) | `source` | Any valid directory | - | :heavy_check_mark: |
| [Series YAML Files](#series-yaml-files) | `series` | Any YAML file, or a list of YAML file(s) | - | :heavy_check_mark: |
| [Execution Mode](#execution-mode) | `execution_mode` | Either `batch` or `serial` | `serial` | ❌ |
| [Card Type](#card-type) | `card_type` | Any **known** TitleCard identifier - see [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Card-Types) | `standard` | ❌ |
| [Episode Data Source](#episode-data-source) | `episode_data_source` | Either `sonarr`, `plex`, or `tmdb` | `sonarr` | ❌ |
| [Image Source Priority](#image-source-priority) | `image_source_priority` | Any order/combination of `tmdb` and `plex` | `tmdb, plex` | ❌ |
| [Card Filename Format](#card-filename-format) | `filename_format` | A valid Python [formatting string](https://www.freecodecamp.org/news/python-f-strings-tutorial-how-to-use-f-strings-for-string-formatting/) | `{full_name} - S{season:02}E{episode:02}` | ❌ |
| [Card Extension](#card-extension) | `card_extension` | One of `jpg`, `jpeg`, `png`, `tiff`, or `gif` | `jpg` | ❌ |
| [Font Validation](#font-validation) | `validate_fonts` | Boolean (`true` or `false`) | `true` | ❌ |
| [Season Folder Format](#season-folder-format) | `season_folder_format` | A valid format string | `Season {season}` | ❌ |
| [Sync Specials](#special-syncing) | `sync_specials` | Boolean (`true` or `false`) | `true` | ❌ |
| [Language Codes](#language-codes) | `language_codes` | A list of any language codes | - | ❌ |

<details><summary><h2>Source Directory</h2></summary>

The default location for all source data and images will be searched for and stored by the Maker.

<details><summary><b>Example</b></summary>

The following example specifies the top-level source folder of /user/source/. For the series `Mr. Robot (2015)`, that means the source images and files will be created at `/user/source/Mr. Robot (2015)/`.

```yaml
options:
  source: /user/source/
```

</details>

---

</details>

<details><summary><h2>Series YAML Files</h2></summary>

Separate YAML files that specify for which series to create title cards for, as well as outline specifically how those cards are to be created. This can be a single file, or a list of files which will be parsed in the listed order.

The exact structure and contents of this file is outlined [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files).

<details><summary><b>Example</b></summary>

The following example lists a single YAML file located at `/yaml/all_tv.yml` for which cards will be created for:

```yaml
options:
  series: /yaml/all_tv.yml
```

While this example defines two files, `/yaml/tv.yml` and `/yaml/anime.yml` to create cards for.
```yaml
options:
  series:
  - /yaml/tv.yml
  - /yaml/anime.yml
  - ...
```

</details>

---

</details>

<details><summary><h2>Execution Mode</h2></summary>

How TitleCardMaker executes its core/main "loop" - must be either `serial` or `batch`.

`serial` mode processes each show one-at-a-time - meaning that TCM will read the first show in your series YAML files, look for episodes, create cards, and update Plex (among other things), then repeat for the 2nd show, 3rd, etc. While `batch` mode does each step for __all shows__ in order. Although the two modes take (practically) the same amount of time, the default execution mode is `serial` as this gives immediate results for first-time users because cards are created and loaded into Plex right away.

</details>

<details><summary><h2>Card Type</h2></summary>

The default card type/style to use for title card creation. The default value of `standard` uses the `StandardTitleCard` class, defined [here](https://github.com/CollinHeist/TitleCardMaker/wiki/StandardTitleCard).

This can be overwritten on a per-series or library basis; see [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#card-type).

<details><summary><b>Example</b></summary>

The following example sets the global default card type to the [RomanNumeralTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/RomanNumeralTitleCard):

```yaml
options:
  card_type: roman
```

</details>

---

</details>

<details><summary><h2>Episode Data Source</h2></summary>

The default source to pull episode data from. In this context, episode data refers to episode titles/numbers for a given series. The default value is `sonarr`.

If `sonarr` is specified, Sonarr must be [globally enabled](https://github.com/CollinHeist/TitleCardMaker/wiki/Sonarr-Attributes), and the series must be present in Sonarr (not necessarily downloaded, just added to Sonarr). If `plex` is specified, Plex must be [globally enabled](https://github.com/CollinHeist/TitleCardMaker/wiki/Plex-Attributes), and only episodes that exist for that series in Plex will be pulled. If `tmdb` is specified, TMDb must be [globally enabled](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes).

This can be overwritten on a per-series basis, see [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#episode-data-source).

<details><summary><b>Example</b></summary>

The following example sets the global default episode data source to `plex`, effectively only creating cards for episodes that you "own".

```yaml
options:
  episode_data_source: plex
```

</details>

---

</details>

<details><summary><h2>Image Source Priority</h2></summary>

The Maker will attempt to automatically gather source images (the images used in the title cards) from a variety of sources. This option can be used to specify which sources to look for images from, as well as their relative priority.

Currently there are only two "interfaces" for source images, `tmdb`, and `plex` - these can be combined in the following configurations:

| `image_source_priority` | Description |
| :---: | :---: |
| `plex` | Only get sources images from Plex |
| `tmdb` | Only get source images from TMDb |
| `plex, tmdb` | Get source images from Plex first, then TMDb |
| `tmdb, plex` | Get source images from TMDb first, then Plex<sup>1</sup> |

> <sup>1</sup> Plex will only be queried for source images _after_ that episode has been "permanently blacklisted" - i.e. has failed more than the [specified retry count](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes#retry-count). 

For obvious reasons, `tmdb` is only a valid image source if TMDb is [globally enabled](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes), and `plex` is only valid if Plex is [globally enabled](https://github.com/CollinHeist/TitleCardMaker/wiki/Plex-Attributes).

If `plex` is specified as an image source, the currently selected episode thumbnail will be pulled.

<details><summary><b>Example</b></summary>

The following example will source images from Plex, and for any episodes either not present in Plex, or that doesn't have a thumbnail, TMDb will be queried instead.

```yaml
options:
  image_source_priority: plex, tmdb
```

</details>

---

</details>

<details><summary><h2>Card Filename Format</h2></summary>

The format for how to name the files of title cards. The default value of `{full_name} - S{season:02}E{episode:02}` results in cards titled as `ShowName (Year) - SxxEyy`, which is the recommended Plex naming convention for media. If you'd like to modify the names of these cards to match your specific media naming conventions, then the following format options are available:

> The example values will be using Mr. Robot Season 4 Episode 1 (absolute episode 33), titled "401 Unauthorized"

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

<details><summary><b>Example</b></summary>

The following example will name cards in the "recommended" way, but include their episode title:

```yaml
options:
  filename_format: "{full_name} - S{season:02}E{episode:02} - {title}"
```

For the above example, producing a file like `Mr. Robot (2015) - S04E01 - 401 Unauthorized.jpg`.

</details>

---

</details>

<details><summary><h2>Card Extension</h2></summary>

The image extension to use for all cards created by the TitleCardMaker. I have never tested anything except `jpg`, `jpeg`, and `png`, but theoretically Plex can take any image format when loading these.

There is no real reason, beyond minor performance differences and filesize, to select one extension over another.

<details><summary><b>Example</b></summary>

The following example sets the global image extension for all title cards to `.png` (which, due to it's uncompressed nature, will slow down card creation):

```yaml
options:
  card_extension: png
```

</details>

---

</details>

<details><summary><h2>Font Validation</h2></summary>

Whether to globally validate all characters for a font (both custom and generic) before creating a title card. This is enabled by default, but can be [overwritten](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#validation) for each series.

This is described in greater detail [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Fonts#font-validation).

<details><summary><b>Example</b></summary>

The following example globally disables font validation, but it can still be enabled for each series individually.

```yaml
options:
  validate_fonts: false
```

</details>

---

</details>

<details><summary><h2>Season Folder Format</h2></summary>

Format to use for season folders - this does _not_ apply to the Specials (0th) folders, which is always `Specials` (unless hidden). This option can be used to disable season folder altogether if a blank format (e.g. `""`) is given, or can be used to zero-pad the season numbers. 

This option also allows for non-English season folder names like `Temporada` or `Saison`.

The below table shows how to use this option for some of the most common folder name conventions:

| `season_folder_format` | Season Number | Folder Name |
| :---: | :---: | :--- |
| `""`<sup>1</sup> | 0 | ` ` |
| `""`<sup>1</sup> | 1 | ` ` |
| `""`<sup>1</sup> | 10 | ` ` |
| `Season {season}` | 0 | `Specials` |
| `Season {season}` | 1 | `Season 1` |
| `Season {season}` | 10 | `Season 10` |
| `Season {season:02}` | 0 | `Specials` |
| `Season {season:02}` | 1 | `Season 01` |
| `Season {season:02}` | 10 | `Season 10` |
| `Temporada {season:03}` | 0 | `Specials` |
| `Temporada {season:03}` | 1 | `Temporada 001` |
| `Temporada {season:03}` | 2 | `Temporada 010` |

> <sup>1</sup> If enabled then all cards will be created directly under their main media/archive folder. This can be useful for integrating the Maker with Emby/Jellyfin.

<details><summary><b>Example</b></summary>

The following example creates Spanish-titled folders with zero-padded digits, producing folders like `Temporada 01`, `Temporada 02`, etc.

```yaml
options:
  season_folder_format: "Temporada {season:02}"
```

</details>

---

</details>

<details><summary><h2>Special Syncing</h2></summary>

Whether to sync specials (episodes from season 0) when getting new episodes from the specified [episode data source](#episode-data-source). This is enabled by default (meaning specials will be skipped).

It is often difficult to find high quality images for special episodes, so these can be skipped altogether by enabling this setting. This can be [overwritten](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#special-syncing) for each series.

<details><summary><b>Example</b></summary>

The following example globally enables special syncing for all series episodes gathered from Sonarr.

```yaml
options:
  episode_data_source: sonarr
  sync_specials: true
```

</details>

---

</details>

<details><summary><h2>Language Codes</h2></summary>

TCM can translate spelled versions of an episode's season and episode numbers for custom [episode text format](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#episode-text-format) and [season titles](https://github.com/CollinHeist/TitleCardMaker/wiki/Season-Specification) - for example `tres` instead of `three`. If any non-English translations are desired, then the language code of the translation must be added to this option. This is done so that TCM doesn't waste time translating every number for every language when 99.9% of users won't use them.

There are some limitations on the supported language codes - i.e. not all languages support ordinal and cardinal versions - but each supported language code is listed below. Any number of languages can be listed.

<details><summary>All Supported Language Codes</summary>

- cz
- en
- en_IN
- fr
- fr_CH
- fr_BE
- fr_DZ
- de
- fi
- es
- es_CO
- es_NI
- es_VE
- id
- ja
- kn
- ko
- kz
- lt
- lv
- pl
- ro
- ru
- sl
- sr
- sv
- no
- dk
- pt
- pt_BR
- he
- it
- vi
- th
- tr
- nl
- uk
- te
- hu

</details>

<details><summary><b>Example</b></summary>

The following example makes the Spanish (`es`) and Japanese (`ja`) translations of each episode's ordinal and cardinal season, episode, and absolute number available.

```yaml
options:
  # other options
  language_codes:
  - es
  - ja
```

These could be used in a [series YAML file](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#episode-text-format) like so:

```yaml
series:
  Mr. Robot (2015):
    episode_text_format: "{episode_number_ordinal_es} Épisodio"
    # OR
    episode_text_format: "{episode_number_ordinal_ja}"
```

Which would produce text like `Cuarto Épisodio` or `四番目` - translated versions of "fourth episode".

</details>

---

</details>