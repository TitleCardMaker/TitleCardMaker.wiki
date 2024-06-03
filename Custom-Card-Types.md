# Background
The TitleCardMaker has been designed to permit the creation of any style/type of Title Card, and the card type can then be specified globally or per-show. How to specify the global card type is described [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes/#card-type).

# Card Types
There are three ways of using a type of card within the Maker. The built-in types (created by me), user-submitted types (created by.. users), and local files (presumably created by yourself!).

These are all specified via the `card_type` attribute for a specific series, library, or globally, and an example of each is shown below:

```yaml
card_type: anime                   # Built-in type
card_type: Wdvh/WhiteTextAbsolute  # User-created type
card_type: /path/to/card.py        # Local file
```

## Built-in Types
Below is the table of the `card_type` identifiers and their corresponding types/styles:

| Card Type | `card_type` Identifier | Example |
| :---: | :---: | :---: |
| [Anime](https://github.com/CollinHeist/TitleCardMaker/wiki/AnimeTitleCard) | `anime` | <img src="https://user-images.githubusercontent.com/17693271/185820454-4e3dca1c-c0df-4fa0-a7a7-81e070aa9e69.jpg" height="175"/> |
| [Banner](https://github.com/CollinHeist/TitleCardMaker/wiki/BannerTitleCard) | `banner` | <img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/384915b9-cd0c-4e0d-90dc-4b3194c7d4a1" height="175"/> |
| [Calligraphy](https://github.com/CollinHeist/TitleCardMaker/wiki/CalligraphyTitleCard/) | `calligraphy` | <img src="https://user-images.githubusercontent.com/17693271/275364823-473521f4-e2e3-4236-a514-49eb186f2872.jpg" height="175"/> |
| [Comic Book](https://github.com/CollinHeist/TitleCardMaker/wiki/ComicBookTitleCard) | `comic book` | <img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/c5f34e46-ec3b-44a9-a563-b9a24db8cd1a" height="175"/>  |
| [Cutout](https://github.com/CollinHeist/TitleCardMaker/wiki/CutoutTitleCard) | `cutout` or `phendrena` | <img src="https://user-images.githubusercontent.com/17693271/212500535-e88daff6-ecc0-4cc8-8627-82069114c7e0.jpg" height="175"> |
| [Divider](https://github.com/CollinHeist/TitleCardMaker/wiki/DividerTitleCard) | `divider` | <img src="https://user-images.githubusercontent.com/17693271/232378485-a9a737dc-9faf-47c2-b639-7df3d3ffb194.jpg" height="175"> |
| [Fade](https://github.com/CollinHeist/TitleCardMaker/wiki/FadeTitleCard) | `fade` or `4x3` | <img src="https://user-images.githubusercontent.com/17693271/214648223-b4f68553-e982-4efa-a16b-9662018b5d40.jpg" height="175"> |
| [Formula 1](https://titlecardmaker.com/v1/card_types/formula/) | `f1` or `formula 1` | <img src="https://titlecardmaker.com/card_types/assets/formula.webp" height="175"> |
| [Frame](https://github.com/CollinHeist/TitleCardMaker/wiki/FrameTitleCard) | `frame` or `photo` | <img src="https://user-images.githubusercontent.com/17693271/202352614-155a176a-fdb0-4476-9f11-6a3a20533a54.jpg" height="175"> |
| [Graph](https://titlecardmaker.com/v1/card_types/graph/) | `graph`  | <img src="https://titlecardmaker.com/card_types/assets/graph.webp" height="175"> |
| [Inset](https://github.com/CollinHeist/TitleCardMaker/wiki/InsetTitleCard) | `inset` | <img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/65d2fac6-c29e-47f2-bdd4-725672c0ace2" height="175"> |
| [Landscape](https://github.com/CollinHeist/TitleCardMaker/wiki/LandscapeTitleCard) | `landscape` | <img src="https://user-images.githubusercontent.com/17693271/192155942-1eadbe22-9a99-4a5b-bd85-9a290cd34ffe.jpg" height="175"> | 
| [Logo](https://github.com/CollinHeist/TitleCardMaker/wiki/LogoTitleCard) | `logo` or `reality tv` | <img src="https://user-images.githubusercontent.com/17693271/172227163-0ee4990a-b0a8-4dbd-91b3-3f57dfe6e732.jpg" height="175"/> |
| [Marvel](https://github.com/CollinHeist/TitleCardMaker/wiki/MarvelTitleCard) | `marvel` | <img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/8cd0c2b5-bd48-4c58-9e5b-bf1e0ebf322d" height="175"> |
| [Music](https://titlecardmaker.com/v1/card_types/music/) | `music` or `spotify` | <img src="https://titlecardmaker.com/card_types/assets/music.webp" height="175"> |
| [Notification](https://titlecardmaker.com/v1/card_types/notification/) | `notification` | <img src="https://titlecardmaker.com/card_types/assets/notification.webp" height="175"> |
| [Olivier](https://github.com/CollinHeist/TitleCardMaker/wiki/OlivierTitleCard) | `olivier` or `ishalioh` | <img src="https://user-images.githubusercontent.com/17693271/212500009-067f14ff-4f48-4f75-bacd-7311a9aba716.jpg" height="175"/> |
| [Overline](https://github.com/CollinHeist/TitleCardMaker/wiki/OverlineTitleCard) | `overline` | <img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/a8de2b70-5d62-4a14-97cd-3ed365054795" height="175"> |
| [Poster](https://github.com/CollinHeist/TitleCardMaker/wiki/PosterTitleCard) | `poster` or `gundam` | <img src="https://user-images.githubusercontent.com/17693271/180627387-f72bb58e-e001-4608-b4be-82a26263c628.jpg" height="175"/> |
| [Roman Numeral](https://github.com/CollinHeist/TitleCardMaker/wiki/RomanNumeralTitleCard) | `roman` or `roman numeral` | <img src="https://user-images.githubusercontent.com/17693271/203910966-4dde1466-6c7e-4422-923b-1f9222ad49e9.jpg" height="175"> |
| [Standard](https://github.com/CollinHeist/TitleCardMaker/wiki/StandardTitleCard) | `standard`, `generic`, or `polymath` | <img src="https://user-images.githubusercontent.com/17693271/212500240-ae946f2c-a5c8-4881-85f2-83ccb45bf46e.jpg" height="175"> |
| [Striped](https://titlecardmaker.com/v1/card_types/striped/) | `striped` | <img src="https://titlecardmaker.com/card_types/assets/striped.webp" height="175"> |
| [Shape](https://github.com/CollinHeist/TitleCardMaker/wiki/ShapeTitleCard) | `shape` | <img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/fabc3224-c99f-434e-a70a-cfc468eada2a" height="175"> |
| [Star Wars](https://github.com/CollinHeist/TitleCardMaker/wiki/StarWarsTitleCard) | `star wars` | <img src="https://user-images.githubusercontent.com/17693271/170836059-136fa6eb-40ef-4cd7-9aca-8ad8e0537239.jpg" height="175"/> |
| [Textless](https://github.com/CollinHeist/TitleCardMaker/wiki/TextlessTitleCard) | `textless` or `import` | <img src="https://user-images.githubusercontent.com/17693271/170836149-423f9a95-1269-4738-9f41-8cf296cd2ab7.jpg" height="175"/> |
| [Tinted Frame](https://github.com/CollinHeist/TitleCardMaker/wiki/TintedFrameTitleCard) | `tinted frame` or `blurred border` | <img  height="175" src="https://user-images.githubusercontent.com/17693271/233257029-8b17ce2e-01ea-4ae3-bc73-54e152be4d31.jpg"> |
| [Tinted Glass](https://github.com/CollinHeist/TitleCardMaker/wiki/TintedGlassTitleCard) | `tinted glass` or `sherlock` | <img src="https://user-images.githubusercontent.com/17693271/215373586-c47a9c4f-c0fb-4324-9ba3-38eba64c3b8a.jpg" height="175"/> | 
| [White Border](https://github.com/CollinHeist/TitleCardMaker/wiki/WhiteBorderTitleCard) | `white border` or `musikmann` | <img src="https://github.com/CollinHeist/TitleCardMaker/assets/17693271/03c263b7-362d-4693-91d7-58250c99441b" height="175"/> | 

## User-Submitted Custom Card Types
There is a companion repository for user-submitted custom `CardType`s, located [here](https://github.com/CollinHeist/TitleCardMaker-CardTypes). The Maker allows for these types to be specified anywhere, and then downloaded and used at runtime.

Below is a showcase of all the user-submitted types available:

| Creator | `card_type` Specification | Example |
| :---: | :---: | :---: |
| azuravian | `azuravian/TitleColorMatch` | <img src="https://user-images.githubusercontent.com/7379812/187586521-353ba09f-30a8-424b-bbf3-ee9036c9e638.jpg" height="175"/> |
| Beedman | `Beedman/GradientLogoTitleCard` | <img src="https://github.com/Beedman/TitleCardMaker-CardTypes/blob/master/Beedman/The%20Afterparty%20(2022)%20-%20S01E02%20-%20Brett.jpg?raw=true" height="175"/> |
| KHthe8th | `KHthe8th/TintedFramePlusTitleCard` | <img src="https://github.com/khthe8th/TitleCardMaker-CardTypes/assets/5308389/d089a1b1-7458-4eaf-ad8d-59c7f332a7c1" height="175"> |
| lyonza | `lyonza/WhiteTextBroadcast` | <img src="https://user-images.githubusercontent.com/1803189/170856525-4b6fa8c7-ef16-494d-9e93-b2403f2cbfd1.png" height="175"/> |
| Wdvh | `Wdvh/StarWarsTitleOnly` | <img src="https://github.com/Wdvh/TitleCardMaker-CardTypes/blob/c14f1b3759983a63e66982ba6517e2bc3f651dca/Wdvh/S01E01.jpg" height="175"/> |
| Wdvh | `Wdvh/WhiteTextStandard` | <img src="https://user-images.githubusercontent.com/17693271/169709359-ffc9e109-b327-44e9-b78a-7276f77fe917.jpg" height="175"/> |
| Wdvh | `Wdvh/WhiteTextAbsolute` | <img src="https://user-images.githubusercontent.com/17693271/169709482-6bb023ab-4986-464e-88d6-0e05ad75d0d3.jpg" height="175"/> |
| Wdvh | `Wdvh/WhiteTextTitleOnly` | <img src="https://github.com/CollinHeist/TitleCardMaker-CardTypes/blob/110c2ec729dbb20d8ed461e7cc5a07c54540f842/Wdvh/S01E07.jpg" height="175"/> |
| Yozora | `Yozora/RetroTitleCard` | <img src="https://i.ibb.co/0tnJJ6P/Stranger-Things-2016-S03-E02.jpg" height="175"/> |
| Yozora | `Yozora/SlimTitleCard` | <img src="https://cdn.discordapp.com/attachments/975108033531219979/977614937457303602/S01E04.jpg" height="175"/> |

## Local Card Types

Whether for development of a custom card type, or just for your own personal use, a local file can also be used as a series/library card type. This is done by specifying the filepath to the card, such as:

```yaml
card_type: ./card_types/TestingCardType.py
```

# Creating a Custom Card Type

> [!NOTE]
> The creation of custom cards types does require a moderate level of technical/programming know-how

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
4. Create the Python class that implements these identified features. This class **must** be a subclass of `CardType`, and as such must implement the properties and methods described in that class:
   - `TITLE_CHARACTERISTICS`: Dictionary with keys `max_line_width`, `max_line_count`, and `top_heavy`
   - `ARCHIVE_NAME`: String to append to all archives associated with this type
   - `TITLE_FONT`: String that is the default font to use for episode title text
   - `TITLE_COLOR`: String that is the [ImageMagick color](https://imagemagick.org/script/color.php) to use for episode title text
   - `FONT_REPLACEMENTS`: Dictionary of characters to substitute if the default font is used
   - `USES_SEASON_TITLE`: Whether season titles are used in this title card
   - `is_custom_font()`: Method to determine whether a custom font has been used
   - `is_custom_season_titles()`: Method to determine whether custom season titles/text has been used
   - `create()`: Method for creating the title card object defined by the class
5. Make the modifications outlined on the companion repository [here](https://github.com/CollinHeist/TitleCardMaker-CardTypes/wiki/Creating-a-Custom-Card-Type).
6. Follow the contribution process described [here](https://github.com/CollinHeist/TitleCardMaker-CardTypes#contributing).