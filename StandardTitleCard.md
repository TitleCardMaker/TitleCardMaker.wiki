# Background
The default title card style based off Reddit user [/u/UniversalPolymath](https://www.reddit.com/user/UniversalPolymath)'s style. This is the most customizable card type, allowing modification to almost every aspect of the card.

This card type is used whenever `card_type` is specified as `standard`, or `generic`.

# Example
<img src="https://preview.redd.it/7ieu5h0fwvs71.jpg?width=3200&format=pjpg&auto=webp&s=8d82de7562cc258f649a3ff726f21971df902fb9" width="600">

# Title Characteristics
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

# Default Title Font
## Font
The default font used for titles is `Sequel-Neue`, seen below:

<img src="https://user-images.githubusercontent.com/17693271/159142116-b15e1c95-f787-4519-bb2f-2c1c25b0fe2c.jpg" width="400"/>

> NOTE: This font's upper and lowercase characters are identical.

## Case
The default font case is `upper`.

## Color
The default font color is `#EBEBEB`.

## Replacements
The default font swaps the `[]` and `()` characters, so a font replacement is used:

```yaml
replacements:
  "[": (
  "]": )
  "(": [
  ")": ]
```