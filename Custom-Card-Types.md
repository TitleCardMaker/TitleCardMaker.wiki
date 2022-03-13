# Background
The TitleCardMaker has been designed to permit the creation of any style/type of Title Card, and the card type can then be specified globally or per-show. How to specify the global card type is described [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes/#card-type).

# Existing Card Types
Below is the table of card types mapping `card_type` descriptors to `CardType` objects/styles:

| Attribute Name | `CardType` Class |
| :---: | :---: | 
| [standard](#standardtitlecard) | `StandardTitleCard` |
| [generic](#standardtitlecard) | `StandardTitleCard` |
| [anime](#animecard) | `AnimeCard` |
| [star wars](#starwarscard) | `StarWarsTitleCard` |

## `StandardTitleCard`
The default title card style based off Reddit user [/u/UniversalPolymath](https://www.reddit.com/user/UniversalPolymath)'s style of title card.

This card can is used whenever `card_type` is specified as `standard`, or `generic`.

### Example
<img src="https://preview.redd.it/7ieu5h0fwvs71.jpg?width=3200&format=pjpg&auto=webp&s=8d82de7562cc258f649a3ff726f21971df902fb9" width="600">

### Customizable Options

| Option | Datafile Option | Example |
| :---: | :---: | :--- |
| Episode Title | `title` | Pilot |
| Season Text | `seasons`, or `episode_range` | Season 1 |
| Episode Text | `episode_text_format` | Episode {episode_number} |
| Font File | `font`, `file` | /fonts/Helvetica.ttf |
| Font Size | `font`, `size` | 110% |
| Title Color | `font`, `color` | #FF0CDA |
| Hidden Season Title(s) | `seasons`, `hide` | false |

# Creating a Custom Card Type
> NOTE: The creation of custom cards types does require some technical/programming know-how - not a lot, but some

For those with at least a basic understanding  of - or willingness to learn - Python and ImageMagick, creating new types of cards is quite simple. The process can be simplified to the following:

1. Identify the look of the desired card - this is less _programming_ and more _graphic design_.
   - If you're playing around with ideas, I recommend getting a basic outline completed in a GUI-based editing program (so **not ImageMagick**) such as Photopea, Photoshop, GIMP, etc., as the visual feedback is immediate and less tedious than making small adjustments in ImageMagick.
2. With a basic layout finalized, identify which elements of the card you'd like customizable by each series/show. Think about such questions as:
   - Does the card's style only really work with a fixed font/color/size, or do you want to allow for customization?
   - If there are season titles on the image, do you use custom season titles?
   - What "data" does the card use? For example, all title cards probably use the episode title itself, but does your design also use the show title? Or perhaps the air-date? 
3. Develop the set of ImageMagick commands necessary for creating your title card. This can involve a lot of searching "how to...", but looking through existing card classes might help.
   - Try and create the cards in steps (that will eventually become methods in the `CardType` class) such as "resize the source image" then "add _ overlay" and finally "add some title text"
   - I usually have a "reference" card created in a GUI-editor that I am pull up alongside my "working" card created by ImageMagick, viewing them side-by-side can help make the minor text size and positioning modifications a lot easier.
4. Create the python class that implements these identified features. This class **must** be a subclass of `CardType`, and as such must implement the properties and methods described in that class:
   - `TITLE_CHARACTERISTICS`: Dictionary with keys `max_line_width`, `max_line_count`, and `top_heavy`
   - `ARCHIVE_NAME`: String to append to all archives associated with this type
   - `TITLE_FONT`: String that is the default font to use for episode title text
   - `TITLE_COLOR`: Default color to use for episode title text
   - `FONT_REPLACEMENTS`: Dictionary of characters to substitute if the default font is used
   - `USES_SEASON_TITLES`: Whether season titles are used in this title card
   - `is_custom_font()`: Method to determine whether a custom font has been used
   - `is_custom_season_titles()`: Method to determine whether custom season titles/text has been used
   - `create()`: Method for creating the title card object defined by this class
5. Add the newly created class as an imported module, and then as a mapped class to the `CARD_TYPES` dictionary with in `TitleCard.py` - for example if I created a class called `NewCards`, and I wanted this to be used if the `card_type` YAML is `new_card_type` I would add:
```python3
from modules.NewCards import NewCards   # Add import for this new class

class TitleCard:
    CARD_TYPES = {
        'new_card_type': NewCards,      # Add identifier for card_type value in YAML to this new Class
        # ...
    }
```
