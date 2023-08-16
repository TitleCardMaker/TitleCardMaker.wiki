# Background
Title Cards stylized after classic Comic Book pages. These cards feature two prominent "banners" at the top and bottom of the card, one for the season / episode (index) text, the other for the title text. Practically all aspects of these banners can be customized.

This card type is used whenever `card_type` is specified as `comic book`.

# Example
## Spoiler
<img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/c5f34e46-ec3b-44a9-a563-b9a24db8cd1a" width="50%"/>

## Blurred
<img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/bc9a7e52-c615-4f8b-8829-c9acec1df719" width="50%">

# Valid `extras`
Below is a table of all valid series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) parsed by this card. These are described in greater detail [below](#customization).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `episode_text_color` | `black` | Color of the season and episode text |
| `index_text_position` | `left` | Where (on the top of the image) to place the index text |
| `text_box_fill_color` | `white` | Fill color of the text boxes |
| `text_box_edge_color` | _Font color_ | Color of the edges of the text boxes |
| `title_text_rotation_angle` | `-4.0` | Angle of the (bottom) title text and banner |
| `index_text_rotation_angle` | `-4.0` | Angle of the (top) index text and banner |
| `banner_fill_color` | `rgba(235,73,69,0.6)` | Fill color of both banners |
| `title_banner_shift` | `0` | Additional vertical shift to apply to the (bottom) title banner |
| `index_banner_shift` | `0` | Additional vertical shift to apply to the (top) index banner |
| `hide_title_banner` | `false` | Whether to hide the (bottom) title banner |
| `hide_index_banner` | `false` | Whether to hide the (top) index banner |

# Customization
## Episode Text Color
Color of the episode text (the text that appears at the _top_ of the Card).

## Index Text Position
The position of the index / episode text (at the top of the card). This defaults to `left`, but can be set to either `left`, `middle`, or `right`. See below for an example of each.

> NOTE: It is important to note that the angle of the index text banner does __not__ change when this is adjusted to something other than the default - it is recommended to change the rotation via the `index_text_rotation_angle` extra.

<details><summary>Examples</summary>

| `index_text_position` | `left` | `middle` | `right` | 
| --- | --- | --- | --- |
| Example | <img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/c5f34e46-ec3b-44a9-a563-b9a24db8cd1a"/> | <img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/0b87a122-44ae-43fa-8e4d-0b5da118d1d1"/> | <img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/b3ef2a2f-dc52-4ff4-8c11-db50b98c9d40"/> |

The effects of not changing the banner rotation angle are clearly evident in the middle/right images.

</details>

## Text Box Fill Color
...