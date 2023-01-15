# Background
This style of title card is based off Reddit user [/u/Phendrena](https://www.reddit.com/user/Phendrena)'s style of cards for Willow (2023). These cards feature a solid color overlay with the episode text (spelled out, e.g. `ONE`, `TWO`) cutout to reveal the episode backdrop.

This card type is used whenever `card_type` is specified as `cutout`, or `phendrena`.

# Examples
## Spoiler
<img src="https://user-images.githubusercontent.com/17693271/212500535-e88daff6-ecc0-4cc8-8627-82069114c7e0.jpg" width="600">

## Blurred
<img src="https://user-images.githubusercontent.com/17693271/212566506-4081e137-e930-4bb0-9004-d5d883a4940b.jpg" width="600"/>

# Valid `extras`
Below is a table of all valid series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) parsed by this card. These are described in greater detail [below](#customization).

| Label | Default Value | Description |
| :---: | :---: | :--- |
| `overlay_color` | `black` | Color to use for the overlay which the episode text it cutout of |
| `blur_edges` | `false` | Whether to blur the edges of the episode text for a softer cutout (see example) |

# Customization
## Changing the Overlay Color
By default, the episode text it cut out from a solid black overlay. This can be modified via the series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) `overlay_color`.

<details><summary>Example</summary>

```yaml
Breaking Bad (2008):
  card_type: cutout
  extras:
    overlay_color: DarkSlateGray
```

The above YAML will produce cards that look like the following:

<img src="https://user-images.githubusercontent.com/17693271/212566411-30f0aaf8-efdf-4179-86e8-036a0acb20f0.jpg" width="600"/>

</details>

## Cutout Edge Blurring
The edges of the episode text (that cut out of the overlay) can be blurred to give a softer cutout. This is done via the series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) `blur_edges`.

<details><summary>Example</summary>

```yaml
Breaking Bad (2008):
  card_type: cutout
  extras:
    blur_edges: true
```

The above YAML will produce cards with blurred edges - a side-by-side comparison with and without blurring is shown below:

<img src="https://user-images.githubusercontent.com/17693271/212566675-b9efa217-51c8-48b3-83f7-499da359c268.jpg" width="600"> <img src="https://user-images.githubusercontent.com/17693271/212500535-e88daff6-ecc0-4cc8-8627-82069114c7e0.jpg" width="600">

</details>

---

<details><summary><h1>Title Characteristics</h1></summary>

## Maximum Line Width
This card begins splitting titles at `34` characters. This was selected using the default font, and leaves a small side margin.

## Maximum Line Count
This card will split titles into *at most* `3` lines (unless [manually specified](https://github.com/CollinHeist/TitleCardMaker/wiki/Data-Files#title)). With the standard font this fills up the bottom portion of the solid color foreground below the cutout episode text.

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
The default font used for titles is `Montserrat (Bold)`, seen below:

<img src="https://user-images.githubusercontent.com/17693271/212565925-341ebeec-8f5c-49ab-8aa3-f3ce218fec99.jpg" width="400"/>

## Case
The default font case is `upper`.

## Color
The default font color is `white` (but this is unused).

## Replacements
The default font does not use any font replacements.

---

</details>