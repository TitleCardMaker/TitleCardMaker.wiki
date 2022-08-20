# Background
This style of title card is based off Reddit user [/u/Olivier_286](https://www.reddit.com/user/Olivier_286)'s style. Although it is referred to as the "star wars" card style, there is nothing preventing you from using it for any series.

This card is used whenever `card_type` is specified as `star wars`.

# Example
## Spoiler
<img src="https://user-images.githubusercontent.com/17693271/174455340-8e719427-f031-40c4-a1e8-38fda48d8b23.jpg" width="600"/>

## Blurred
<img src="https://user-images.githubusercontent.com/17693271/174455335-e9e8fa1f-1f51-433f-8f18-8483b062c113.jpg" width="600"/>

---

<details><summary><h1>Title Characteristics</h1></summary>

## Maximum Line Width
This card begins splitting titles at `16` characters. This was selected using the default font, and leaves a small side margin.

## Maximum Line Count
This card will split titles into *at most* `5` lines (unless [manually specified](https://github.com/CollinHeist/TitleCardMaker/wiki/Data-Files#title)).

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
The default font used for titles is `Montice Base`, shown below:

<img src="https://user-images.githubusercontent.com/17693271/170836002-c46fef79-d268-4e41-a8a3-43d862b7e100.jpg" width="400"/>

## Case
All titles are converted to uppercase.

## Color
All title text is written in the "star wars" color `#DAC960`.

## Replacements
The following font replacement is used:

```yaml
replacements:
  "Ō": O
  "ō": o
```

---

</details>