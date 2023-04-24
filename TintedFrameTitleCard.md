# Background
These cards feature a rectangular frame with blurred content on the outside, and unblurred content within. The frame itself is intersected by the title text, index (season/episode) text, and/or a logo at the top and bottoms.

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
| `top_element` | `title` | What to show at the top of the frame |
| `bottom_element` | `index` | Whether to show at the bottom of the frame |
| `episode_text_color` | `white` | Color to utilize for the episode text |
| `frame_color` | `white` | Color of the frame |
| `separator` | `-` | Character to separate the season and episode text (if enabled) |
| `logo` | - | Logo file to show on the bottom of the frame (if enabled) |

# Customization
## Top and Bottom Element
The element at the top and bottom of the frame can be adjusted. By default, `top_element` is `title` - meaning the title text will be written; while `bottom_element` is `index` - meaning the season/episode text will be written. These can be `title` to place the title text, `index` to place the season/episode text, `logo` (if a logo is also provided) to place a logo, or `omit` to place nothing.

> NOTE: The `top_element` and `bottom_element` cannot be the same (unless both are `omit`).

Examples of all possible combinations of these options are shown below (zoom in for detail):

| `top_element` (top) `bottom_element` (left) | `index` | `logo` | `omit` | `title` |
| ---: | :---: | :---: | :---: | :---: |
| `index` | N/A | <img src="https://user-images.githubusercontent.com/17693271/233873563-5b5c5a73-2d51-4226-b983-068ea0c4d889.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873592-a175f810-cfeb-4bb0-aeb7-395e72a0eaa1.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873302-4914dd2d-4e5f-42cf-9522-dd3b8bddadc9.jpg"> |
| `logo` | <img src="https://user-images.githubusercontent.com/17693271/233873614-828660ae-9c81-413e-89c2-3ce7269ceb81.jpg"> | N/A | <img src="https://user-images.githubusercontent.com/17693271/233873717-007a0ca8-0054-488b-a46a-340c790e6c5a.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873274-6c76837d-2402-4837-a779-1eed811197aa.jpg"> | <img src=""> |
| `omit` | <img src="https://user-images.githubusercontent.com/17693271/233873748-894b52b1-69ef-430d-8e10-599afba7d61a.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873242-41f3adc2-8445-4ab1-923d-998ec582fe7c.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873767-f58538d2-d4f1-492b-947d-fade8d242c5b.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873794-a849ea67-55ed-4981-a929-830c986058c8.jpg"> |
| `title` | <img src="https://user-images.githubusercontent.com/17693271/233873199-3c427023-9916-4c66-910d-8cee7fb62481.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873841-aba1a9a0-2fd7-40fd-a594-1d2d207583af.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873851-c29bef71-5d8e-4415-9e6a-d902761549bc.jpg"> | N/A |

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