# Background
These cards feature a rectangular frame with blurred content on the outside, and unblurred content within. The frame itself is intersected by the title text, index (season/episode) text, and/or a logo at the top and bottoms.

This card type is used whenever `card_type` is specified as `tinted frame`, or `blurred border`.

# Example
## Spoiler
<img src="https://user-images.githubusercontent.com/17693271/233257029-8b17ce2e-01ea-4ae3-bc73-54e152be4d31.jpg" width="50%">

## Blurred
<img src="https://user-images.githubusercontent.com/17693271/233810456-f368fcbf-3ecc-4e90-9d1f-5761a979982e.jpg" width="50%">

# Mask Images
This card will also automatically search for "mask" images when creating cards. These mask images are be applied _after_ the text, frame, and logo are drawn on the card. This can be used to give the appearance of a part of the image extending _beyond_ the frame itself. For example:

<img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/a388d9fe-284e-4116-9617-9fc2d4968896" width="50%">

The applied mask image is search for under the name of `{filename}-mask.png` - e.g. `s1e1-mask.png` - in the source directory. 

<details><summary>Example Mask Image</summary>

The above example image uses the following mask:

<img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/ae5be2b2-20df-4c10-a5f9-dc9d43655ca6" width="50%">

</details>

# Valid `extras`
Below is a table of all valid series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) parsed by this card. These are described in greater detail [below](#customization).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `top_element` | `title` | What to show at the top of the frame |
| `middle_element` | `omit` | Whether to show the logo or nothing in the middle of the frame |
| `bottom_element` | `index` | Whether to show at the bottom of the frame |
| `episode_text_color` | _Matches font color_ | Color to utilize for the episode text |
| `episode_text_font` | _Default_ | Font file to use for the episode text |
| `episode_text_font_size` | `1.0` | Scalar of the size of the episode text |
| `episode_text_vertical_shift` | `0` | How many pixels to vertically shift the episode text |
| `frame_color` | _Matches font color_ | Color of the frame |
| `frame_width` | `3` | How many pixels thick the frame is |
| `separator` | `-` | Character to separate the season and episode text (if enabled) |
| `logo` | - | Logo file to show on the bottom of the frame (if enabled) |
| `logo_size` | `1.0` | Scalar of the size of the logo (if enabled) |
| `logo_vertical_shift` | `0` | How many pixels to vertically shift the logo (if provided) |
| `blur_edges` | `true` | Whether to blue the edges beyond the Frame |
| `shadow_color` | `black` | Color of the drop shadows |

# Customization
## Top and Bottom Element
The element at the top and bottom of the frame can be adjusted. By default, `top_element` is `title` - meaning the title text will be written; while `bottom_element` is `index` - meaning the season/episode text will be written. These can be `title` to place the title text, `index` to place the season/episode text, `logo` (if a logo is also provided) to place a logo, or `omit` to place nothing.

> NOTE: The `top_element`, `middle_element`, and `bottom_element` cannot be the same (unless all are `omit`).

Examples of all possible combinations of these options are shown below (zoom in for detail):

| `top_element` (top) `bottom_element` (left) | `index` | `logo` | `omit` | `title` |
| ---: | :---: | :---: | :---: | :---: |
| `index` | N/A | <img src="https://user-images.githubusercontent.com/17693271/233873563-5b5c5a73-2d51-4226-b983-068ea0c4d889.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873592-a175f810-cfeb-4bb0-aeb7-395e72a0eaa1.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873302-4914dd2d-4e5f-42cf-9522-dd3b8bddadc9.jpg"> |
| `logo` | <img src="https://user-images.githubusercontent.com/17693271/233873614-828660ae-9c81-413e-89c2-3ce7269ceb81.jpg"> | N/A | <img src="https://user-images.githubusercontent.com/17693271/233873717-007a0ca8-0054-488b-a46a-340c790e6c5a.jpg"> | <img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/d7529475-432e-43e1-b16f-ce4fa945d9d9"> |
| `omit` | <img src="https://user-images.githubusercontent.com/17693271/233873748-894b52b1-69ef-430d-8e10-599afba7d61a.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873242-41f3adc2-8445-4ab1-923d-998ec582fe7c.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873767-f58538d2-d4f1-492b-947d-fade8d242c5b.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873794-a849ea67-55ed-4981-a929-830c986058c8.jpg"> |
| `title` | <img src="https://user-images.githubusercontent.com/17693271/233873199-3c427023-9916-4c66-910d-8cee7fb62481.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873841-aba1a9a0-2fd7-40fd-a594-1d2d207583af.jpg"> | <img src="https://user-images.githubusercontent.com/17693271/233873851-c29bef71-5d8e-4415-9e6a-d902761549bc.jpg"> | N/A |

## Middle Element
The element in the middle of the frame can be adjusted to display an enlarged logo. This can be given as `logo` (if a logo is also provided) to place a logo, or `omit` to place nothing. This works particularly well with blurred cards, for example:

<img src="https://user-images.githubusercontent.com/17693271/243234027-6f1045d0-6b15-49cc-aceb-ace5e8d69db4.jpg" width="400"/>

## Episode Text Color
The color of the episode text defaults to match the title font color, but can be adjusted via a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), like so:

```yaml
extras:
  episode_text_color: skyblue
```

This option is only applicable if the `top_element` or `bottom_element` extra is `index` (which is the default behavior).

## Separator Character
The character between the season and episode text (a.k.a. the separator) can also be customized. By default, a `-` character is used. This can be changed as a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), like so:

```yaml
extras:
  separator: "•"
```

## Frame Color
The color of the episode text defaults to match the title font color, but can be adjusted via a series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras), like so:

```yaml
extras:
  frame_color: skyblue
```

## Logo File
The path to the logo file to place at the bottom of the frame, if the top, middle, or bottom element is `logo`. This can be specified as a variable logo that depends on the season and episode number. 

<details><summary>Examples</summary>

The following example adds a logo to the top element of the image:

```yaml
extras
  top_element: logo
  logo: ./source/What We Do in the Shadows (2019)/logo.png
```

The following example adds a logo unique to each season in the center of the image:

```yaml
extras:
  middle_element: logo
  logo: ./source/What We Do in the Shadows (2019)/logo_season{season_number}.png
```

</details>

## Logo Size
Size to scale the logo by. This can be less than 1.0 to _shrink_ the logo, and greater than 1.0 to _enlarge_ the logo. This applies if the logo is the the top, middle, or bottom element.

For example, this scales the logo to 115% of the original size:

```yaml
extras:
  top_element: logo
  logo: ./source/What We Do in the Shadows (2019)/logo_season{season_number}.png
  logo_size: 1.15
```

## Logo Vertical Shift
Additional vertical offset to apply to the logo. This applies whether the logo is the top, middle, or bottom element.

## Edge Blurring
By default the outside of the frame is blurred. This can be disabled via the series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) `blur_edges`. The difference between blurred and not blurred is shown below:

<details><summary>Difference Example</summary>

Although the effect is hard to spot in this particular image, compare the left/right half of the image.

<img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/bb2130e5-b8b0-4688-88b9-c5bc4f59a3a8" width="600"/>

</details>

## Shadow Color
A drop shadow is added to all text, as well as the frame itself. By default this shadow is colored `black`, but can be recolored.
