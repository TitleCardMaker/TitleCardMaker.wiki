# Background
This is an optional YAML section for outlining how the Maker should interact with an instance of Plex. Cards are created and placed alongside video files inside a Plex library, but setting up these options allows the Maker to tell Plex to refresh a show's metadata, which pulls in those title cards (if Plex is configured correctly and the card filenames match the video filenames).

# Attributes
| Name | YAML Attribute | Allowed Values | Default Value | Required | 
| :---: | :---: | :---: | :---: | :---: |
| [Plex URL](#plex-url) | `url` | A valid Plex URL | - | :heavy_check_mark: |
| [Plex Token](#plex-token) | `token` | An X-Plex-Token | `N/A` | ❌ |

## Plex URL
URL of Plex to send API requests to, should include the port number (`32400`).

```yaml
plex:
  url: http://192.168.x.xx:32400
```

## Plex Token
Plex uses a "api key" of sorts for all API requests coming from _untrusted_ devices. If the device running the Maker is trusted, this option is not required, as Plex will ignore the value in all requests.

```yaml
plex:
  token: pz_PwygxkjXkz-_zjshdb
```

### Finding the X-Plex-Token
If the IP of the device running the Maker is untrusted and you do not already know your token, then follow the procedure listed [here](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/).

### Adding the Maker as a Trusted Device
If you would like to authenticate the maker's device so your internal requests do not need a token, then follow the procedure listed [here](https://support.plex.tv/articles/200890058-authentication-for-local-network-access/).

