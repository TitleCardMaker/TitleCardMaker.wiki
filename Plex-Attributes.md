# Background
This is an optional YAML section for outlining how the Maker should interact with an instance of Plex. Cards are created and placed alongside video files inside a Plex library, but setting up these options allows the Maker to directly set the title cards within Plex.

# Complete Example
```yaml
plex:
  url: http://192.168.0.1:32400/
  token: pz_fZwxW-ygxaac-t_Pw
  unwatched: blur
```

# Attributes
| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Plex URL](#plex-url) | `url` | A valid Plex URL | - | :heavy_check_mark: |
| [Plex Token](#plex-token) | `token` | An X-Plex-Token | `N/A` | ❌<sup>1</sup> |
| [Unwatched Action](#unwatched-action) | `unwatched` | Either `ignore`, `art`, `art_all`, `blur`, or `blur_all`<sup>2</sup> | `ignore` | ❌ |

> <sup>1</sup> A Plex token is only not required if the device running the Maker is a _trusted device_.

> <sup>2</sup> Spaces _can_ be used in place of underscores, so `art all`, and `blur all` are valid.

## Plex URL
URL of Plex to send API requests to, should include the port number (`32400`).

## Plex Token
Plex uses a "api key" of sorts for all API requests coming from _untrusted_ devices. If the device running the Maker is trusted, this option is not required, as Plex will ignore the value in all requests.

### Finding the X-Plex-Token
If the IP of the device running the Maker is untrusted and you do not already know your token, then follow the procedure listed [here](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/).

### Adding the Maker as a Trusted Device
If you would like to authenticate the Maker's device so your internal requests do not need a token, then follow the procedure listed [here](https://support.plex.tv/articles/200890058-authentication-for-local-network-access/).

## Unwatched Action
The Maker can use the watched status of an episode within Plex to determine whether to create a "spoiler" card or not. The default behavior of `ignore` is to create a "spoiler" card independent of whether you've watched the episode on Plex or not, but this can be changed globally or [per-series]().

Below is a summary of the available options:

| Value | Description | Example |
| :---: | :---: | :---: |
| `ignore` | Ignore the watch status of all episodes | <img src="https://user-images.githubusercontent.com/17693271/167311512-f9ca7cf2-4160-4c0d-adba-8c3828c48106.jpg" width="250"/> |
| `art` | Use generic series backdrop art<sup>1</sup> for unwatched episode | <img src="https://user-images.githubusercontent.com/17693271/165416492-53f01b01-10e7-4f2d-85e4-f17887e165c4.jpg" width="250"/> |
| `art_all` | Use generic series backdrop art<sup>1</sup> for _all_ episodes, watched and unwatched | _See above_ |
| `blur` | Apply a blurring effect to the source images for unwatched episodes | <img src="https://user-images.githubusercontent.com/17693271/165417494-5b5d06c7-e0b4-49d3-abd7-8cb13756ca70.jpg" width="250"/> |
| `blur_all` | Apply a blurring effect to the source images for _all_ episodes, watched and unwatched | _See above_ |

> <sup>1</sup> Backdrop art will attempt to be downloaded from [TMDb](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes), but any file located at `backdrop.jpg` in the local [source directory](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#source-directory) can be used.

### Changing the Watched Status
Every time the Maker is run, it checks the "spoil status" of the last-loaded card to see if it needs to be updated. This means that if a spoiler-free card was loaded and then the episode was watched within Plex, the next time the Maker runs it will delete and remake the title card in a spoiler variant (unless `art_all` or `blur_all` is the specified unwatched action).

The Maker will also check the _type_ of spoiler-free card that's been loaded, so using `blur` and then switching to `art` will initiate a recreation of all the previously blurred cards.