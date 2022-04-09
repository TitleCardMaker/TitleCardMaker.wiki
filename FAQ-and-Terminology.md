# Frequently Asked Questions
## Does this work on Windows?
Yes, it should work on Windows, Linux, and MacOS. [Submit and issue](https://github.com/CollinHeist/TitleCardMaker/issues/new?assignees=&labels=&template=bug_report.md&title=) if you have any problems!

## Do I need to know Python to use this?
Not at all. The only Python you'll need is typing `python ...` to run the Maker.

## Do I need to know how to use ImageMagick to use this?
Not at all. ImageMagick is the behind-the-scenes tool used by the Maker to create images, but after you've installed it you can never touch it again as far as the Maker is concerned.

## What is YAML?
YAML (sometimes referred to as YML) stands for `yet another markup language` or `YAML ain’t markup language` and is a human-readable data-serialization language. In simpler terms, its a file format for writing and storing information. Files written in this format are used by the Maker for internal processes, as well as external configurations such as the [preferences file](https://github.com/CollinHeist/TitleCardMaker/wiki/Configuring-the-TitleCardMaker) or [series YAML files](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files).

YAML is written frequently throughout the Wiki, and looks like:

```yaml
something:
  something else: 123

another thing: 234
```

## What's the difference between `.yml` and `.yaml` files?
The original YAML file extension is `.yaml`, however some old OS's did not support extensions longer than three characters, so this was shorted to `.yml`. These two are now used interchangeably.

## What is a datafile?
A datafile is YAML File used by the Maker to read and write information about an episode for use in title card creation. These files are stored in the top-level [source directory](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes#source-directory), created and updated automatically by the Maker, but are human-readable and can be edited manually if desired.

An example of a datafile is:

```yaml
data:
  Season 0:
    1:
      title: Some Special
  Season 1:
    1:
      title: Pilot
      abs_number: 1
    2:
      title: Second Episode
      abs_number: 2
```

# Terminology
| Term | Definition |
| ---: | :--- | 
| Episode Text | Part of a title card that indicates the episode number, such as `EPISODE x` |
| Season Text | Part of a title card that specifies the season number/name, such as `SEASON x` |
| Season Title | A custom name for a season of a given series, rather than `Season 1` it could be `Book One` (for example). These take the place of season text on a title card |
| Source Image | The image used by the Maker to add text on top of |
| Title Card | An image preview of an episode of some show/series |
| YAML | A human-readable language, stands for `yet another markup language` or `YAML ain’t markup language` |