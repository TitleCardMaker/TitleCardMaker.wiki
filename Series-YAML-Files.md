# Background
These YAML files are used to indicate to the Maker which series (interchangeably referred to as shows) to create title cards for. They describe card characteristics (type, fonts, season titles, etc.), as well as details of whether that show should sync to individual interfaces.

# Complete Example
In this example, there is an instance of Plex with (at least) one library called `TV` located under the `/mnt/user/Media/TV Shows/` directory. The Maker will automatically create cards for the "Mr. Robot" series.

```yaml
libraries:
  TV:
    path: /Media/TV Shows/
    plex_name: TV Shows
    card_type: standard

fonts:
  font_1:
    color: black
    size: 110%

series:
  Mr Robot:
    year: 2015
    name: Mr. Robot
    library: TV
    card_type: standard
    episode_text_format: "EPISODE {episode_number}"
    archive: false
    sonarr_sync: false
    sync_specials: false
    tmdb_sync: true
    media_directory: /Media_2/TV Shows/Mr. Robot/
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
This optional section of the series YAML file is used to define media libraries where title cards should be created and stored. This section can be entirely omitted if cards are only going to be archived, and can contain any number of libraries.

| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Library Name](#library-name) | `{library}` | Any string | - | ❌ |
| [Library Path](#library-path) | `{library}`, `path` | Any valid directory | - | :heavy_check_mark: <sup>1</sup> |
| [Plex Name](#plex-name) | `{library}`, `plex_name` | Any string | - | ❌ |
| [Library Card Type](#library-card-type) | `{library}`, `card_type` | Any valid [card type](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Card-Types#existing-card-types) | - | ❌ |

> <sup>1</sup> This attribute is required for all listed libraries

### Library Name
This library name is used to map the `library` key within a given series to the media directory for the created cards. This name is also used to find series within the given library within Plex to add the title cards (unless [plex_name](#plex-name) is specified). In the above example, the cards will be created within the `/Media/TV Shows/Mr. Robot (2015)/` directory, and the metadata of "Mr. Robot" within the Plex "TV Shows" library will be refreshed if any new cards are created.

> NOTE: Because YAML does not allow duplicate values - i.e. two libraries of the same name - if you are mapping multiple directories to the same Plex library, give them unique names, and then the same [plex_name](#plex-name).

### Library Path
Required for each listed library, this path indicates the top-level media directory for cards created under this library. All series will be created below this card as the format `/{library}/{series name} ({year})/`.

### Plex Name
Optional name of the library within Plex a given series will be found in.

### Library Card Type
The default [card type](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Card-Types#existing-card-types) to use for all series under this library.

## Fonts
This optional section of the file can be used to define any number of custom fonts that can be referenced by multiple series [here](). These should be specified under a label, that can be referred to by a series. For example, the below YAML creates a custom font labelled `font_label_1` and then two example shows (`Example Show` and `Example 2`) uses all the font characteristics it defines.

```yaml
fonts:
  font_label_1:
    size: 110%
    color: red
    # ...

series:
  Example Show:
    year: 2000
    font: font_label_1

  Example 2:
    year: 1999
    font: font_label_1
