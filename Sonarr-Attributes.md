# Background
This is an optional YAML section for outlining how the Maker should interact with an instance of [Sonarr](https://sonarr.tv/). Sonarr is used as the only automated source of episode information (to be stored in data files). The most important information pulled from Sonarr are episode titles (which are pulled from [thetvdb](https://thetvdb.com/)), however Sonarr is also queried for information used to improve the [source image gathering process](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes#image-selection-methodology).

# Complete Example
```yaml
sonarr:
  url: http://192.168.0.1:8989/api/v3/
  api_key: abcdef01234567890
  sync_specials: true
```

# Attributes
| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Sonarr URL](#sonarr-url) | `url` | A valid Sonarr API URL | - | :heavy_check_mark: |
| [Sonarr API Key](#sonarr-api-key) | `api_key` | A valid [Sonarr API key](https://wiki.servarr.com/en/sonarr/settings#security) | - | :heavy_check_mark: |
| [Sync Specials](#special-syncing) | `sync_specials` | Boolean (`true` or `false`) | `true` | :heavy_check_mark: |

## Sonarr URL
URL to send API requests to Sonarr. Sonarr supports two different API endpoints, and using the /v3/ API endpoint is *strongly recommended* as I don't believe the older API is updated and might lead to some broken features.

## Sonarr API Key
Sonarr requires an API key to validate external requests. This can be accessed via Settings > General > Security > API Key (shown below).

<img src="https://i.ibb.co/fH5wtSK/Screen-Shot-2022-03-06-at-10-33-08-PM.jpg" width="800">

## Special Syncing
Whether to sync specials (episodes from season 0) when getting new episodes from Sonarr. This is enabled by default.

It is often difficult to find high quality images for special episodes, so these can be skipped altogether by enabling this setting. This can be [overwritten](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#special-syncing) for each series.