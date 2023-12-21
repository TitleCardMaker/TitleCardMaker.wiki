# Background
Cards of this style feature a solid-color banner at the bottom of the image,
with all text directly on top of or within the banner. The banner and text can
be recolored and resized.

This card type is used whenever `card_type` is specified as `banner`.

# Example
## Spoiler
<img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/384915b9-cd0c-4e0d-90dc-4b3194c7d4a1" width="50%">

## Blurred
<img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/9ac7ce92-4e4c-471c-b2e4-6b120cbd7569" width="50%">

# Valid `extras`
Below is a table of all valid series
[extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras)
parsed by this card. These are described in greater detail [below](#customization).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `alternate_color` | `black` | Color of the text that appears in the banner |
| `banner_color` | _Matches font color_ | Color of the banner |
| `banner_height` | `185` | How many pixels high the banner is |
| `episode_text_font_size` | `1.0` | Scalar of the size of the episode text |
| `hide_banner` | `false` | Whether to hide the banner completely |
| `x_offset` | `50` | How far from the edge the text should appear |

# Customization
## Alternate Color
The color of the the text that appears on top of the banner can be adjusted with
the `alternate_color` extra. This defaults to `black`.

<details><summary>Example</summary>

The following example showcases an alternate color of `crimson`.

```yaml
series:
  The Wire (2002):
    card_type: banner
    extras:
      alternate_color: crimson
```

Which produces Cards like:

<img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/66a5cbd0-a68e-4513-bd2f-3c5ec60dd301" width="50%">

</details>

## Banner Color

The color of the banner itself can be adjusted with the `banner_color` extra. By
default this matches the font.

## Banner Height
The height of the banner can be adjusted with the `banner_height` extra. By
default this is `185` pixels.

## Episode Text Font Size
The size of the episode text can be adjusted via the episode_text_font_size
extra. Values larger than 1.0 will increase the size of the text, and values
smaller than 1.0 will decrease it.

## Banner Toggle
Whether to hide the banner completely. Default value is `false`.

## Horizontal Offset
The distance at which text is offset from the side of the card. By default, this
is `50` pixels.
