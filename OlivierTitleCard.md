# Background
This style of title card is based off Reddit user [/u/Olivier_286](https://www.reddit.com/user/Olivier_286)'s style. This card is structurally very similar to the [StarWarsTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/StarWarsTitleCard), except it allows for custom fonts and does not feature the star gradient overlay.

This card type is used whenever `card_type` is specified as `olivier` or `ishalioh`.

# Example
## Spoiler
<img src="https://user-images.githubusercontent.com/17693271/212500009-067f14ff-4f48-4f75-bacd-7311a9aba716.jpg" width="600"/>

## Blurred
<img src="https://user-images.githubusercontent.com/17693271/212500025-904bb504-c07d-4ec3-8e5e-6b5cdfc694c6.jpg" width="600">

# Valid `extras`
Below is a table of all valid series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) parsed by this card. These are described in greater detail [below](#customization).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `episode_text_color` | `white` | Color to utilize for the episode text |
| `episode_text_vertical_shift` | `0` | Additional vertical shift to apply to the episode text |
| `stroke_color` | `black` | Custom color to use for the stroke on the title text |

# Customization
## Custom Episode Text Color
The color of the episode text (e.g. `EPISODE ONE`) defaults to `white`, but can be adjusted via a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras). 

<details><summary>Example</summary>

```yaml
series:
  I Am Groot (2022):
    card_type: olivier
    font:
      color: rgb(115, 207, 62)
      file: ./fonts/P22 Koch W00 Neuland.ttf
    extras:
      episode_text_color: rgb(115, 207, 62)
```

This example will produce cards like this:

<img src="https://user-images.githubusercontent.com/17693271/212500148-9b1c9b41-bec4-4365-acbb-191768a5c7e4.jpg" width="600"/>

</details>

## Episode Text Vertical Shift
The `episode_text_vertical_shift` extra can be used to shift the episode text vertically up or down.

## Custom Stroke Color
The color of the stroke to use for the title text. This defaults to black, but can be changed as a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras). See the example below:

<details><summary>Example</summary>

```yaml
Pokémon (1997):
  card_type: olivier
  font:
    case: source
    color: rgb(247,205,70)
    file: ./fonts/Pokemon Solid.ttf
    stroke_width: 250%
  extras:
    stroke_color: rgb(64,107,175)
```


This example will use a custom blue stroke color, producing cards like this:

<img src="https://user-images.githubusercontent.com/17693271/212499968-2880ce51-6607-48c7-898e-8544741e41ac.jpg" width="600"/>

</details>

---

<details><summary><h1>Title Characteristics</h1></summary>

## Maximum Line Width
This card begins splitting titles at `26` characters. This was selected using the default font, and leaves a small side margin.

## Maximum Line Count
This card will split titles into *at most* `5` lines (unless [manually specified](https://github.com/CollinHeist/TitleCardMaker/wiki/Data-Files#title)). With the standard font, this takes up over half the image and looks quite messy, but is enough space for pretty long titles.

## Title Style
This card will split titles `bottom heavy`, meaning titles will be split such that they're longer at the bottom than the top. For example:

```
The One Where
Rachel's Sister Babysits
```

</details>
<details><summary><h1>Font Characteristics</h1></summary>

## Font
The default font used for titles is `Montserrat-Bold`, seen below:

<img src="https://user-images.githubusercontent.com/17693271/185721893-b8a34784-2f1a-4bb0-8a56-f7ec9131c813.jpg" width="400"/>

> NOTE: This font's upper and lowercase characters are identical.

## Case
The default font case is `upper`.

## Color
The default font color is `white`.

## Replacements
The default font does not use any font replacements.

</details>