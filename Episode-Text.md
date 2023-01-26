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
| :---:         | :---:       | :---:   |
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
| Translations<sup>1</sup> | Any [translated versions](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#language-codes) of the above cardinal/ordinal numbers | `dixième` |
| Extra Characteristics | Any [extra characteristics](https://github.com/CollinHeist/TitleCardMaker/wiki/Data-Files#arbitrary-data) in the datafile for this episode | - |

> <sup>1</sup>The details of this are described [below](#translations)

Here is how I remember the difference between _cardinal_ and _ordinal_:
- _Ordinal_ numbers indicate the _order_ of the number (e.g. `first`, `second`, `third`, etc.)
- _Cardinal_ are how you _count_ the numbers (e.g. `one`, `two`, `three`, etc.)

# Translations
TCM can also translate the spelled versions of the cardinal and ordinal season, episode, and absolute numbers. This is _disabled_ by default, because translating every number in every language would unnecessarily slow down TCM for _most_ users.

If a non-English translation is desired then the language codes for the applicable languages must be entered in the global [language codes](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#language-codes) option. An example of this is listed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#language-codes).

> NOTE: Not all languages support all combinations of cardinal and ordinal conversion - for example ordinal versions in Czech language are not implemented