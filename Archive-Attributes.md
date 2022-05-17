# Background
This is an optional YAML section for creating and maintaining an archive of title cards, separate from the title cards directly linked to your Plex/media library. This was designed with the intention of making it easier to share completed sets of title cards to places like [/r/PlexTitleCards](https://www.reddit.com/r/PlexTitleCards/). 

When an archive is in use (which is not the default behavior), all sub-variations (or _profiles_ as they're referred to in the Maker) of a set are created in the archive directory. For example, if I am using the standard card type and specify a custom font to use for a series (`Show (Year)`) and have archiving enabled (globally and for this series), the following directories will be created:

```
archive
└── Show (Year)
    ├── Generic Season Titles, Custom Font
    │   ├── Summary.jpg
    │   ├── Season 1
    │   └── ...
    └── Generic Season Titles, Generic Font
        ├── Summary.jpg
        ├── Season 1
        └── ...
```

If a non-standard card type/class is being used, then the associated archive directories will have modified names (such as `Generic Season Titles, Custom Font - Star Wars Style`).

## Table of Sub-Directories
Given a show's attributes (such as custom/generic font, or custom/generic season titles, etc.) the following directories will be produced in that show's archive **in addition to the `Generic Season Titles, Generic Font` archive**<sup>1</sup>:

| Custom Font | Custom Season Titles | Hidden Season Titles | Archive Directories |
| :---: | :---: | :---: | :--- |
|❌|❌|❌|-|
|❌|❌|:heavy_check_mark:|`No Season Titles, Generic Font` |
|❌|:heavy_check_mark:|❌|`Custom Season Titles, Generic Font` |
|❌|:heavy_check_mark:|:heavy_check_mark:|`No Season Titles, Generic Font`, `Custom Season Titles, Generic Font` |
|:heavy_check_mark:|❌|❌|`Generic Season Titles, Custom Font`|
|:heavy_check_mark:|❌|:heavy_check_mark:|`Generic Season Titles, Custom Font`, `No Season Titles, Custom Font`, `No Season Titles, Generic Font`|
|:heavy_check_mark:|:heavy_check_mark:|❌|`Generic Season Titles, Custom Font`, `Custom Season Titles, Custom Font`, `Custom Season Titles, Generic Font`|
|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|`Generic Season Titles, Custom Font`, `Custom Season Titles, Custom Font`, `Custom Season Titles, Generic Font`, `No Season Titles, Custom Font`, `No Season Titles, Generic Font`|

> <sup>1</sup> Unless `all_variations` is disabled; in which case only the specified archive will be created.

# Complete Example
```yaml
archive:
  path: ./archive/
  all_variations: true
  summary:
    create: true
    background_color: "#51A5DB" # A nice blue background
    logo_filename: logo.png
    minimum_episodes: 4
```

# Attributes
| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Archive Path](#archive-path) | `path` | Any valid directory | - | :heavy_check_mark: |
| [Archive All Variations](#archive-all-variations) | `all_variations` | Boolean (`true` or `false`) | `true` | ❌ |
| [Summary Enable](#enable) | `summary`, `create` | Boolean (`true` or `false`) | `false` | ❌ |
| [Summary Background Color](#background-color) | `summary`, `background_color` | A valid [ImageMagick color](https://imagemagick.org/script/color.php) | `#1A1A1A` | ❌ |
| [Summary Logo Filename](#logo-filename) | `summary`, `logo_filename` | Any valid filename | `logo.png` | ❌ |
| [Summary Minimum Episodes](#minimum-episodes) | `summary`, `minimum_episodes` | Any number | `1` | ❌ |

## Archive Path
The location all archives of all series will be created and maintained under. If this option is omitted, no archive will be created.

## Archive All Variations
Whether to archive all variations/profiles. If disabled (`false`), then only the profile of each series will be created - i.e. custom font/season titles will _only_ make the custom variation. If enabled (`true`), then all sub-profiles of each series are created - so custom values also have their generic variations made. This is enabled by default.

## Summary Options
### Enable
Whether to create show summary images for each archived series. This is disabled by default.

A show summary is a montage of title cards for a given profile, and its purpose is to give a quick visual indication of the look of cards. For example, below are two different summary images created for the same series:

<img src="https://i.ibb.co/r6ygHMn/Summary.jpg" width="500"> <img src="https://i.ibb.co/cw32VdH/Summary.jpg" width="500">

### Background Color
The background color to use for summary image creation. Default value is seen and listed above.

### Logo Filename
The logo filename to search for (and write to) for all logos used in summary creation. This is the name of the file within the show's source directory, so for the simplified `preferences.yml` show below..

```yaml
options:
  source: ./source/

archive:
  path: ./archives/
  summary:
    logo_filename: summary-logo.png
```

A summary for series the `Show (Year)` would be looked for at `/source/Show (Year)/summary-logo.png`,

### Minimum Episodes
The minimum number of episodes that must exist before creating a show summary. This is intended to prevent *odd* looking summaries containing one/two title cards, as the summary was created when the show was first airing. This value is inclusive, so if set to 5, and the associated archive directory has 5 title cards, a summary will be created.