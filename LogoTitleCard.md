# Background
This card is practically identical to the [StandardTitleCard](https://github.com/CollinHeist/TitleCardMaker/wiki/StandardTitleCard), with a few major differences:

- It does not use unique images for each card - instead using a logo to make all cards spoiler-free
  - This _can_ be changed - see [here](#adding-a-background-image).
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
| `use_background_image` | `false` | Whether to use a background image instead of solid color |
| `blur_only_image` | `false` | Whether to only blur the image (and not logo) if blurring |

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
  Survivor (2000):
    card_type: reality tv
    extras:
      logo: ./source/Survivor (2000)/logo.png
      background: red  # Could also be a hex code like #FF0000
```

This card can also use a "variable" logo - i.e. one that is different for a given season/episode - if the logo filepath is specified as a "format", for example:

```yaml
series:
  Survivor (2000):
    card_type: reality tv
    extras:
      logo: "./source/Survivor (2000)/logo_season{season_number}.png"
```

This will use `logo_season1.png`, `logo_season2.png`, etc. depending on the episode's given season. You can also use `{episode_number}`. This is just an example - the exact naming of the file is completely up to you, and can use an episode's season or episode number.

## Adding a Background Image
If you'd like to use a background image _instead_ of a solid background color, then the `use_background_image` extra must be `true`. In addition, it is recommended to use some [art style](https://github.com/CollinHeist/TitleCardMaker/wiki/Plex-Attributes#styles) so that TCM uses a series-wide `backdrop.jpg` backdrop art file _instead_ of the per-episode art.

For example, the following config uses a background image for all episodes, but for unwatched episodes only the image is blurred (not the logo):

```yaml
series:
  Survivor (2000):
    card_type: logo
    watched_style: art
    unwatched_style: art blur
    extras:
      logo: ./source/Survivor (2000)/logo.png
      use_background_image: true
      blur_only_image: true
```

This can be simplified with a Template - see below.

## Recommended Template
To save yourself some typing, it's recommended to use a [template](https://github.com/CollinHeist/TitleCardMaker/wiki/Templates) for all series of this style. 

### Background Color
```yaml
templates:
  reality-tv:
    library: <<library>>
    card_type: reality tv
    extras:
      logo: ./source/<<clean_title>> (<<year>>)/logo.png
      background: <<background>> 
    defaults:
      background: black
```

Which could then be specified like so:

```yaml
series:
  Survivor (2000):
    template: {name: reality-tv, library: TV}
```

### Background Image
```yaml
templates:
  reality-tv:
    library: <<library>>
    card_type: reality tv
    watched_style: art
    unwatched_style: art blur
    extras:
      logo: ./source/<<clean_title>> (<<year>>)/logo.png
      use_background_image: true
      blur_only_image: true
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

<details><summary><h2>Using a Background Image</h2></summary>

The use of a background image instead of a solid color can be enabled via the `use_background_image` series extra.

If blurring is enabled via a watched/unwatched style, by default, TCM will blur the background image _and_ logo - to change this so _only_ the image is blurred, set `blur_only_image` to `true`.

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