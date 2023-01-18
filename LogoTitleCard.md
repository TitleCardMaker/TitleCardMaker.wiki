# Background
This card is practically identical to the [StandardTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/StandardTitleCard), with a few major differences:

- It does not use unique images for each card - instead using a logo to make all cards spoiler-free
- Supports customizing the background color
- Requires specific "extras" to work (see [details](#how-to-use)/[recommendation](#recommended-template) below)

This card type is used whenever `card_type` is specified as `logo`, or `reality tv`.

# Example
## Spoiler
<img src="https://user-images.githubusercontent.com/17693271/172227163-0ee4990a-b0a8-4dbd-91b3-3f57dfe6e732.jpg" width="600"/>

## Blurred
This card is inherently "spoiler-free" (beyond title spoilers), but still supports blurring the logo/background (if desired).

<img src="https://user-images.githubusercontent.com/17693271/174454935-25ac2ec5-b20a-4b84-91fc-75153ae91afe.jpg" width="600"/>

# Valid `extras`
Below is a table of all valid series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) parsed by this card. These are described in greater detail [below](#customization).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `logo` | - | (Required) Path to a logo file to utilize for the card |
| `background` | `#000000` | Background color to utilize for the card |
| `stroke_color` | `black` | Custom color to use for the stroke on the title text |
| `omit_gradient` | `true` | Whether to omit the gradient overlay from the card |
| `separator` | `•` | Character to separate season and episode text |

# How to Use
## Specification
This card uses the [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) data within a series YAML file. It is _required_ that a logo be provided, and optional to adjust the background to something other than black (the default).

This would look like the following:

```yaml
extras:
  logo:        # Some file goes here
  background:  # Optional color/hexcode goes here
```

## Example
The following example showcases _how_ to specify some logo file and a red background for the series of Survivor:

```yaml
series:
  Survivor:
    year: 2000
    card_type: reality tv
    extras:
      logo: ./source/Survivor (2000)/logo.png
      background: red  # Could also be a hex code like #FF0000
```

This card can also use a "variable" logo - i.e. one that is different for a given season/episode - if the logo filepath is specified as a "format", for example:

```yaml
series:
  Survivor:
    year: 2000
    card_type: reality tv
    extras:
      logo: "./source/Survivor (2000)/logo_season{season_number}.png"
```

This will use `logo_season1.png`, `logo_season2.png`, etc. depending on the episode's given season. You can also use `{episode_number}`. This is just an example - the exact naming of the file is completely up to you, and can use an episode's season or episode number.

## Recommended Template
To save yourself some typing, it's recommended to use a [template](https://github.com/CollinHeist/TitleCardMaker/wiki/Templates) for all series of this style. Below is an example:

```yaml
templates:
  reality-tv:
    year: <<year>>
    library: <<library>>
    card_type: reality tv
    extras:
      logo: ./source/<<title>> (<<year>>)/logo.png
      background: <<background>> 
```

Which could then be used/specified like so:

```yaml
series:
  Survivor:
    template: {name: reality-tv, year: 2000, library: TV, title: Survivor, background: black}
```

# Customization

<details><summary><h2>Changing the Background Color</h2></summary>

The background color to use for the title cards. This defaults to `black`, but can be changed as a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), like so:

```yaml
extras:
  background_color: skyblue
```

</details>

<details><summary><h2>Custom Stroke Color</h2></summary>

The color of the stroke to use for the title text. This defaults to `black`, but can be changed as a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), like so:

```yaml
extras:
  stroke_color: red
```

</details>

<details><summary><h2>Removing the Gradient Overlay</h2></summary>

By default, this title card does not overlay a gradient on top of the source image, as the uniform background color is typically quite legible. However, this can be enabled via a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), like so:

```yaml
extras:
  omit_gradient: false
```

</details>

<details><summary><h2>Separator Character</h2></summary>

The character between the season and episode text (a.k.a. the separator) can also be customized. By default, a `•` character is used. This can be changed as a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), like so:

```yaml
extras:
  separator: "-"
```

</details>

---

<details><summary><h1>Title Characteristics</h1></summary>

## Maximum Line Width
This card begins splitting titles at `32` characters. This was selected using the default font, and leaves a small side margin.

## Maximum Line Count
This card will split titles into *at most* `2` lines (unless [manually specified](https://github.com/CollinHeist/TitleCardMaker/wiki/Data-Files#title)). With the standard font, this stops the title just below where the logo can be placed.

## Title Style
This card will split titles `bottom heavy`, meaning titles will be split such that they're longer at the bottom than the top. For example:

```
The One Where
Rachel's Sister Babysits
```

---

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
```

---

</details>