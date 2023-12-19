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
| `blur_profile` | `0x10` | _How_ to blur the edges of the episode text |
| `overlay_transparency` | `0.0` | How transparent to make the solid color overlay |

# Customization
## Changing the Overlay Color
By default, the episode text it cut out from a solid black overlay. This can be modified via the series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras) `overlay_color`. This color __cannot__ contain any transparency - use the `overlay_transparency` extra for that.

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

## Overlay Transparency
How transparent the solid overlay should appear, as a float (percentage). The default value - `0.0` ` - means fully opaque (no transparency); while `1.0` would be fully transparent.

<details><summary>Example</summary>

For example, the following specification produces a 35% transparent overlay.

```yaml
series:
  Primal (2019):
    card_type: cutout
    extras:
      overlay_transparency: 0.35
```

Producing cards like:

<img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/3d10cefe-bb25-4ad6-b70f-a4fcd666a56e" width="50%"/>

</details>

## Cutout Edge Blurring
### Enabling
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

### Customizing the Blur Profile
_How_ blurred the edges of the text appears can be controlled by the `blur_profile` series [extras](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#extras). This should be a valid ImageMagick [blur command](https://legacy.imagemagick.org/Usage/blur/#blur_args) - i.e. `{radius}x{sigma}`, such as `0x10`, `1x12`, etc. This _must_ be used with `blur_edges` as `true`.

Softer edges can be set by _increasing_ the Blur sigma. A side by side is shown in the following example.

<details><summary>Example</summary>

```yaml
Breaking Bad (2008):
  card_type: cutout
  extras:
    blur_edges: true
    blur_profile: 0x20
```

The above YAML will produce cards with blurred edges - a side-by-side comparison with and without blurring is shown below:

<img src="https://user-images.githubusercontent.com/17693271/212566675-b9efa217-51c8-48b3-83f7-499da359c268.jpg" width="45%"> <img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/9a1fd6ca-48fc-44b1-84aa-0ea89c176811" width="45%">

</details>
