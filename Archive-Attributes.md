# Background

> [!NOTE]
> Most users do not need this section. Carefully read the background information below.

This is an optional YAML section of your [global preferences file](https://github.com/CollinHeist/TitleCardMaker/wiki/Configuring-the-TitleCardMaker) (`preferences.yml`) for creating and maintaining an archive of title cards, separate from the title cards directly linked to your Plex/media library. This was designed with the intention of making it easier to share completed sets of title cards to places like [/r/PlexTitleCards](https://www.reddit.com/r/PlexTitleCards/). 

When an archive is in use (which is not the default behavior), all sub-variations of a set of cards are created in the archive directory. For example, if I am using the standard card type and specify a custom font to use for a series (`Show (Year)`) and have archiving enabled (globally and for this series), the following directories will be created:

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

# Complete Example
```yaml
# preferences.yml
archive:
  path: ./archive/
  all_variations: true
  summary:
    create: true
    background_color: "#51A5DB" # A nice blue background
    created_by: CollinHeist
    minimum_episodes: 6
    ignore_specials: true

options:     # Global options 
plex:        # Plex options ...
emby:        # Emby options ...
jellyfin:    # Jellyfin options ...
sonarr:      # Sonarr options ...
tautulli:    # Tautulli options ...
tmdb:        # TMDb options ...
imagemagick: # Imagemagick options ...
```

# Attributes
| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Archive Path](#archive-path) | `archive`, `path` | Any valid directory | - | :heavy_check_mark: |
| [Archive All Variations](#archive-all-variations) | `archive`, `all_variations` | Boolean (`true` or `false`) | `true` | ❌ |
| [Summary Enable](#enable) | `archive`, `summary`, `create` | Boolean (`true` or `false`) | `true` | ❌ |
| [Summary Type](#type) | `archive`, `summary`, `type` | Either `standard` or `stylized` | `stylized` | ❌ |
| [Summary Background Color](#background-color) | `archive`, `summary`, `background_color` | A valid [ImageMagick color](https://imagemagick.org/script/color.php) | `#1A1A1A` | ❌ |
| [Summary Created By](#created-by) | `archive`, `summary`, `created_by` | Any string | - | ❌ |
| [Summary Minimum Episodes](#minimum-episodes) | `archive`, `summary`, `minimum_episodes` | Any number | `3` | ❌ |
| [Summary Ignore Specials](#ignore-specials) | `archive`, `summary`, `ignore_specials` | Boolean (`true` or `false`) | `false` | ❌ |

## Archive Path
The location all archives of all series will be created and maintained under. If this option is omitted, no archive will be created.

## Archive All Variations
Whether to archive all variations/profiles. If disabled (`false`), then only the profile of each series will be created - i.e. custom font/season titles will _only_ make the custom variation. If enabled (`true`), then all sub-profiles of each series are created - so custom values also have their generic variations made. This is enabled by default.

<details><summary><h3>Table of Sub-Directories</h3></summary>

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

</details>

## Summary Options
### Enable
Whether to create show summary images for each archived series. This is disabled by default.

A show summary is a montage of title cards for a given profile, and its purpose is to give a quick visual indication of the look of cards. For example, below are two different summary images created for the same series:

<img alt="Example Summary 1" src="https://user-images.githubusercontent.com/17693271/188987178-ee90ed4d-4b7e-436f-aaf7-aa5370823231.jpg" width="400"/> <img alt="Example Summary 2" src="https://user-images.githubusercontent.com/17693271/188987182-d60c362d-def6-4cc3-9c9b-6b4825fe04a1.jpg" width="400"/>

### Type
The type of summary to create. Currently there are only two implemented summary types, `standard` and `stylized`. The default value is `stylized`, as it is much faster to create, creates smaller files, and is better looking. The difference between the two is shown below:

| Summary Type | Example |
| :---: | :---: |
| `standard` | <img src="https://user-images.githubusercontent.com/17693271/188986260-3bcff676-c68f-46f3-9d73-65e5ea5e9dee.jpg" height="250"/> |
| `stylized` | <img src="https://user-images.githubusercontent.com/17693271/188784303-a80f0e1c-e1c3-43b0-8591-fa0eb3aafabc.jpg" height="250"/> |

### Background Color
The background color to use for summary image creation. This only adjusts the background color of the `standard` summary type.

### Created By
Custom string (probably your name/username) to use as the footer of the summary. If omitted, a "generic" footer image of the project's GitHub is used; and if provided then it's used in a format like `Created by {created_by} with TitleCardMaker`. An example of this with the value of `CollinHeist` is shown below:

<img alt="example show summary" src="https://user-images.githubusercontent.com/17693271/188987742-012835fa-43b1-4538-82f9-ce2272696201.jpg" height="400">

### Minimum Episodes
The minimum number of episodes that must exist before creating a show summary. This is intended to prevent *odd* looking summaries containing one/two title cards, as the summary was created when the show was first airing. This value is inclusive, so if set to 5, and the associated archive directory has 5 title cards, a summary will be created.

### Ignore Specials
Whether to ignore specials (cards associated with season 0 of a series) in summary creation. This is disabled by default.