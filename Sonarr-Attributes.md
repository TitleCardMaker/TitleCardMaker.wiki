# Background
This is an optional YAML section for outlining how the Maker should interact with an instance of [Sonarr](https://sonarr.tv/). Sonarr is used as the only automated source of episode information (to be stored in data files). The most important information pulled from Sonarr are episode titles (which are pulled from [thetvdb](https://thetvdb.com/)), however Sonarr is also queried for information used to improve the [source image gathering process](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes#image-selection-methodology).

# Complete Example
```yaml
sonarr:
  url: http://192.168.0.1:8989/
  api_key: abcdef01234567890
  verify_ssl: true
  sync:
    file: ./yaml/sonarr_sync.yml
    mode: append
    compact_mode: true
    monitored_only: true
    add_template: my_template
    required_tags:
    - ongoing
    volumes:
      /sonarr/media/tv: /maker/media/tv
    plex_libraries:
      /maker/media/tv: TV
      /maker/media/anime: anime
    exclusions:
    - series: Pokémon (1997)
    - tag: widescreen-shows
    - yaml: ./yaml/ignore.yml
```

# Attributes
| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Sonarr URL](#sonarr-url) | `url` | A valid Sonarr API URL | - | :heavy_check_mark: |
| [Sonarr API Key](#sonarr-api-key) | `api_key` | A valid [Sonarr API key](https://wiki.servarr.com/en/sonarr/settings#security) | - | :heavy_check_mark: |
| [Verify SSL](#verify-ssl) | `verify_ssl` | Boolean (`true` or `false`) | `true` | ❌ |
| [YAML Syncing](#yaml-sync) | `sync` | A [sync configuration](#yaml-syncing) | - | ❌ |

## Sonarr URL
URL to send API requests to Sonarr. Sonarr supports two different API endpoints, and using the /v3/ API endpoint is *strongly recommended* as I don't believe the older API is updated and might lead to some broken features.

## Sonarr API Key
Sonarr requires an API key to validate external requests. This can be accessed via Settings > General > Security > API Key (shown below).

<img src="https://i.ibb.co/fH5wtSK/Screen-Shot-2022-03-06-at-10-33-08-PM.jpg" height="300">

## Verify SSL
By default, TCM will attempt to verify the security of the API requests made to Sonarr. However, for some users running TCM or Sonarr on machines _without_ valid SSL certificates, this can result in Sonarr communication failures. Disabling this setting can prevent those errors.

Disabling SSL verification does have marginal security risks, but given that TCM will likely be communicating with Sonarr internally (local to your network), the real risk is quite low.

<details><summary><h2>YAML Sync</h2></summary>

TitleCardMaker can automatically create/update [series YAML files](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files) so that cards can be created for series within Sonarr _automatically_, without the need to add all series manually. This behavior is disabled by default.

Below is a summary of all configuration options for syncing to a series YAML file from Sonarr:

| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [YAML File](#yaml-file) | `file` | Any valid filepath | - | ❌<sup>1</sup> |
| [Sync Mode](#sync-mode) | `mode` | Either `sync` or `append` | `append` | ❌ |
| [Compact Mode](#compact-mode) | `compact_mode` | Boolean (`true` or `false`) | `true` | ❌ |
| [Template](#template) | `add_template` | Any template name (string) | - | ❌ |
| [Filter Monitored Only](#filter-monitored-only) | `monitored_only` | Boolean (`true` or `false`) | `false` | ❌ |
| [Filter Tags](#filter-tags) | `required_tags` | A list of any tags | - | ❌ |
| [Docker Volumes](#docker-volumes) | `volumes` | Any Sonarr directories corresponding to TitleCardMaker directories | - | ❌ |
| [Plex Libraries](#plex-libraries) | `plex_libraries` | Any directories corresponding to library names | - | ❌ |
| [Exclusions](#exclusions) | `exclusions` | A list of any excluded series | - | ❌ |

> <sup>1</sup>A file must be specified in order to actually make TCM do anything, but if omitted no error will be thrown.

Each of these options is explained in greater detail below.

<details><summary><h3>YAML File</h3></summary>

The filepath that the Maker should create/modify with series YAML.

Specifying a file here __does not__ mean that the Maker will create title cards for it - the file must also be listed as a YAML file in the [global options](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#series-yaml-files).

</details>
<details><summary><h3>Sync Mode</h3></summary>

The mode in which the Maker should write/update the specified [YAML file](#yaml-file). `append` mode will look at the file and skip and not modify any series/libraries that are already defined; while `sync` mode will completely replace the file contents each time (meaning if a series is deleted from Sonarr, or filtered out, it will be deleted from the YAML file as well).

A majority of users should use `append` mode so they can specify custom behavior (fonts, titles, card types, etc.) to their YAML. If you modify the specified YAML file and then run the Maker with `sync` mode, all your modifications will be replaced.

</details>
<details><summary><h3>Compact Mode</h3></summary>

Whether the Maker should write the series YAML in "compact" mode or not. This is entirely an aesthetic option, but can make scrolling through very long files (if you have a lot of series being synced) much easier.

<details><summary>Example</summary>

If `compact_mode: false` is specified, the YAML file will be formatted like this:

```yaml
libraries:
  TV:
    path: /media/TV
series:
  11.22.63 (2016):
    library: TV
  30 Rock (2006):
    library: TV
  American Vandal (2017):
    library: TV
  Breaking Bad (2008):
    library: TV
  # ...
```

If `compact_mode: true` is specified, these same series would be written as:
```yaml
libraries:
  TV:
    path: /media/TV
series:
  11.22.63 (2016): {library: TV}
  30 Rock (2006): {library: TV}
  American Vandal (2017): {library: TV}
  Breaking Bad (2008): {library: TV}
  # ...
```

</details>
</details>
<details><summary><h3>Template</h3></summary>

Optional [template](https://github.com/CollinHeist/TitleCardMaker/wiki/Templates) _name_ to add to all synced files. This does not define the template, or pass any arguments to the template, just specifies its name for the series. See the example for more details.

Should likely be used in `append` mode, so you can edit the synced file to add the template definition.

<details><summary>Example</summary>

The following example specifies `my_template` for each synced, series:

```yaml
sonarr: 
  url: ...
  api_key: ...
  sync:
    file: ./yml/sonarr_sync.yml
    add_template: my_template
```

Which, would result in `./yml/sonarr_sync.yml` (hypothetically) looking like:

```yaml
templates: # CREATED BY ME, NOT THE SYNC
  my_template:
    card_type: roman
    archive: false
series:
  11.22.63 (2016): {library: TV, template: my_template}
  30 Rock (2006): {library: TV, template: my_template}
  American Vandal (2017): {library: TV, template: my_template}
  Breaking Bad (2008): {library: TV, template: my_template}
  # ...
```

Where the definition of `my_template` was added manually by me.

</details>
</details>
<details><summary><h3>Filter Monitored Only</h3></summary>

Whether to only sync series that are Monitored within Sonarr. If enabled, unmonitored series will be rejected. 

</details>
<details><summary><h3>Required Tags</h3></summary>

Optional list of tags to filter the synced series by. If specified, only series that have at least one of the provided tags will be synced. This must be specified as a _list_, like so:

```yaml
tags:
- tag1
- tag2
```

<details><summary>Example</summary>

The following example will only sync series to the specified file that are tagged with either `dolby-vision`, or `ongoing` will be written:

```yaml
sonarr:
  url: ...
  api_key: ...
  sync:
    file: ./yaml/sonarr_sync.yml
    tags:
    - dolby-vision
    - ongoing
```

</details>
</details>
<details><summary><h3>Plex Libraries</h3></summary>

Sonarr doesn't keep track of which library within Plex a series is present under, so each synced series' library will be determined by it's path. These path/libraries are defined here. If your Sonarr container is in a docker container, the paths listed in this option should be the paths in the TitleCardMaker container (after converting with [docker volumes](#docker-volumes)).

<details><summary>Example</summary>

In this example, I have the `TV Shows` library under `/media/TV/`, and the `Anime` library under `/media/Anime/`:

```yaml
sonarr:
  url: ...
  api_key: ...
  sync:
    file: ./yaml/sonarr_sync.yml
    plex_libraries:
      /media/TV/: TV Shows
      /media/Anime: Anime
```

</details>
</details>
<details><summary><h3>Docker Volumes</h3></summary>

If your instance of Sonarr is running in a Docker container, the media paths it reports likely does not match  TitleCardMaker. To accommodate this, you can define the volumes you've mounted to Sonarr and the Maker will substitute these paths to their Maker-equivalents. These should be specified as `sonarr_path: tcm_path`, see the example for more.

<details><summary>Example</summary>

If I have mounted `/documents/Media/` on my machine to `/media/` within the Sonarr docker container, and have then mounted `/documents/Media/` to `/libraries/media/` within the TitleCardMaker docker container, then the following would be a suitable volume specification:

```yaml
sonarr:
  url: ...
  api_key: ...
  sync:
    file: ./yaml/sonarr_sync.yml
    volumes:
      /documents/Media/: /libraries/Media/
```

</details>
</details>
<details><summary><h3>Exclusions</h3></summary>

A list of exclusions to not sync to the specified file. This can be useful if there are series you either don't have downloaded, don't want cards for, or have custom cards specified in another file.

There are three _types_ of exclusions, listed below:

| Exclusion Name | Description | Example |
| :---: | :---: | :---: |
| `series` | Full name of a series | `series: Breaking Bad (2008)` |
| `tag` | Any Sonarr tag | `tag: exclude-tag` |
| `yaml` | [Series YAML file](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files) to exclude _all_ entries of<sup>1</sup> | `yaml: ./path/to/yaml_file.yml` |

> <sup>1</sup>This can be useful if you have many series to exclude, or you have a YAML file of customized cards that you don't want the sync to override. All entries in the given file's `series` will be ignored.

This _must_ be given as a list, like so:

```yaml
exclusions:
- series: ...
- tag: ...
- yaml: ...
```

</details>

---

</details>
