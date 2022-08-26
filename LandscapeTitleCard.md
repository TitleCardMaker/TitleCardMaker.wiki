# Background
This style of title card was created by me with the intention of creating title cards for all the Planet Earth series (hence the name Landscape). It's a very simple title card that just features a prominent title with a drop shadow; all season/episode text is omitted 

This card type is used whenever `card_type` is specified as `landscape`.

# Example
## Spoiler
<img src="https://user-images.githubusercontent.com/17693271/185983211-3a54b91e-ba51-4272-af24-098101f0b207.jpg" width="600"/>

## Blurred
<img src="https://user-images.githubusercontent.com/17693271/185983200-cc0561c1-ae11-477a-8297-55e6e7e778d7.jpg" width="600"/>

<details><summary><h1>Title Characteristics</h1></summary>

## Maximum Line Width
This card begins splitting titles at `15` characters. This was selected using the default font, and leaves a small side margin.

## Maximum Line Count
This card will split titles into *at most* `5` lines (unless [manually specified](https://github.com/CollinHeist/TitleCardMaker/wiki/Data-Files#title)). With the standard font, this takes up over half the image and looks quite messy, but is enough space for pretty long titles.

## Title Style
This card will split titles `top heavy`, meaning titles will be split such that they're longer at the bottom than the top. For example:

```
The One Where Rachel's
Sister Babysits
```

</details>
<details><summary><h1>Font Characteristics</h1></summary>

## Font
The default font used for titles is `Geometos`, seen below:

<img src="https://user-images.githubusercontent.com/17693271/186984658-58864cf9-ca93-4215-9cd5-a3a184b45f4b.jpg" width="400"/>

> NOTE: This font's upper and lowercase characters are identical.

## Case
The default font case is `upper`.

## Color
The default font color is `white`.

## Replacements
The default font does not use any font replacements.

</details>