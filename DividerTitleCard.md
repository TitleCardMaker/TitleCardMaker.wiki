# Background
This style of title card is similar to the Anime title card (they have the same font), but features a vertical divider separating the title and index (season/episode) text. This card also allows the text to be positioned at various points around the title card

This card type is used whenever `card_type` is specified as `divider`.

# Example
## Spoiler
<img src="https://user-images.githubusercontent.com/17693271/232378485-a9a737dc-9faf-47c2-b639-7df3d3ffb194.jpg" width="50%"/>

## Blurred
<img src="https://user-images.githubusercontent.com/17693271/233876230-9f1eb12e-4bd0-497e-9643-257bd003313a.png" width="50%">

# Valid `extras`
Below is a table of all valid series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) parsed by this card. These are described in greater detail [below](#customization).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `stroke_color` | `black` | Stroke color behind the text |
| `title_text_position` | `left` | Which side the title text should be positioned |
| `text_position` | `lower right` | Where on the image all the text should be positioned |
| `divider_color` | _Matches Font color_ | Color of the divider bar |
| `text_gravity` | _Depends_ | Text alignment of the non-title text |

# Customization
## Custom Stroke Color
This card does not use a "traditional" stroke effect (and because of this the `stroke_width` font effect does not affect this card), instead using a blurred drop shadow to emulate a stroke effect. The color of this effect defaults to `black`, but can be changed as a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras). See the example below.

<details><summary>Example</summary>

```yaml
extras:
  stroke_color: crimson
```

<img src="https://user-images.githubusercontent.com/17693271/233875598-3b57d1af-fcbb-4026-859d-4158a537bdd9.jpg" width="50%">

</details>

## Divider Color
By default, the divider will be colored to match the color of the text. You can override this with the `divider_color` series extra. See the example below.

<details><summary>Example</summary>

```yaml
extras:
  divider_color: crimson
```

<img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/8d6497e5-f3f4-4d76-9028-a926ff667431" width="50%">

</details>

## Text Positions
This card allows for two types of text re-positioning via series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras). Which side of the text the title appears on can be adjusted via `title_text_position`, and where all text appears on the overall image is adjusted via `text_position`.

### Title Text
By default, `title_text_position` is `left`, meaning the text appears on the left (relative to the index text). This can be either `left` or `right`. An example of both is shown below.

<details><summary>Example</summary>

The showcased example card uses `title_text_position: left`, the following is `title_text_position: right`.

<img src="https://user-images.githubusercontent.com/17693271/233875791-0388695f-8159-4b6e-b5da-58c30e9a7352.jpg" width="50%">

</details>

### All Text
By default, the `text_position` is `lower right`, meaning all text appears in the lower right of the image. This can be either `upper left`, `upper right`, `right`, `lower right`, `lower left`, or `left`. An example of each is shown below.

<details><summary>Example</summary>

The following images show `text_position` of `upper left`, `upper right`, `right`, `lower right`, `lower left`, or `left` (in order).

<img alt="upper left" width="33%" src="https://user-images.githubusercontent.com/17693271/233875996-c22c5836-bfae-4599-ba65-1ef5222dd857.jpg"> <img alt="upper right" width="33%" src="https://user-images.githubusercontent.com/17693271/233876011-9af310e1-73ef-46c0-beb7-ac803d09ed7b.jpg"> <img alt="right" width="33%" src="https://user-images.githubusercontent.com/17693271/233876031-4faf4772-3d10-4131-a2c6-7f1333976c7b.jpg"> <img alt="lower right" width="33%" src="https://user-images.githubusercontent.com/17693271/233876063-f17e0835-d166-4440-9396-3544ca483ec1.jpg"> <img alt="lower left" width="33%" src="https://user-images.githubusercontent.com/17693271/233876079-9a082854-3fb7-4beb-962d-e3ca78eb9128.jpg"> <img alt="left" width="33%" src="https://user-images.githubusercontent.com/17693271/233876102-fbe6ef8e-a869-48fb-b24f-58c782e8f196.jpg">

</details>

## Text Gravity
By default, the index text will be aligned towards the divider - meaning west if on the right-side of the divider, and east if on the left. If you'd like to modify this, the `text_gravity` extra can be set.

This can be either `east` or `west`. A comparison of `west` and `east` is shown below:

<img src="https://user-images.githubusercontent.com/17693271/232378485-a9a737dc-9faf-47c2-b639-7df3d3ffb194.jpg" width="48%"/> <img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/48ef5c83-a8e3-4205-be94-979eb6444563" width="48%"/>
