# Background
This style of title card is based off a Polaroid photo frame, and is inspired by the official Adventure Time title cards from Season 8.

This card type is used whenever `card_type` is specified as `frame` or `photo`.

# Examples
## Spoiler
<img src="https://user-images.githubusercontent.com/17693271/202352614-155a176a-fdb0-4476-9f11-6a3a20533a54.jpg" width="600">

## Blurred
<img src="https://user-images.githubusercontent.com/17693271/204053922-b43c5cad-e5ed-42b2-aec9-4746fdc54672.jpg" width="600"/>

# Valid `extras`
Below is a table of all valid series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) parsed by this card. These are described in greater detail [below](#customization).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `episode_text_color` | `rgb(100, 100, 100)` | Color to use for the season and episode text |
| `episode_text_position` | `surround` | How to place the season and episode text, relative to the title |

# Customization
## Positioning the Season and Episode Text
The positions of the season and episode text can be adjusted via the series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) `episode_text_position`. This can be either `left`, `surround`, or `right` - the default value is `surround`. Each is shown below:

| `episode_text_position` | Example |
| :---: | :---: |
| `left` | <img src="https://user-images.githubusercontent.com/17693271/204054561-9b0f574d-14c0-47b2-b1e5-29fadc8e4c09.jpg" width="300"/> |
| `surround` | <img src="https://user-images.githubusercontent.com/17693271/204054525-7561972e-03fd-4d30-b887-617fdaecf3fb.jpg" width="300"/> 
| `right` | <img src="https://user-images.githubusercontent.com/17693271/204054617-31b14579-5eab-4e46-ac93-3ae3d6d71fd3.jpg" width="300"/> |

<details><summary><h3>Example</h3></summary>

```yaml
Only Murders in the Building (2021):
  card_type: frame
  extras:
    episode_text_position: left
```

</details>

## Recoloring the Season and Episode Text
The color of the season and episode text can be changed via the series [extra](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) `episode_text_color`. This can be any [ImageMagick Color](https://imagemagick.org/script/color.php) - the default value is `rgb(100, 100, 100)`.


<details><summary><h3>Example</h3></summary>

The following YAML:

```yaml
Only Murders in the Building (2021):
  card_type: frame
  extras:
    episode_text_color: rgb(76, 149, 119)
```

Produces a card like so:

<img src="https://user-images.githubusercontent.com/17693271/204055092-acd7e9d9-cc94-411c-9c01-6656358093e8.jpg" width="500"/>

</details>

---

<details><summary><h1>Title Characteristics</h1></summary>

## Maximum Line Width
This card begins splitting titles at `32` characters. This was selected using the default font, and leaves enough margin for average length season titles and episode text.

## Maximum Line Count
This card will split titles into *at most* `2` lines (unless [manually specified](https://github.com/CollinHeist/TitleCardMaker/wiki/Data-Files#title)). With the standard font, this takes up over half the image and looks quite messy, but is enough space for pretty long titles.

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
The default font used for titles is `Guess Sans Medium`, seen below:

<img src="https://user-images.githubusercontent.com/17693271/204053449-a5f504ad-295f-4d7d-9140-b6cb66279522.jpg" width="400"/>

## Case
The default font case is `upper`.

## Color
The default font color is `rgb(80, 80, 80)`.

## Replacements
The default font does not use any font replacements.

---

</details>