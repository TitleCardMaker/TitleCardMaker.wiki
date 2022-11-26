# Background
This style of title card is based off Reddit user [/u/Olivier_286](https://www.reddit.com/user/Olivier_286)'s style. This card is structurally very similar to the [StarWarsTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/StarWarsTitleCard), except it allows for custom fonts and does not feature the star gradient overlay.

This card type is used whenever `card_type` is specified as `olivier` or `ishalioh`.

# Example
## Spoiler
<img src="https://user-images.githubusercontent.com/17693271/185722017-4ddeda3c-a2c5-4099-a29f-ff15e3819683.jpg" width="600"/>

## Blurred
<img src="https://user-images.githubusercontent.com/17693271/185722018-a9b50b29-6cc8-4f2c-bbcc-69d034791eac.jpg" width="600">

# Valid `extras`
Below is a table of all valid series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) parsed by this card. These are described in greater detail [below](#customization).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `episode_text_color` | `white` | Color to utilize for the episode text |

# How to use
## Specification
This card uses the [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) data within a series YAML file. It is optional to adjust the color of the episode text (the `EPISODE ONE` text) to something other than `white`.

### Example 
The following example showcases how to change the episode text color to match the font color:

```yaml
series:
  I Am Groot (2022):
    card_type: olivier
    font:
      color: rgb(115, 207, 62)
    extras:
      episode_text_color: rgb(115, 207, 62)
```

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