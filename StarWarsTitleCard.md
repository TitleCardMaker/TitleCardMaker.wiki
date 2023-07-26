# Background
This style of title card is based off Reddit user [/u/Olivier_286](https://www.reddit.com/user/Olivier_286)'s style. Although it is referred to as the "star wars" card style, there is nothing preventing you from using it for any series.

This card is used whenever `card_type` is specified as `star wars`.

# Example
## Spoiler
<img src="https://user-images.githubusercontent.com/17693271/174455340-8e719427-f031-40c4-a1e8-38fda48d8b23.jpg" width="600"/>

## Blurred
<img src="https://user-images.githubusercontent.com/17693271/174455335-e9e8fa1f-1f51-433f-8f18-8483b062c113.jpg" width="600"/>

# Valid `extras`
Below is a table of all valid series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) parsed by this card. These are described in greater detail [below](#customization).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `episode_text_color` | `#AB8630` | Custom color to use for the episode text |

# Customization
## Episode Text Color

The color of the episode text above the title text. By default, this is the "Star Wars" gold to match the title text, but can be changed by specifying this.

<details><summary>Example</summary>

The following example changes the episode text color to `crimson`.

```yaml
series:
  The Mandalorian (2018):
    card_type: star wars
    extras:
      episode_text_color: crimson
```

</details>