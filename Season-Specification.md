# Background
The Maker allows for arbitrary season titles (instead of `Season 1`, `Season 2`, etc.) two ways: either the `seasons` or `episode_ranges` attributes within a [series YAML file](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files). 

In addition to customizing the season titles, non-standard source images can also be specified, such as forcing a specific backdrop for all images of Season 2, or just unwatched episodes of episodes 10-20. This functionality is described below.

# Seasons
This attribute allows the specification of arbitrary season titles (or source images) by season number, with 0 being utilized for all specials. These titles will be ignored if season hiding is enabled, and not all card types necessarily utilize custom season titles.

It is not necessary to specify "default titles" for a series, i.e. 1: Season 1, 2: Season 2, etc. If unspecified, the Maker utilizes these automatically.

## Example
The following example sets the season title for season 1 to `Part 1`, and season 2 to `Part 2`; it also uses a file `backdrop-season2.jpg` within the series' source directory for all unwatched episodes of Season 2. Watched episodes use the series' [watched_style](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#styles) setting.

```yaml
seasons:
  1: Part 1
  2:
    title: Part 2
    source: backdrop-season2.jpg
    source_applies_to: unwatched
```

> NOTE: Just like titles can be changed without specifying a custom source; sources _can_ be specified without specifying a custom season title, and the `source_applies_to` field is optional. If omitted, the given source applies to all images in the season.

# Episode Ranges
This attribute allows the specification of arbitrary season titles (or source images) by index or _absolute episode number_. If an episode has no absolute number, then the episode's episode number will be used. These titles will be ignored if season hiding is enabled, and not all card types necessarily utilize custom season titles. 

## Examples
### Index
The following example sets the season titles for episodes 1-10 of Season 1 to `Part 1`, and episodes 1-5 of season 2 to `Part 2`; it also uses a file `backdrop-part2.jpg` within the series' source directory for all unwatched episodes in season 2. Watched episodes use the series' [watched_style](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#styles) setting.

```yaml
episode_ranges:
  s1e1-s1e10: Part 1
  s2e1-s2e5:
    title: Part 2
    source: backdrop-part2.jpg
    source_applies_to: unwatched
```

### Absolute Episode Numbers
The following example sets the season title for episodes 1-10 to `Part 1`, and episodes 11-20 to `Part 2`; it also uses a file `backdrop-part2.jpg` within the series' source directory for all unwatched episodes between 11-20. Watched episodes use the series' [watched_style](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#styles) setting.

```yaml
episode_ranges:
  1-10: Part 1
  11-20:
    title: Part 2
    source: backdrop-part2.jpg
    source_applies_to: unwatched
```

> NOTE: Just like titles can be changed without specifying a custom source; sources _can_ be specified without specifying a custom season title, and the `source_applies_to` field is optional. If omitted, the given source applies to all images in the episode range.

# How Manual Sources Interact with Series Card Styles
It might not be obvious how a series' [card style](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#styles) interacts with manually specified sources.

If an image is specified manually (via either `seasons` or `episode_ranges`), then that image is assumed to match the style of the episodes. In other words, if the style for a series is `art`, and a specified source applies to all episodes, then the image is assumed to be art. If it's `blur`, then the image is assumed to be some image that needs to be blurred. And if it's `unique`, then it's assumed to be a spoiler image.

## Really Ugly Table
If you _really_ care about the exact situations under which a series backdrop, blurred source, normal source, or manual source is used; first off, why? However, below is a very gross table outlining the exact behavior of each combination of the un/watched style, episode watched status, and manual source application - the first four columns are the inputs/settings, and the last three are the "actions" taken by the Maker:

> WARNING: No, really, don't read this..

`source_applies_to` | `unwatched_style` | `watched_style` | Episode Watched? | Blur? | Source (If Manually Specified) | Source (No Manual Specification)
:---: | :---: | :---: | :---: | :---: | :---: | :---:
`all` | `unique` | `unique` | :heavy_check_mark: | ❌ | Specification | Normal Source
`all` | `unique` | `unique` | ❌ | ❌ | Specification | Normal Source
`all` | `unique` | `art` | :heavy_check_mark: | ❌ | Specification | Series Backdrop
`all` | `unique` | `art` | ❌ | ❌ | Specification | Normal Source
`all` | `unique` | `blur` | :heavy_check_mark: | :heavy_check_mark: | Specification | Normal Source
`all` | `unique` | `blur` | ❌ | :heavy_check_mark: | Specification | Normal Source
`all` | `art` | `unique` | :heavy_check_mark: | ❌ | Specification | Normal Source
`all` | `art` | `unique` | ❌ | ❌ | Specification | Series Backdrop
`all` | `art` | `art` | :heavy_check_mark: | ❌ | Specification | Series Backdrop
`all` | `art` | `art` | ❌ | ❌ | Specification | Series Backdrop
`all` | `art` | `blur` | :heavy_check_mark: | :heavy_check_mark: | Specification | Normal Source
`all` | `art` | `blur` | ❌ | ❌ | Specification | Series Backdrop
`all` | `blur` | `unique` | :heavy_check_mark: | ❌ | Specification | Normal Source
`all` | `blur` | `unique` | ❌ | :heavy_check_mark: | Specification | Normal Source
`all` | `blur` | `art` | :heavy_check_mark: | ❌ | Specification | Series Backdrop
`all` | `blur` | `art` | ❌ | :heavy_check_mark: | Specification | Normal Source
`all` | `blur` | `blur` | :heavy_check_mark: | :heavy_check_mark: | Specification | Normal Source
`all` | `blur` | `blur` | ❌ | :heavy_check_mark: | Specification | Normal Source
`unwatched` | `unique` | `unique` | :heavy_check_mark: | ❌ | Normal Source | Normal Source
`unwatched` | `unique` | `unique` | ❌ | ❌ | Specification | Normal Source
`unwatched` | `unique` | `art` | :heavy_check_mark: | ❌ | Series Backdrop | Series Backdrop
`unwatched` | `unique` | `art` | ❌ | ❌ | Specification | Normal Source
`unwatched` | `unique` | `blur` | :heavy_check_mark: | :heavy_check_mark: | Normal Source | Normal Source
`unwatched` | `unique` | `blur` | ❌ | ❌ | Specification | Normal Source
`unwatched` | `art` | `unique` | :heavy_check_mark: | ❌ | Normal Source | Normal Source
`unwatched` | `art` | `unique` | ❌ | ❌ | Specification | Series Backdrop
`unwatched` | `art` | `art` | :heavy_check_mark: | ❌ | Series Backdrop | Series Backdrop
`unwatched` | `art` | `art` | ❌ | ❌ | Specification | Series Backdrop
`unwatched` | `art` | `blur` | :heavy_check_mark: | :heavy_check_mark: | Normal Source | Normal Source
`unwatched` | `art` | `blur` | ❌ | ❌ | Specification | Series Backdrop
`unwatched` | `blur` | `unique` | :heavy_check_mark: | ❌ | Normal Source | Normal Source
`unwatched` | `blur` | `unique` | ❌ | :heavy_check_mark: | Specification | Normal Source
`unwatched` | `blur` | `art` | :heavy_check_mark: | ❌ | Series Backdrop | Series Backdrop
`unwatched` | `blur` | `art` | ❌ | :heavy_check_mark: | Specification | Normal Source
`unwatched` | `blur` | `blur` | :heavy_check_mark: | :heavy_check_mark: | Normal Source | Normal Source
`unwatched` | `blur` | `blur` | ❌ | :heavy_check_mark: | Specification | Normal Source