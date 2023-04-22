# Background
These cards feature a rectangular frame with blurred content on the outside, and unblurred content within. The frame itself is intersected by the title text on top of the image; and on the bottom with a logo or season/episode text.

This card type is used whenever `card_type` is specified as `tinted frame`, or `blurred border`.

# Example
## Spoiler
<img src="https://user-images.githubusercontent.com/17693271/233257029-8b17ce2e-01ea-4ae3-bc73-54e152be4d31.jpg" width="50%"/>

## Blurred
<img src="https://user-images.githubusercontent.com/17693271/233810456-f368fcbf-3ecc-4e90-9d1f-5761a979982e.jpg" width="50%">

# Valid `extras`
Below is a table of all valid series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) parsed by this card. These are described in greater detail [below](#customization).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `bottom_element` | `text` | Whether to show a logo, text, or nothing on the bottom of the frame |
| `episode_text_color` | `white` | Color to utilize for the episode text |
| `frame_color` | `white` | Color of the frame |
| `separator` | `-` | Character to separate the season and episode text (if enabled) |
| `logo` | - | Logo file to show on the bottom of the frame (if enabled) |

# Customization
## Bottom Element
The element at the bottom of the frame can be adjusted as well. By default, this element is `text` - meaning the season/episode text will be written here. This can also be `logo`, which (if a logo is also provided) will place a logo _instead_ of the text; or `omit` in which nothing will be placed.

An example of `bottom_element: text`, `bottom_element: logo`, and `bottom_element: omit` is shown below (in order):

<img src="https://user-images.githubusercontent.com/17693271/233257029-8b17ce2e-01ea-4ae3-bc73-54e152be4d31.jpg" width="33%"/> <img src="https://user-images.githubusercontent.com/17693271/233810882-cb9bdff7-ce36-48fa-8225-6b6e06555bf5.jpg" width="33%"/><img src="https://user-images.githubusercontent.com/17693271/233810908-b53ffaac-fb42-4c45-a775-5339d234c8ee.jpg" width="33%"/>

## Episode Text Color
The color of the episode text defaults to `white`, but can be adjusted via a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), like so:

```yaml
extras:
  episode_text_color: skyblue
```

This option is only applicable if the `bottom_element` extra is `text` (which is the default behavior).

## Separator Character
The character between the season and episode text (a.k.a. the separator) can also be customized. By default, a `-` character is used. This can be changed as a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), like so:

```yaml
extras:
  separator: "•"
```

## Frame Color
The color of the frame defaults to `white`, but can be adjusted via a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), like so:

```yaml
extras:
  frame_color: skyblue
```

## Logo File
The path to the logo file to place at the bottom of the frame, if `bottom_element` is `logo`.