# Background
This is an optional YAML section for outlining how the Maker should interact with an instance of [Sonarr](https://sonarr.tv/). Sonarr is used as the only automated source of episode information (to be stored in data files). The most important information pulled from Sonarr are episode titles (which are pulled from [thetvdb](https://thetvdb.com/)), however Sonarr is also queried for information used to improve the [source image gathering process](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes#image-selection-methodology).

# Complete Example
```yaml
sonarr:
  url: http://192.168.0.1:8989/api/v3/
  api_key: abcdef01234567890
```

# Attributes
| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Sonarr URL](#sonarr-url) | `url` | A valid Sonarr API URL | - | :heavy_check_mark: |
| [Sonarr API Key](#sonarr-api-key) | `api_key` | A valid [Sonarr API key](https://wiki.servarr.com/en/sonarr/settings#security) | - | :heavy_check_mark: |

## Sonarr URL
URL to send API requests to Sonarr. Sonarr supports two different API endpoints, and using the /v3/ API endpoint is *strongly recommended* as I don't believe the older API is updated and might lead to some broken features.

## Sonarr API Key
Sonarr requires an API key to validate external requests. This can be accessed via Settings > General > Security > API Key (shown below).

<img src="https://i.ibb.co/fH5wtSK/Screen-Shot-2022-03-06-at-10-33-08-PM.jpg" height="300">

<details><summary><h2>YAML Sync</h2></summary>

TitleCardMaker can automatically create/update [series YAML files](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files) so that cards can be created for series within Sonarr _automatically_, without the need to add all series manually. This behavior is disabled by default.

Below is a summary of all configuration options for syncing to a series YAML file from Sonarr:

| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| YAML File | `file` | Any valid filepath | - | ❌<sup>1</sup> |
| Sync Mode | `mode` | Either `sync` or `append` | `append` | ❌ |
| Compact Mode | `compact_mode` | Boolean (`true` or `false`) | `true` | ❌ |
| Filter Monitored Only | `monitored_only` | Boolean (`true` or `false`) | `false` | ❌ |
| Filter Tags | `tags` | Any list of tags (strings) | - | ❌ |
| Docker Volumes | `volumes` | Any mapping of Docker volume paths | - | ❌ |
| Plex Libraries | `plex_libraries` | Any library paths | - | ❌ |

> <sup>1</sup>A file must be specified in order to actually make TCM do anything, but if omitted no error will be thrown.

Each of these options is explained in greater detail below.

### YAML File
The filepath that the Maker should create/modify with series YAML.

Specifying a file here __does not__ mean that the Maker will create title cards for it - the file must also be listed as a YAML file in the [global options](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#series-yaml-files).

### Sync Mode
The mode in which the Maker should write/update the specified [YAML file](#yaml-file). `append` mode will look at the file and skip and not modify any series/libraries that are already defined; while `sync` mode will completely replace the file contents each time (meaning if a series is deleted from Sonarr, or filtered out, it will be deleted from the YAML file as well).

A majority of users should use `append` mode so they can specify custom behavior (fonts, titles, card types, etc.) to their YAML. If you modify the specified YAML file and then run the Maker with `sync` mode, all your modifications will be replaced.

### Compact Mode
Whether the Maker should write the series YAML in "compact" mode or not. This is entirely an aesthetic option, but can make scrolling through very long files (if you have a lot of series being synced) much easier.

<details><summary>Example</summary>

If `compact_mode: false` is specified, the YAML file will be formatted like this:

```yaml
libraries:
  TV:
    path: /media/TV
series:
  11.22.63:
    library: TV
    year: 2016
  30 Rock:
    year: 2006
    library: TV
  American Vandal:
    library: TV
    year: 2017
  Breaking Bad:
    year: 2008
    library: TV
  # ...
```

If `compact_mode: true` is specified, these same series would be written as:
```yaml
libraries:
  TV:
    path: /media/TV
series:
  11.22.63: {year: 2016, library: TV}
  30 Rock: {year: 2006, library: TV}
  American Vandal: {year: 2017, library: TV}
  Breaking Bad: {year: 2008, library: TV}
  # ...
```

</details>

---



</details>