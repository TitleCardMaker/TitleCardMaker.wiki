# Background
Episode text is _typically_ the text that says some variation of `Episode {x}`. The Maker allows for modification of the episode text for cards that support it, similar to specifying [custom season titles](https://github.com/CollinHeist/TitleCardMaker/wiki/Season-Specification). This is done by specifying the `episode_text_format` YAML attribute as a format string in a series YAML file. For example:

```yaml
series:
  Scenes from a Marriage (US) (2021):
    card_type: olivier
    episode_text_format: "Scene {episode_number_cardinal}"
```

Will produce cards like this:

<img src="https://user-images.githubusercontent.com/17693271/214763342-90edd50c-caf8-40cc-b388-6dd765096038.jpg" width="33%"/>

# Available Options
As shown in the example, many options are available for the format string - all of the following are shown below:

> NOTE: The examples below are shown for Season 2, Episode 10 (absolute episode number 20) of Mr. Robot (2015)

| Format Option | Description | Example | 
| :---: | :---: | :---: |
| `{season_number}` | Season number of the episode | `2` |
| `{season_number_cardinal}` | Cardinal season number of the episode | `two` |
| `{season_number_ordinal}` | Ordinal season number of the episode | `second` |
| `{episode_number}` | Episode number of the episode | `10` |
| `{episode_number_cardinal}` | Cardinal episode number of the episode | `ten` |
| `{episode_number_ordinal}` | Ordinal episode number of the episode | `tenth` |
| `{abs_number}` | Absolute episode number of the episode | `20` |
| `{abs_number_cardinal}` | Cardinal absolute episode number of the episode | `twenty` |
| `{abs_number_ordinal}` | Ordinal absolute episode number of the episode | `twentieth` |
| `{series_name}` | Name of the series | `Mr. Robot` |
| `{series_year}` | Year of the series | `2015` |
| `{airdate}`<sup>1</sup> | Airdate (and time) of the episode | `2016-09-07 15:00:00` |
| Translations<sup>2</sup> | Any [translated versions](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#language-codes) of the above cardinal/ordinal numbers | `dixième` |
| Extra Characteristics | Any [extra characteristics](https://github.com/CollinHeist/TitleCardMaker/wiki/Data-Files#arbitrary-data) in the datafile for this episode | - |

> <sup>1</sup>This is a fairly complicated option, and is described [below](#airdate)

> <sup>2</sup>The details of this are described [below](#translations)

Here is how I remember the difference between _cardinal_ and _ordinal_:
- _Ordinal_ numbers indicate the _order_ of the number (e.g. `first`, `second`, `third`, etc.)
- _Cardinal_ are how you _count_ the numbers (e.g. `one`, `two`, `three`, etc.)

# Airdate
TCM can add the original airdate/time of the episode to the episode text. This will only be available if the episode data is actively being sourced from Sonarr, Plex, or TMDb (in other words this data cannot come from the datafile alone).

This datetime can be formatted in any way - a complete list/table of these options is available [here](https://strftime.org/), but a few examples are listed below:

| Example `episode_text_format` | Output | 
| :---: | :---: |
| `"Aired {airdate:%b %d %Y}"` | `Aired Sep 07 2016` |
| `Day {airdate:%j} of 365` | `Day 251 of 365` |
| `Week {airdate:%W}/52` | `Week 36/52` |
| `{airdate:%A at %-H %p}` | `Wednesday at 3 PM` |

# Translations
TCM can also translate the spelled versions of the cardinal and ordinal season, episode, and absolute numbers. This is _disabled_ by default, because translating every number in every language would unnecessarily slow down TCM for _most_ users.

If a non-English translation is desired then the language codes for the applicable languages must be entered in the global [language codes](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#language-codes) option. An example of this is listed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#language-codes).

> NOTE: Not all languages support all combinations of cardinal and ordinal conversion - for example ordinal versions in Czech language are not implemented

# Default Episode Text Format
Each card defines it's own default episode text format string. Below is a table showcasing each of these, along with an example.

| Card Type | Default `episode_text_format` | Example |
| :---: | :---: | :---: |
| [AnimeTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/AnimeTitleCard) | `EPISODE {episode_number}` | <img src="https://user-images.githubusercontent.com/17693271/185820454-4e3dca1c-c0df-4fa0-a7a7-81e070aa9e69.jpg" height="150"/> |
| [CutoutTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/CutoutTitleCard) | `{episode_number_cardinal}` | <img src="https://user-images.githubusercontent.com/17693271/212500535-e88daff6-ecc0-4cc8-8627-82069114c7e0.jpg" height="150"/> |
| [FadeTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/FadeTitleCard) | `EPISODE {episode_number}` | <img src="https://user-images.githubusercontent.com/17693271/214648223-b4f68553-e982-4efa-a16b-9662018b5d40.jpg" height="150"/> |
| [FrameTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/FrameTitleCard) | `EPISODE {episode_number}` | <img src="https://user-images.githubusercontent.com/17693271/202352614-155a176a-fdb0-4476-9f11-6a3a20533a54.jpg" height="150"/> |
| [LandscapeTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/LandscapeTitleCard) | _This card does not have episode text_ | <img src="https://user-images.githubusercontent.com/17693271/192155942-1eadbe22-9a99-4a5b-bd85-9a290cd34ffe.jpg" height="150"/> | 
| [LogoTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/LogoTitleCard) | `EPISODE {episode_number}` | <img src="https://user-images.githubusercontent.com/17693271/172227163-0ee4990a-b0a8-4dbd-91b3-3f57dfe6e732.jpg" height="150"/> |
| [OlivierTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/OlivierTitleCard) | `EPISODE {episode_number_cardinal}` | <img src="https://user-images.githubusercontent.com/17693271/212500009-067f14ff-4f48-4f75-bacd-7311a9aba716.jpg" height="150"/> | 
| [PosterTitlecard](https://github.com/CollinHeist/TitleCardMaker/wiki/PosterTitleCard) | `Ep. {episode_number}` | <img src="https://user-images.githubusercontent.com/17693271/180627387-f72bb58e-e001-4608-b4be-82a26263c628.jpg" height="150"/> |
| [RomanNumeralTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/RomanNumeralTitleCard) | `{episode_number}` | <img src="https://user-images.githubusercontent.com/17693271/203910966-4dde1466-6c7e-4422-923b-1f9222ad49e9.jpg" height="150"> |
| [StandardTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/StandardTitleCard) | `EPISODE {episode_number}` | <img src="https://user-images.githubusercontent.com/17693271/212500240-ae946f2c-a5c8-4881-85f2-83ccb45bf46e.jpg" height="150"> |
| [StarWarsTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/StarWarsTitleCard) | `EPISODE {episode_number_cardinal}` | <img src="https://user-images.githubusercontent.com/17693271/214924419-057227eb-1f6c-4d86-a808-8d8e508609c0.jpg" height="150"/> |
| [TextlessTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/TextlessTitleCard) | _This card does not have episode text_ | <img src="https://user-images.githubusercontent.com/17693271/170836149-423f9a95-1269-4738-9f41-8cf296cd2ab7.jpg" height="150"/> |
| [TintedGlassTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/TintedGlassTitleCard) | `{series_name} \| S{season_number} E{episode_number}` | <img src="https://user-images.githubusercontent.com/17693271/213939482-6018b2be-28c5-42dd-988d-d7b9733fe0e8.jpg" height="150"/> | 