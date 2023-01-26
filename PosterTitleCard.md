# Background
The default title card style based off Reddit user [/u/battleoflight](https://www.reddit.com/user/battleoflight)'s style. This is not a very customizable card. Since this card is not designed for 16:9 source images, source images _should_ be manually specified - these can be for the entire series, individual seasons, or episodes - this is described [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Custom-Source-Files). TMDb typically has good selections of posters for a series.

> NOTE: If custom source images are _not_ manually gathered and specified, you _will_ get an error about source images not existing.

This card type is used whenever `card_type` is specified as `poster`, or `gundam`.

# Example
## Spoiler
<img src="https://user-images.githubusercontent.com/17693271/180633561-08670e38-f829-4771-a434-7cc5af0ba40e.jpg" width="50%"/>

## Blurred
<img src="https://user-images.githubusercontent.com/17693271/180633550-03aad1b8-8b13-4487-8840-01842dc346b0.jpg" width="50%">

# Valid `extras`
Below is a table of all valid series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) parsed by this card. These are described in greater detail [below](#how-to-use).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `logo` | - | Path to a logo file to place on the card |

# How to use
## Specification
This card is designed for _poster_ source images (hence the name). So manual source specification _must_ be used to prevent the card from using the normal 4:3 source images (which will look very weird on this card). This is detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Season-Specification), and whose general format is shown below:

```yaml
seasons:
  1:
    source: poster-season1.jpg
  2:
    source: poster-season2.jpg
  # ...
```

This card also optionally uses series extras to specify a logo file. This is shown in the example.

## Example
The below example showcases _how_ to specify some logo file and an image called `season1.jpg` and `season2.jpg` (in this show's source folder) for Season 1 and 2 respectively.

```yaml
series:
  Mobile Suit Gundam:
    year: 1979
    card_type: poster
    seasons:
      1:
        source: season1.jpg
      2:
        source: season2.jpg
    extras:
      logo: ./source/Mobile Suit Gundam (1979)/logo.png
```

This card can also use a "variable" logo - i.e. one that is different for a given season/episode - if the logo filepath is specified as a "format", like so:

```yaml
series:
  Mobile Suit Gundam:
    year: 1979
    card_type: poster
    seasons:
      1:
        source: season1.jpg
      2:
        source: season2.jpg
    extras:
      logo: ./source/Mobile Suit Gundam (1979)/logo_season{season_number}.png
```

This will use `logo_season1.png`, `logo_season2.png`, etc. depending on the episode's given season. You can also use `{episode_number}`.

</details>

---

<details><summary><h1>Title Characteristics</h1></summary>

## Maximum Line Width
This card begins splitting titles at `16` characters. This was selected using the default font, and leaves a small side margin.

## Maximum Line Count
This card will split titles into *at most* `5` lines (unless [manually specified](https://github.com/CollinHeist/TitleCardMaker/wiki/Data-Files#title)). With the standard font, this takes up over half the image and looks quite messy, but is enough space for pretty long titles.

## Title Style
This card will split titles `top heavy`, meaning titles will be split such that they're longer at the bottom than the top. For example:

```
The One Where Rachel's
Sister Babysits
```

---

</details>

<details><summary><h1>Default Font</h1></summary>

## Font
The default font used for titles is `Amuro`, seen below:

<img src="https://user-images.githubusercontent.com/17693271/180633262-3d4471df-7940-4e03-b414-67f2c79cb38b.jpg" width="400"/>

> NOTE: This font's upper and lowercase characters are identical.

## Case
The default font case is `upper`.

## Color
The default font color is `#FFFFFF`.

## Replacements
The default font does not use any font replacements.

---

</details>