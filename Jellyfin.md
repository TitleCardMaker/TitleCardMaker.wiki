# Background
This is an optional YAML section of your [global preferences file](https://github.com/CollinHeist/TitleCardMaker/wiki/Configuring-the-TitleCardMaker) (`preferences.yml`) for outlining how the Maker should interact with a Jellyfin server. Cards are created and can be placed alongside media files, but if properly setup, this allows the Maker to directly load the title cards within Jellyfin.

Jellyfin can also be used to determine an episode's watched status and modify a title card based on it.

# Complete Example
```yaml
# preferences.yml
jellyfin:
  url: http://192.168.0.1:8096/
  api_key: e25b06a1aee34fc0949c35d74f379d03
  username: CollinHeist
  verify_ssl: true
  watched_style: unique
  unwatched_style: blur
  filesize_limit: 4 MB
  sync:
  - file: ./yaml/jellyfin_sync.yml
    mode: append
    compact_mode: true
    add_template: my_template
    libraries:
    - TV Shows
    - Anime
    exclusions:
    - series: Pokémon (1997)
    - yaml: ./yaml/ignore.yml

options:     # Global options ...
archive:     # Archive options ...
plex:        # Plex options ...
emby:         # Emby options ...
sonarr:      # Sonarr options ...
tautulli:    # Tautulli options ...
tmdb:        # TMDb options ...
imagemagick: # Imagemagick options ...
```

# Attributes
| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Emby URL](#emby-url) | `url` | A valid Jellyfin URL | - | ✅ |
| [Emby API Key](#emby-api-key) | `api_key` | A valid Jellyfin API Key | - | ✅ |
| [Emby Username](#emby-username) | `username` | Username | - | ✅ |
| [Verify SSL](#verify-ssl) | `verify_ssl` | Boolean (`true` or `false`) | `true` | ❌ |
| [Watched Style](#watched-style) | `watched_style` | A valid style | `unique` | ❌ |
| [Unwatched Style](#unwatched-style) | `unwatched_style` | A valid style | `unique` | ❌ |
| [Filesize Limit](#filesize-limit) | `filesize_limit` | Any valid file size | - | ❌ |
| [YAML Syncing](#yaml-sync) | `sync` | A [sync configuration](https://github.com/CollinHeist/TitleCardMaker/wiki/YAML-Sync/) | - | ❌ |

<details><summary><h2>Jellyfin URL</h2></summary>

URL of Jellyfin to send API requests to, should include the port number (likely `8096`).

---

</details>

<details><summary><h2>Jellyfin API Key</h2></summary>

Jellyfinrequires an API key in order to validate requests from external services. This is required for TCM to function.

### Finding the API Key
1. Navigate to the Jellyfin web interface, and click the Gear icon in the top right corner

   <img width="386" src="https://user-images.githubusercontent.com/17693271/218292843-2bebb2e3-5f26-4b88-b0f6-b6d03e0a6c7b.png">
2. In the left sidebar, scroll to the bottom and select `Api Keys`

   <img width="259" src="https://user-images.githubusercontent.com/17693271/218292904-5bd67002-18f3-4de0-80ee-6abb877e5871.png">
3. Create a new API key

   <img width="590" src="https://user-images.githubusercontent.com/17693271/218292923-d6c6e50c-f34b-4772-9b30-a4ede9e12a73.png">
4. Give a descriptive name (like `TitleCardMaker`) and then hit `Ok`

   <img width="572" src="https://user-images.githubusercontent.com/17693271/218292949-c7c2c3f1-36c5-471e-b19c-994903497245.png">
5. Copy the created API key into your preferences file

   <img width="351" src="https://user-images.githubusercontent.com/17693271/218292984-49c44d48-4c42-430e-9f2f-de11ff470518.png">

---

</details>

<details><summary><h2>Emby Username</h2></summary>

A valid username is _required_ for TCM to query Jellyfin for a user's watch history, even if a non-default [style](#styles) is not being used. This username is only used to query an episode's watch status - loaded assets apply for _all_ users (i.e. title cards are visible to all users).

---

</details>

<details><summary><h2>Verify SSL</h2></summary>

By default, TCM will attempt to verify the security of the API requests made to Jellyfin. However, for some users running TCM or Jellyfinon machines without valid SSL certificates, this can result in communication failures. Disabling this setting can prevent those errors.

Disabling SSL verification does have marginal security risks, but given that TCM will likely be communicating with Jellyfininternally (local to your network), the real risk is quite low.

</details>

<details><summary><h2>Styles</h2></summary>

### Watched Style
Style of cards to create for all _watched_ episodes. Defaults to `unique`.

### Unwatched Style
Style of cards to create for all _unwatched_ episodes. If an episode's watch status cannot be determined, then the episode is assumed to be unwatched, and this style is used. Defaults to `unique`.

### Background
The Maker can use the watched status of an episode within Jellyfin to determine whether to modify the source image of the card (by applying a "style" to it) or not. The default style of `unique` is to use a unique, unmodified, image for each episode. These settings can each be changed globally (here), or [per-series](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#styles).

The style can be any combination of the _modifiers_ `unique`, `art`, `blur`, and `grayscale` - except `unique` and `art` cannot be combined. The order of the style does not matter (i.e. `art blur` is identical to `blur art`). A brief description of each possible modifier is listed below:

| Style | Description | Example |
| :---: | :---: | :---: |
| `art` | Use generic series backdrop art<sup>1</sup> for all episodes | <img src="https://user-images.githubusercontent.com/17693271/197928552-69ce171d-be36-410f-a235-5de965c2b0b2.jpg" width="250"> |
| `blur` | Apply a blurred effect to each image | <img src="https://user-images.githubusercontent.com/17693271/197928985-6520341d-69ca-4654-9d22-19a0c55b71b3.jpg" width="250"> |
| `grayscale` | Apply a grayscale (black & white) effect to each image | <img src="https://user-images.githubusercontent.com/17693271/197929161-19313223-8520-4e96-ab4f-dc94daac211f.jpg" width="250"> |
| `unique` | Use an unmodified unique image for each episode | <img src="https://user-images.githubusercontent.com/17693271/197929227-27acdfbf-880d-4b3d-aa85-6b1fe9fc294e.jpg" width="250"> | 

> <sup>1</sup> TCM will attempt to download backdrop art from [TMDb](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes), but any file located at `backdrop.jpg` in the local [source directory](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#source-directory) can be used.

These styles can be combined to compound their effects. For example, specifying a style of `blur grayscale` will apply a blurring _and_ grayscale effect to the source image. A showcase of all valid styles is shown below:

<details><summary>All Valid Styles</summary>

| Style | Example |
| :---: | :---: |
| `art` | <img src="https://user-images.githubusercontent.com/17693271/197928552-69ce171d-be36-410f-a235-5de965c2b0b2.jpg" width="200"> |
| `art blur` | <img src="https://user-images.githubusercontent.com/17693271/197928618-0a3fbda4-418b-4bd7-9a0f-f502a2021fbd.jpg" width="200"> |
| `art grayscale` | <img src="https://user-images.githubusercontent.com/17693271/197928750-adbd22cc-7f38-4e5a-ad3a-b097193c784c.jpg" width="200"> |
| `art blur grayscale` | <img src="https://user-images.githubusercontent.com/17693271/197928921-87d8e348-d976-4642-bdd1-9bfeeb017e95.jpg" width="200"> |
| `blur` | <img src="https://user-images.githubusercontent.com/17693271/197928985-6520341d-69ca-4654-9d22-19a0c55b71b3.jpg" width="200"> |
| `blur grayscale` | <img src="https://user-images.githubusercontent.com/17693271/197929071-26058604-6ec9-4553-ac67-fe733a1ce753.jpg" width="200"> |
| `blur unique` | _Same as `blur`_ |
| `blur grayscale unique` | _Same as `blur grayscale`_ |
| `grayscale` | <img src="https://user-images.githubusercontent.com/17693271/197929161-19313223-8520-4e96-ab4f-dc94daac211f.jpg" width="200"> |
| `grayscale unique` | _Same as `grayscale`_ |
| `unique` | <img src="https://user-images.githubusercontent.com/17693271/197929227-27acdfbf-880d-4b3d-aa85-6b1fe9fc294e.jpg" width="200"> |

</details>

---

### Changing the Watched Status
Every time the Maker is run, it checks the "spoil status" of the last-loaded card to see if it needs to be updated. This means that if a spoiler-free card was loaded and then the episode was watched within Jellyfin, the next time the Maker runs it will delete and remake the title card in a spoiler variant (unless the two styles are the same).

The Maker will also check the _type_ of spoiler-free card that's been loaded, so using `blur` and then switching to `art` will initiate a recreation of all the previously blurred cards.

---

</details>

<details><summary><h2>Filesize Limit</h2></summary>

> NOTE: Unlike Plex, Jellyfin does not enforce any hard limit on the file size of a single asset, and so this setting is disabled by default.

Limit on the file size of assets uploaded to Jellyfin. This applies to both title cards and season posters - and will reduce the size of your Jellyfinmetadata. This should be specified as `{digit} {unit}` - e.g. `10 MB`, `5000 KiB`, etc. The acceptable units are: `B`, `KB`, `KiB`, `MB`, `MiB`, `GB`, `GiB`, `TB`, and `TiB`.

When specified, the card will be created and stored in the original quality - even if it exceeds this file size limit. However, when the file is being uploaded to Jellyfin, it will be incrementally compressed until below this limit. If a file cannot be compressed below the limit, it will be logged and skipped.

---

</details>

<details><summary><h2>YAML Sync</h2></summary>

TitleCardMaker can automatically create/update [series YAML files](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files) so that cards can be created for series within Jellyfin _automatically_, without the need to add all series manually. This behavior is disabled by default.

This functionality is detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/YAML-Sync).

</details>