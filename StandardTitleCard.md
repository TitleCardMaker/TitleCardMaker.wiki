# Background
The default title card style based off Reddit user [/u/UniversalPolymath](https://www.reddit.com/user/UniversalPolymath)'s style. This is the most customizable card type, allowing modification to almost every aspect of the card.

This card type is used whenever `card_type` is specified as `standard`, `generic`, or `polymath`.

# Example
## Spoiler
<img src="https://user-images.githubusercontent.com/17693271/174455240-78bfb707-bfb6-4258-a6fa-ba0e2c0ca751.jpg" width="600"/>

## Blurred
<img src="https://user-images.githubusercontent.com/17693271/174455245-36f66b00-8b79-4e19-89d1-92ec4cf55faf.jpg" width="600">

# Valid `extras`
Below is a table of all valid series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) parsed by this card. These are described in greater detail [below](#customization).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `omit_gradient` | `false` | Whether to omit the gradient overlay from the card |
| `separator` | `•` | Character to separate season and episode text | 

# Customization
## Gradient Overlay
By default, this title card overlays a gradient on top of the source image so that the text is more legible on the card. This can be disabled via a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), like so:

```yaml
extras:
  omit_gradient: true
```

## Separator Character

The character between the season and episode text (a.k.a. the separator) can also be customized. By default, a `•` character is used. This can be changed as a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), like so:

```yaml
extras:
  separator: "-"
```

---

<details><summary><h1>Title Characteristics</h1></summary>

## Maximum Line Width
This card begins splitting titles at `32` characters. This was selected using the default font, and leaves a small side margin.

## Maximum Line Count
This card will split titles into *at most* `3` lines (unless [manually specified](https://github.com/CollinHeist/TitleCardMaker/wiki/Data-Files#title)). With the standard font, this takes up over half the image and looks quite messy, but is enough space for pretty long titles.

## Title Style
This card will split titles `bottom heavy`, meaning titles will be split such that they're longer at the bottom than the top. For example:

```
The One Where
Rachel's Sister Babysits
```

</details>
<details><summary><h1>Default Font</h1></summary>

## Font
The default font used for titles is `Sequel-Neue`, seen below:

<img src="https://user-images.githubusercontent.com/17693271/159142116-b15e1c95-f787-4519-bb2f-2c1c25b0fe2c.jpg" width="400"/>

> NOTE: This font's upper and lowercase characters are identical.

## Case
The default font case is `upper`.

## Color
The default font color is `#EBEBEB`.

## Replacements
The default font swaps the `[]` and `()` characters, and doesn't contain some commonly used title characters, so the following font replacements are used:

```yaml
replacements:
  "[": (
  "]": )
  "(": [
  ")": ]
  "―": "-" # Weird Unicode dash
  "…": "..."
  "“": '"'
```

</details>