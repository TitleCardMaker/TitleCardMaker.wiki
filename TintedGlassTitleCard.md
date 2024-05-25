# Background
This style of title card is based off Reddit user [/u/RaceDebriefF1](https://www.reddit.com/user/RaceDebriefF1)'s style of title cards created for [Lucky! (2022)](https://www.reddit.com/r/PlexTitleCards/comments/zyfi8u/). Cards in this style have a darkened and blurred rounded rectangle in the area behind the title and episode text.

This card type is used whenever `card_type` is specified as `tinted glass`, or `sherlock`.

# Example
## Spoiler
<img src="https://user-images.githubusercontent.com/17693271/215373586-c47a9c4f-c0fb-4324-9ba3-38eba64c3b8a.jpg" width="50%"/>

## Blurred
<img src="https://user-images.githubusercontent.com/17693271/215373677-576d0798-064e-4075-895d-cae77a41affa.jpg" width="50%">

# Valid `extras`
Below is a table of all valid series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) parsed by this card. These are described in greater detail [below](#customization).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `episode_text_color` | `SlateGray1` | Color to utilize for the episode text |
| `episode_text_position` | `center` | Alignment for the episode text |
| `box_adjustments` | `0 0 0 0` | Pixel spacing adjustments to apply to the bounds of the bounding box |
| `glass_color` | `rgba(25, 25, 25, 0.7)` | Color of the "glass" box |
| `rounding_radius` | `40` | How round to make the title text glass rectangle |
| `vertical_adjustment` | `0` | Vertical adjustment for the glass and text |

# Customization
## Episode Text Color
The color of the episode text (e.g. `WHITE COLLAR | S5 E1`) defaults to `SlateGray1`, but can be adjusted via a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), like so:

```yaml
extras:
  episode_text_color: skyblue
```

## Episode Text Position
The position of the episode text (e.g. `WHITE COLLAR | S5 E1`) defaults to being centered in the middle of the image, but this position can be adjusted via a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) - the valid options are `left`, `center`, and `right. These alignments are relative to the bounds of the _title textbox_, see the examples below.

<details><summary>Example Episode Text Positions</summary>

<img src="https://user-images.githubusercontent.com/17693271/214649165-e1196189-7709-488f-bb2d-dc375ebbf034.jpg" width="33%"/> <img src="https://user-images.githubusercontent.com/17693271/213939060-eb1296d4-740f-43b8-8c6c-ca6fee49b9c0.png" width="33%"/> <img src="https://user-images.githubusercontent.com/17693271/214649307-87e1ce89-3533-4c7f-8179-b71cc3104542.jpg" width="33%"/>

</details>

## Box Adjustments
If you'd like to adjust the dimensions of the bounding box to either appear further/closer to your title text (especially when using a [custom font](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Fonts)), then the `box_adjustments` series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) can be used to individually adjust the boundaries of each of the box's faces.

This is specified in clockwise order, like so `{top} {right} {bottom} {left}`, with positive values meaning a larger face, and negative ones being smaller - for example:

```yaml
series:
  White Collar (2008):
    card_type: tinted glass
    extras:
      box_adjustments: -20 10 -5 0
```

This will move the top of the box 20 pixels in (towards the title), the right side 10 pixels out (away from the title), the bottom side in 5 pixels (towards the title), and does not adjust the left side.

## Glass Color
The color of the glass which appears behind the title and episode text can be adjusted via the `glass_color` extra. It is recommended to specify a value with some transparency (the `0.7` in the default value of `rgba(25, 25, 25, 0.7)` meaning 70% opaque, 30% transparent) so the "glass" effect is preserved.