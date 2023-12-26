# Background
Title cards styled to match Musikmann2000's style of posters (see [here](https://theposterdb.com/user/Musikmann2000) on TPDb). This card type is very similar to the [Standard](https://github.com/CollinHeist/TitleCardMaker/wiki/StandardTitleCard) type, but features a white border and different default font.

This card type is used whenever `card_type` is specified as `white border`, or `musikmann`.

# Example
## Spoiler
<img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/03c263b7-362d-4693-91d7-58250c99441b" width="50%"/>

## Blurred
<img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/6f3c5345-bef4-4597-b30d-a7118a6e8b6f" width="50%">

# Valid `extras`
Below is a table of all valid series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) parsed by this card. These are described in greater detail [below](#customization).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `border_color` | `white` | Color of the border |
| `episode_text_color` | _Matches font color_ | Color to utilize for the episode text |
| `episode_text_font_size` | `1.0` | Scalar to apply to the size of the episode text |
| `interword_spacing` | `0` | Adjustment to the spacing between words of the title text |
| `omit_gradient` | `false` | Whether to omit the gradient overlay from the card |
| `separator` | `-` | Character to separate the season and episode text |
| `stroke_color` | `black` | Custom color to use for the stroke on the title text |

# Customization
## Border Color
Despite the name, the border color _can_ be modified to something other than white. This can be any color (although it is not recommended to use transparency).

## Episode Text Color
The color of the episode text defaults to white, but can be adjusted via a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), for example:

```yaml
extras:
  episode_text_color: skyblue
```

## Episode Text Font Size
The size of the episode text can be adjusted via the episode_text_font_size extra. Values larger than 1.0 will increase the size of the text, and values smaller than 1.0 will decrease it.

## Interword Spacing
If you'd like to increase/reduce the interword spacing (especially when using a custom Font), this can be adjusted via a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), for example:

```yaml
extras:
  interword_spacing: 10
```

Positive values will _increase_ the spacing, negative _decrease_.

## Removing the Gradient Overlay
By default, this title card overlays a gradient on top of the source image so that the text is more legible on the card. This can be disabled via a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), for example:

```yaml
extras:
  omit_gradient: false
```

## Separator Character
The character between the season and episode text (a.k.a. the separator) can also be customized. By default, a `-` character is used. This can be changed as a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), for example:

```yaml
extras:
  separator: "•"
```

## Stroke Color
The color of the stroke to use for the title text. This defaults to black, but can be changed as a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), for example:

```yaml
extras:
  stroke_color: crimson
```