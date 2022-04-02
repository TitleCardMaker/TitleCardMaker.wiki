# Background
These YAML files are used to indicate to the Maker which series (interchangeably referred to as shows) to create title cards for. They describe card characteristics (type, fonts, season titles, etc.), as well as details of whether that show should sync to individual interfaces.

# Complete Example
In this example, there is an instance of Plex with (at least) one library called `TV` located under the `/mnt/user/Media/TV Shows/` directory. The Maker will automatically create cards for the "Mr. Robot" series.

```yaml
libraries:
  TV:
    path: /Media/TV Shows/
    card_type: standard

series:
  Mr Robot:
    year: 2015
    name: Mr. Robot
    library: TV
    card_type: standard
    episode_text_format: "EPISODE {episode_number}"
    archive: false
    sonarr_sync: false
    tmdb_sync: true
    media_directory: /Media_2/TV Shows/Mr. Robot/
    source_directory: /TitleCardMaker/source/MrRobot/
    font:
      validate: false
      color: "#CE3F39"
      size: 95%
      file: /TitleCardMaker/fonts/MR ROBOT.ttf
      case: upper
      replacements:
        é: e
      vertical_shift: 10
      interline_spacing: 5
    translation:
      language: fr
      key: french_title
    seasons:
      hide: false
      0: "specials_0.0"
      1: "season_1.0"
      2: "season_2.0"
      3: "season_3.0"
      4: "season_4.0"
    episode_ranges:      # This is redundant to season map
      1-10: season_1.0   # Just for example purposes
      11-22: season_2.0
      23-32: season_3.0
      33-45: season_4.0
```

# Attributes
## Libraries
This section of the series YAML file is used to define media libraries where title cards should be created and stored. This section can be entirely omitted if cards are only going to be archived, and can contain any number of libraries.

| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Library Name](#library-name) | `{library}` | Any string | - | ❌ |
| [Library Path](#library-path) | `{library}`, `path` | Any valid directory | - | :heavy_check_mark: <sup>1</sup> |
| [Library Card Type](#library-card-type) | `{library}`, `card_type` | Any valid [card type](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Card-Types#existing-card-types) | - | ❌ |

> <sup>1</sup> This attribute is required for all listed libraries

### Library Name
This library name is used to map the `library` key within a given series to the media directory for the created cards. This name is also used to find series within the given library within Plex to refresh the metadata of. In the above example, the cards will be created within the `/Media/TV Shows/Mr. Robot (2015)/` directory, and the metadata of "Mr. Robot" within the Plex "TV" library will be refreshed if any new cards are created.

### Library Path
Required for each listed library, this path indicates the top-level media directory for cards created under this library. All series will be created below this card as the format `/{library}/{series name} ({year})/`.

### Library Card Type
The default [card type](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Card-Types#existing-card-types) to use for all series under this library.

## Series
Each series listed under the `series` key defines a new set of title cards to create, and has the below sub-attributes:

| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Series Year](#series-year) | `year` | Any 4-digit integer | - | :heavy_check_mark: |
| [Series Name](#series-name) | `name` | Any string | - | ❌ |
| [Library](#library) | `library` | Any listed [library](#library-name) | - | ❌ |
| [Card Type](#card-type) | `card_type` | Any valid [card type](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Card-Types#existing-card-types) | `standard`, this series' library card type | ❌ |
| [Episode Text Format](#episode-text-format) | `episode_text_format` | Python format string | This series' card type's `EPISODE_TEXT_FORMAT`<sup>1</sup> | ❌ |
| [Archive Enable](#archive) | `archive` | Boolean (`true` or `false`) | `true` | ❌ |
| [Sonarr Syncing](#sonarr-sync) | `sonarr_sync` | Boolean (`true` or `false`) | `true` | ❌ |
| [TMDb Syncing](#tmdb-sync) | `tmdb_sync` |  Boolean (`true` or `false`) | `true` | ❌ |
| [Media Directory](#media) | `media_directory` | Any valid path | [Library](#library) path | ❌ |
| [Source Directory](#source) | `source` | Any valid path | Top-level [source directory](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#source-directory) | ❌ |
| [Font Validation](#validation) | `font`, `validate` | Boolean (`true` or `false`) | Top-level [font validation](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#font-validation) | ❌ |
| [Font Color](#color) | `font`, `color` | A valid [ImageMagick color](https://imagemagick.org/script/color.php) | This series' card type's `TITLE_COLOR` |  ❌ |
| [Font Size](#size) | `font`, `size` | A font scalar, formatted as `value%` | `100%` | ❌ |
| [Font File](#file) | `font`, `file` | A font file | This series' card type's `TITLE_FONT` | ❌ |
| [Font Case](#case) | `font`, `case` | Either `upper`, `lower`, or `title` | This series' card type's `DEFAULT_FONT_CASE` | ❌ |
| [Font Replacements](#character-replacements) | `font`, `replacements` | A mapping of character(s) to text | This series' card type's `FONT_REPLACEMENTS` | ❌ |
| [Font Vertical Shift](#vertical-shift) | `font`, `vertical_shift` | Vertical offset of title text | 0 | ❌ |
| [Font Interline Spacing](#interline-spacing) | `font`, `interline_spacing` | Interline spacing offset of title text | 0 | ❌ |
| [Season Hiding](#season-hiding) | `season`, `hide` | Boolean (`true` or `false`) | `false` | ❌ |
| [Season Titles](#season-titles) | `season`, `{integer}` | A mapping of season numbers to text | Default season titles<sup>2</sup> | ❌ |
| [Title Translation Language](#title-translation-language) | `translation`, `language` | An [ISO-639-1 language code](https://www.iso.org/iso-639-language-codes.html) | - | ❌ |
| [Title Translation Key](#title-translation-key) | `translation`, `key` | Any string | - | ❌ |
| [Episode Ranges](#episode-ranges) | `episode_ranges`, `{start}-{end}` | A mapping or episode number ranges to season titles | - | ❌ |

> <sup>1</sup> For all currently implemented card types, this is `'EPISODE {episode_number}'`

> <sup>2</sup> This is `0` -> `Specials`, `1` -> `Season 1`, `2` -> `Season 2`, etc.

### Series Year
This required attribute is the first air-date year of the series. 

### Series Name
This optional attribute can be used to override a series' name. Really only necessary if there are two series of the same name as YAML does not permit duplicate attributes.

### Library
In order to automatically create title cards for a library within Plex, this attribute must be specified and match a [library name](#library-name). If unspecified, cards will only be created within an archive.

### Card Type
This optional attribute specified what type of card to create for the given series. _Must_ be a known [custom card type](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Card-Types#existing-card-types). 

### Episode Text Format
Format string for how to format all episode text for this series. The following format options are available:

| Option | Description |
| :---: | :---: |
| `{season_number}` | Season number of the formatted episode |
| `{episode_number}` | Episode number of the formatted episode |
| `{abs_number}` | Absolute episode number of the formatted episode |

For example, the format string of `EPISODE {episode_number} ({episode_number})` would produce `EPISODE 1 (10)` for an episode

### Archive
Whether to archive this series. Requires a [globally enabled](https://github.com/CollinHeist/TitleCardMaker/wiki/Archive-Attributes) archive.

### Sonarr Sync
Whether to sync this series with Sonarr. Requires a [globally enabled](https://github.com/CollinHeist/TitleCardMaker/wiki/Sonarr-Attributes) instance of Sonarr.

Disabling this prevents new episodes being added automatically.

### TMDb Sync
Whether to sync this series with TMDb. Requires a [globally enabled](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes) instance of TMDb. 

Disabling this prevents the Maker from automatically downloading source images.

### Media
Optional attribute to override the [media directory](#library-path) for a given series. Can be specified if your library series aren't formatted as `title (year)`.

### Source
Optional attribute to override the [source directory](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#source-directory) for a given series. This is specified to this series (as opposed to the global source directory, which is applied to all series).

### Font Customization
Any combination of font customizations _may_ be given for each series, but depending on the specified card type, not all customizations will necessarily by utilized. For example, if the series card type is `star wars` no custom font characteristics will be utilized.
#### Validation
Whether to validate that this font has all the necessary characters to create a title card for this series.

#### Color
Custom font color.

#### Size
How to scale the font size. Must be given as a percentage, with no change (the default value) being `100%`.

#### File
Font file to use. 

#### Case
What case function to apply to the _episode title text_. Below are examples of each supported case:

> In the following examples, an episode title of "example of an episode title" is used

| Value | Description | Example |
| :---: | :---: | :--- |
| `upper` | Uppercase | `EXAMPLE OF AN EPISODE TITLE` |
| `lower` | Lowercase | `example of an episode title` |
| `title` | Titlecase | `Example of an Episode Title` |

#### Character Replacements
Not all fonts are created equal, and in the wide-range of episode titles that exist, there are some characters that are not supported by a given font. If left un-replaced, passing an unsupported character to the Maker will result in a blank space (` `), which is not always desirable.

This attribute can be used to specify any number of characters to replace in the series' episode titles. For example, if a given font does not have the characters of `é`, `ü`, or `…`, a reasonable replacement could be:

```yaml
font:
  replacements:
    é: e
    ü: u
    …: ...
```

All characters _being replaced_ need to be singular, but they can be replaced with anything (see `…` in the above example).

#### Vertical Shift
How many pixels to vertically offset the title text by. A positive value moves the text up, negative down.

> See use and motivation for this below.

#### Interline Spacing
How many pixels to offset the interline spacing between lines of title text. A positive value adds spacing between lines, negative decreases spacing.

This shouldn't be necessary if using a card's default font. However, some fonts are poorly formatted and have text that extends below their bounding box. For example, the South Park font is poorly formatted - see:

![out](https://user-images.githubusercontent.com/17693271/159151608-45934f12-fb17-4984-8ce3-7864f360299f.jpg)

Because this font has text that extends beyond it's bounding box, multi-line title text can overlap both itself and the card itself.

### Season Hiding
Whether to hide season titles in cards created for this series. Not all card types utilize season titles (see `StarWarsTitleCard`), so this attribute is not always utilized.

### Season Titles
This attributes allows the specification of arbitrary season titles, specification is `{number}: {title}`, with `0` being utilized for all specials. These titles will be ignored if season hiding is enabled, and not all card types _necessarily_ utilize custom season titles.

> Both season titles _and_ episode ranges cannot be specified for a given series.

### Title Translation
The Maker supports adding translated episode titles under an arbitrary key within the series' datafile. These are queried by TMDb, and so TMDb must be enabled [globally](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes) and for this series.

Not all entries within TMDb have translations of all episodes into all languages, and the Maker will reject titles that are "translated" as just their English equivalents, but these results should be double-checked.

The only built-in use of this functionality is by the `anime` card type, which utilizes the Japanese episode titles (if identified as `kanji`).
#### Title Translation Language
Which language titles should be requested in, must be an [ISO-639-1 language code](https://www.iso.org/iso-639-language-codes.html).

#### Title Translation Key
Under what key within the series datafile should these translations be stored. 

### Episode Ranges
This attribute allows the specification of season titles by the episodes' absolute numbering (mostly applicable to arcs). Each range must be specified as `{start}-{end}`, and will not work with episodes without absolute numbering.

> Both season titles _and_ episode ranges cannot be specified for a given series.