```

Any combination of font customizations _may_ be given, but depending on the series' card type, not all customization will necessarily by utilized. For example, if the series card type is `star wars` no custom font characteristics will be utilized.

| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Font Validation](#validation) | `validate` | Boolean (`true` or `false`) | Top-level [font validation](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#font-validation) | ❌ |
| [Font Color](#color) | `color` | A valid [ImageMagick color](https://imagemagick.org/script/color.php) | This series' card type's `TITLE_COLOR` |  ❌ |
| [Font Size](#size) | `size` | A font scalar, formatted as `value%` | `100%` | ❌ |
| [Font File](#file) | `file` | A font file | This series' card type's `TITLE_FONT` | ❌ |
| [Font Case](#case) | `case` | Either `source`, `upper`, `lower`, or `title` | This series' card type's `DEFAULT_FONT_CASE` | ❌ |
| [Font Replacements](#character-replacements) | `replacements` | A mapping of character(s) to text | This series' card type's `FONT_REPLACEMENTS` | ❌ |
| [Font Vertical Shift](#vertical-shift) | `vertical_shift` | Title text vertical offset | 0 | ❌ |
| [Font Interline Spacing](#interline-spacing) | `interline_spacing` | Title text interline spacing offset | 0 | ❌ |

### Validation
Whether to validate that this font has all the necessary characters to create a title card for this series. This is described in detail [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#font-validation).

### Color
Custom font color. Must be a valid [ImageMagick color](https://imagemagick.org/script/color.php).

### Size
How to scale the font size. Must be given as a percentage, with no change (the default value) being `100%`.

### File
Font file to use. 

### Case
What 'case' to apply to the _episode title text_ - i.e. uppercase, lowercase, etc.. Below are examples of each supported case:

> In the following examples, an episode title of "example OF AN Episode title" is used

| Value | Description | Example |
| :---: | :---: | :--- |
| `source` | As-is | `example OF AN Episode title` |
| `upper` | Uppercase | `EXAMPLE OF AN EPISODE TITLE` |
| `lower` | Lowercase | `example of an episode title` |
| `title` | Titlecase | `Example of an Episode Title` |

### Character Replacements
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

### Vertical Shift
How many pixels to vertically offset the title text by. A positive value moves the text up, negative down.

> See use and motivation for this below.

### Interline Spacing
How many pixels to offset the interline spacing between lines of title text. A positive value adds spacing between lines, negative decreases spacing.

This shouldn't be necessary if using a card's default font. However, some fonts are poorly formatted and have text that extends below their bounding box. For example, the South Park font is poorly formatted - see:

![out](https://user-images.githubusercontent.com/17693271/159151608-45934f12-fb17-4984-8ce3-7864f360299f.jpg)

Because this font has text that extends beyond it's bounding box, multi-line title text can overlap both itself and the card itself.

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
| [Special Syncing](#special-syncing) | `sync_specials` | Boolean (`true` or `false`) | Global [sync_specials](https://github.com/CollinHeist/TitleCardMaker/wiki/Sonarr-Attributes#special-syncing) value | ❌ |
| [TMDb Syncing](#tmdb-sync) | `tmdb_sync` |  Boolean (`true` or `false`) | `true` | ❌ |
| [Media Directory](#media) | `media_directory` | Any valid path | [Library](#library) path | ❌ |
| [Font](#font) | `font` | A font identifier, or font customization options | - | ❌ |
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
| Extra Characteristics | Any [extra characteristics](https://github.com/CollinHeist/TitleCardMaker/wiki/Data-Files#arbitrary-data) in the datafile for this episode | 

For example, the format string of `EPISODE {episode_number} ({abs_number})` would produce `EPISODE 1 (10)` for an episode that is episode number 1 of its season, but episode 10 of the series.

### Archive
Whether to archive this series. Requires a [globally enabled](https://github.com/CollinHeist/TitleCardMaker/wiki/Archive-Attributes) archive.

### Sonarr Sync
Whether to sync this series with Sonarr. Requires a [globally enabled](https://github.com/CollinHeist/TitleCardMaker/wiki/Sonarr-Attributes) instance of Sonarr.

Disabling this prevents new episodes being added automatically.

### Special Syncing
Whether to sync all specials from Sonarr to this series' datafile. This requires a [globally](https://github.com/CollinHeist/TitleCardMaker/wiki/Sonarr-Attributes) and [locally](#sonarr-sync) instance of Sonarr, and overwrites the [global prefernce](https://github.com/CollinHeist/TitleCardMaker/wiki/Sonarr-Attributes#special-syncing).

If disabled, you can still manually add specials to the datafile of this series, the Maker will just not add them for you.

### TMDb Sync
Whether to sync this series with TMDb. Requires a [globally enabled](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes) instance of TMDb. 

Disabling this prevents the Maker from automatically downloading source images.

### Media
Optional attribute to override the [media directory](#library-path) for a given series. Can be specified if your library series aren't formatted as `title (year)`.

### Font
Custom font to use for this series. This can be a font identifier present under [fonts](#fonts), or it can be any font options (all detailed under [here](#fonts)).

For example, the two following YAML sections are both valid and specify the exact same font characteristics:

```yaml
fonts:
  Star Wars Font:
    case: lower
    color: "#AB8630"
    file: ./fonts/StarWars.ttf
    size: 110%
# ---------------------------------------------- Option 1
series:
  The Mandalorian:
    year: 2019
    font: Star Wars Font # Matches fonts label
# ---------------------------------------------- Option 2
  The Mandalorian:
    year: 2019
    font:
      case: lower
      color: "#AB8630"
      file: ./fonts/StarWars.ttf
      size: 110%
```  

### Season Hiding
Whether to hide season titles in cards created for this series. Not all card types utilize season titles (see `StarWarsTitleCard`), so this attribute is not always utilized.

### Season Titles
This attributes allows the specification of arbitrary season titles, specification is `{number}: {title}`, with `0` being utilized for all specials. These titles will be ignored if season hiding is enabled, and not all card types _necessarily_ utilize custom season titles.

> Both season titles _and_ episode ranges cannot be specified for a given series.

### Title Translation
The Maker supports adding translated episode titles under an arbitrary key within the series' datafile. This is detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes#title-translation), and is utilized by the [AnimeTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/AnimeTitleCard) class to add kanji to a card.

#### Title Translation Language
Which language titles should be requested in, must be an [ISO-639-1 language code](https://www.iso.org/iso-639-language-codes.html).

#### Title Translation Key
Under which key within the series datafile should these translations be stored. This cannot be `title`, or `abs_number` (because why would you do that?).

### Episode Ranges
This attribute allows the specification of season titles by the episodes' absolute numbering (mostly applicable to arcs). Each range must be specified as `{start}-{end}`, and will not work with episodes without absolute numbering.

For example, the below ranges specifies the season title `Arc 1` for episodes 1-10, `Arc 2` for 11-20, and `Bonus Episode` for 21.

```yaml
episode_ranges:
  1-10: Arc 1
  11-20: Arc 2
  21-21: Bonus Episode
```

If an episode does not fall into the specified range then the generic season title for that episode's season is used (i.e. `Season 1`).

> NOTE: Both [season titles](#season-titles) _and_ episode ranges cannot be specified for a given series.