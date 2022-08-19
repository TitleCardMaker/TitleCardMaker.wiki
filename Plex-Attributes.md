# Background
This is an optional YAML section for outlining how the Maker should interact with an instance of Plex. Cards are created and placed alongside video files inside a Plex library, but setting up these options allows the Maker to directly set the title cards within Plex.

Plex can also be used to determine an episode's watched status and modify a title card based on it.

# Complete Example
```yaml
plex:
  url: http://192.168.0.1:32400/
  token: pz_fZwxW-ygxaac-t_Pw
  verify_ssl: true
  watched_style: unique
  unwatched_style: blur
  integrate_with_pmm_overlays: true
  sync:
    file: ./yaml/plex_sync.yml
    mode: append
    compact_mode: true
    add_template: my_template
    libraries:
      - TV Shows
      - Anime
    volumes: 
      /plex/media/: /maker/media/
    exclusions:
    - series: Pokémon (1997)
    - yam: ./yaml/ignore.yml
```

# Attributes
| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Plex URL](#plex-url) | `url` | A valid Plex URL | - | :heavy_check_mark: |
| [Plex Token](#plex-token) | `token` | An X-Plex-Token | `N/A` | ❌<sup>1</sup> |
| [Verify SSL](#verify-ssl) | `verify_ssl` | Boolean (`true` or `false`) | `true` | ❌ |
| [Watched Style](#watched-style) | `watched_style` | Either `unique`, `art`, or `blur` | `unique` | ❌ |
| [Unwatched Style](#unwatched-style) | `unwatched_style` | Either `unique`, `art`, or `blur` | `unique` | ❌ |
| [PMM Overlay Integration](#pmm-overlay-integration) | `integrate_with_pmm_overlays` | Boolean (`true` or `false`) | `false` | ❌ |
| [YAML Syncing](#yaml-sync) | `sync` | A [sync configuration](#yaml-sync) | - | ❌ |

> <sup>1</sup> A Plex token is only not required if the device running the Maker is a _trusted device_.

<details><summary><h2>Plex URL</h2></summary>

URL of Plex to send API requests to, should include the port number (`32400`).

---

</details>

<details><summary><h2>Plex Token</h2></summary>

Plex uses a "api key" of sorts for all API requests coming from _untrusted_ devices. If the device running the Maker is trusted, this option is not required, as Plex will ignore the value in all requests.

### Finding the X-Plex-Token
If the IP of the device running the Maker is untrusted and you do not already know your token, then follow the procedure listed [here](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/).

### Adding the Maker as a Trusted Device
If you would like to authenticate the Maker's device so your internal requests do not need a token, then follow the procedure listed [here](https://support.plex.tv/articles/200890058-authentication-for-local-network-access/).

---

</details>
<details><summary><h2>Verify SSL</h2></summary>

By default, TCM will attempt to verify the security of the API requests made to Plex. However, for some users running TCM or Plex on machines without valid SSL certificates, this can result in Plex communication failures. Disabling this setting can prevent those errors.

Disabling SSL verification does have marginal security risks, but given that TCM will likely be communicating with Plex internally (local to your network), the real risk is quite low.

</details>

<details><summary><h2>Styles</h2></summary>

The Maker can use the watched status of an episode within Plex to determine whether to modify the source image of the card or not. The default behavior of `unique` is to use a unique image for each episode. These settings can each be changed globally (here), or [per-series](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#styles).

Below is a summary of the available options:

| Value | Description | Example |
| :---: | :---: | :---: |
| `unique` | Create unique, _normal_, cards for all episodes | <img src="https://user-images.githubusercontent.com/17693271/167311512-f9ca7cf2-4160-4c0d-adba-8c3828c48106.jpg" width="250"/> |
| `art` | Use generic series backdrop art<sup>1</sup> for episodes | <img src="https://user-images.githubusercontent.com/17693271/165416492-53f01b01-10e7-4f2d-85e4-f17887e165c4.jpg" width="250"/> |
| `blur` | Apply a blurring effect to the source images of episodes | <img src="https://user-images.githubusercontent.com/17693271/165417494-5b5d06c7-e0b4-49d3-abd7-8cb13756ca70.jpg" width="250"/> |

> <sup>1</sup> Backdrop art will attempt to be downloaded from [TMDb](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes), but any file located at `backdrop.jpg` in the local [source directory](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#source-directory) can be used.

### Watched Style
Style of cards to create for all _watched_ episodes. Defaults to `unique`.

### Unwatched Style
Style of cards to create for all _unwatched_ episodes. If an episode's watch status cannot be determined, then the episode is assumed to be unwatched, and this style is used. Defaults to `unique`.

### Changing the Watched Status
Every time the Maker is run, it checks the "spoil status" of the last-loaded card to see if it needs to be updated. This means that if a spoiler-free card was loaded and then the episode was watched within Plex, the next time the Maker runs it will delete and remake the title card in a spoiler variant (unless `art_all` or `blur_all` is the specified unwatched action).

The Maker will also check the _type_ of spoiler-free card that's been loaded, so using `blur` and then switching to `art` will initiate a recreation of all the previously blurred cards.

> NOTE: This process can be done immediately after an episode has been watched by integrating the Maker with Tautulli. This process is detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Tautulli-Integration)

---

</details>

<details><summary><h2>PMM Overlay Integration</h2></summary>

If Plex Meta Manager (PMM) is being used to apply episode/title card overlays, it's important that TCM and PMM don't "compete" for who uploads a card. Enabling this setting ensures the Maker resets PMM's tracker after a new title card has been uploaded, making PMM re-apply the overlay _on top of_ the title card, instead of _in place of_ it.

> NOTE: There's no downside to enabling this setting even if you aren't using PMM overlays for every series, all the Maker does is remove PMM's `Overlay` label from an episode after a card has been uploaded.

---

</details>

<details><summary><h2>YAML Sync</h2></summary>

TitleCardMaker can automatically create/update [series YAML files](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files) so that cards can be created for series within Sonarr _automatically_, without the need to add all series manually. This behavior is disabled by default.

> NOTE: Plex syncing is _very_ slow - taking 10+ minutes (depending on your library size) - this is due to the speed of the Plex API, and is outside of TCM's control. Keep this in mind as it might appear as though the startup sequence is frozen/stalled.

Below is a summary of all configuration options for syncing to a series YAML file from Sonarr:

| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| YAML File | `file` | Any valid filepath | - | ❌<sup>1</sup> |
| Sync Mode | `mode` | Either `sync` or `append` | `append` | ❌ |
| Compact Mode | `compact_mode` | Boolean (`true` or `false`) | `true` | ❌ |
| Template | `add_template` | Any template name (string) | - | ❌ |
| Filter Libraries | `libraries` | A list of any library names | - | ❌ |
| Docker Volumes | `volumes` | Any Plex directories corresponding to TitleCardMaker directories | - | ❌ |
| Exclusions | `exclusions` | A list of any excluded entries | - | ❌ |

> <sup>1</sup>A file must be specified in order to actually make TCM do anything, but if omitted no error will be thrown.

Each of these options is explained in greater detail below.

<details><summary><h3>YAML File</h3></summary>

The filepath that the Maker should create/modify with series YAML.

Specifying a file here __does not__ mean that the Maker will create title cards for it - the file must also be listed as a YAML file in the [global options](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#series-yaml-files).

</details>
<details><summary><h3>Sync Mode</h3></summary>

The mode in which the Maker should write/update the specified [YAML file](#yaml-file). `append` mode will look at the file and skip and not modify any series/libraries that are already defined; while `sync` mode will completely replace the file contents each time (meaning if a series is deleted from Plex, or filtered out, it will be deleted from the YAML file as well).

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
    year: 2017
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
<details><summary><h3>Filter Libraries</h3></summary>

Libraries within Plex to filter the synced series by. If specified, only series that are within any of the listed libraries will be synced. Otherwise, all series from all TV libraries will be synced.

</details>
<details><summary><h3>Docker Volumes</h3></summary>

If your instance of Plex is running in a Docker container, the media paths it reports likely does not match TitleCardMaker. To accommodate this, you can define the volumes you've mounted to Plex and the Maker will substitute these paths to their Maker-equivalents. These should be specified as `plex_path: tcm_path`, see the example for more.

<details><summary>Example</summary>

If I have mounted `/documents/Media/` on my machine to `/media/` within the Plex docker container, and have then mounted `/documents/Media/` to `/libraries/media/` within the TitleCardMaker docker container, then the following would be a suitable volume specification:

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

A list of exclusions to not sync to the specified file. This can be useful if there are series you either don't want cards for, or have custom cards specified in another file.

There are two _types_ of exclusions applicable to Plex, both are listed below:

| Exclusion Name | Description | Example |
| :---: | :---: | :---: |
| `series` | Full name of a series | `series: Breaking Bad (2008)` |
| `yaml` | [Series YAML file](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files) to exclude _all_ entries of<sup>1</sup> | `yaml: ./path/to/yaml_file.yml` |

> <sup>1</sup>This can be useful if you have many series to exclude, or you have a YAML file of customized cards that you don't want the sync to override. All entries in the given file's `series` will be ignored.

This _must_ be given as a list, like so:

```yaml
exclusions:
- series: ...
- yaml: ...
- yaml: ...
```

</details>

---

</details>