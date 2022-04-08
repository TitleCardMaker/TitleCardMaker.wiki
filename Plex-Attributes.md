# Background
This is an optional YAML section for outlining how the Maker should interact with an instance of Plex. Cards are created and placed alongside video files inside a Plex library, but setting up these options allows the Maker to tell Plex to refresh a show's metadata, which pulls in those title cards (if Plex is [configured correctly](#configuring-plex-to-use-local-assets) and the card filenames **exactly match the video filenames**).

# Configuring Plex to Use Local Assets
The first step is to prioritize local media assets for your Plex Server:

1. Within Plex, go to `Settings` (the wrench in the top right corner)
2. Under the `SETTINGS` section, select `Agents` from the sidebar
3. Open the `Shows` tab
4. Ensure `Local Media Assets (TV)` is enabled (checkbox), and at the top of the list

The next step is to enable local assets for your library. These steps should be repeated for each library the Maker will be creating cards for.

1. From the Plex home screen, click the 3 dots next to your TV Shows library
2. Select `Manage Library`, then `Edit...`
3. Open the `Advanced` tab
4. Scroll about half-way down, and enable `Use local assets` for the library
5. Click `SAVE CHANGES`

# How the Maker Automatically Imports Cards
Once local media assets are enabled, when the Maker creates cards whose filenames are the same as their corresponding episode media files, these cards will be "preferred" by Plex as the title cards (over the defaults). However, in order to "force" Plex to refresh these, the Maker will refresh the show's entire Metadata whenever a new card is created for that show.

If a card isn't being pulled in properly, you can always "Edit" the episode and manually select the title card file, or by viewing the episode itself (not the show or season), Plex will refresh the title card from what's on file.

# Complete Example
```yaml
plex:
  url: http://192.168.0.1:32400/
  token: abz_frd-lgjanzlajkjg
```

# Attributes
| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Plex URL](#plex-url) | `url` | A valid Plex URL | - | :heavy_check_mark: |
| [Plex Token](#plex-token) | `token` | An X-Plex-Token | `N/A` | ❌ |

## Plex URL
URL of Plex to send API requests to, should include the port number (`32400`).

## Plex Token
Plex uses a "api key" of sorts for all API requests coming from _untrusted_ devices. If the device running the Maker is trusted, this option is not required, as Plex will ignore the value in all requests.

### Finding the X-Plex-Token
If the IP of the device running the Maker is untrusted and you do not already know your token, then follow the procedure listed [here](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/).

### Adding the Maker as a Trusted Device
If you would like to authenticate the maker's device so your internal requests do not need a token, then follow the procedure listed [here](https://support.plex.tv/articles/200890058-authentication-for-local-network-access/).

