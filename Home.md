# Running the TitleCardMaker
The Maker is invoked from `main.py`. This file's `-h` or `--help` menu is shown below:

```console
$ pipenv run python3 main.py --help
usage: main.py [-h] [-p FILE] [-r] [-m FILE] [-l {DEBUG,INFO,WARNING,ERROR,CRITICAL}]

Start the TitleCardMaker

optional arguments:
  -h, --help            show this help message and exit
  -p FILE, --preference-file FILE
                        Specify the preference file for the TitleCardMaker
  -r, --run             Run the TitleCardMaker
  -m FILE, --missing FILE
                        File to write a list of missing assets to
  -l {DEBUG,INFO,WARNING,ERROR,CRITICAL}, --log {DEBUG,INFO,WARNING,ERROR,CRITICAL}
                        Level of logging verbosity to use
```

## `-p`, `--preference-file`
Specify the global [preference file](#configuring-the-titlecardmaker) for configuring the Maker. If unspecified, the Maker looks for a file called __preferences.yml__ within the local execution directory.

## `-r`, `--run`
Whether (and how many times) to execute the TitleCardMaker. This is required to actually have the Maker do anything.

## `-m`,  `--missing`
File to write all missing assets to after the Maker has finished executing. If unspecified, the Maker writes to __missing.yml__ within the local execution directory.

## `-l`, `--log`
Minimum log level to use when executing the Maker. If unspecified, the Maker uses log level `INFO`. This must be one of `DEBUG`, `INFO`, `WARNING`, `ERROR`, or `CRITICAL`.

## Complete Example
```console
$ pipenv run python3 main.py --run --preference-file prefs.yml --missing miss.yml --log INFO
```

# Configuring the TitleCardMaker
Controlling *how* the TitleCardMaker interfaces with your system is done via a single preferences YAML file, whose options are detailed below.

| Name | YAML Attribute | Required | 
| :---: | :---: | :---: |
| [Options](https://github.com/CollinHeist/TitleCardMaker/wiki/Options-Attributes) | `options` | :heavy_check_mark: | 
| [Archive](https://github.com/CollinHeist/TitleCardMaker/wiki/Archive-Attributes) | `archive` | ❌ | 
| [Plex](https://github.com/CollinHeist/TitleCardMaker/wiki/Plex-Attributes) | `plex` | ❌ | 
| [Sonarr](https://github.com/CollinHeist/TitleCardMaker/wiki/Sonarr-Attributes#sonarr-api-key) | `sonarr` | ❌ | 
| [TMDb](https://github.com/CollinHeist/TitleCardMaker/wiki/TMDb-Attributes) | `tmdb` | ❌ | 
| [ImageMagick](https://github.com/CollinHeist/TitleCardMaker/wiki/ImageMagick-Attributes) | `imagemagick` | ❌<sup>1</sup> | 

> <sup>1</sup> Not required *only if* your host OS supports ImageMagick; some OS's do not (i.e. Unraid)

# Complete Example
Below is a complete example of a valid (except for the URL/API keys) preference file. Feel free to copy this and modify if to match your own configuration.

```yaml
options:
  source: /mnt/user/Media/TitleCardMaker/source/
  series:
    - /mnt/user/Media/TitleCardMaker/tv.yml       
    - /mnt/user/Media/TitleCardMaker/anime.yml
  card_type: standard
  filename_format: "{full_name} - S{season:02}E{episode:02} - {title}"

archive:
  path: /mnt/user/Media/TitleCardMaker/archives/
  summary:
    create: true 
    background_color: '#1A1A1A'
    logo_filename: logo.png
    minimum_episodes: 5
  
plex:
  url: http://192.168.0.1:32400/
  token: pzdygxzJJdszc-t_Pw_zfZ

sonarr:
  url: http://192.168.0.1:8989/api
  api_key: d91238d71938581edfaccd

tmdb:
  api_key: d91238d71938581edfaccd
  retry_count: 5
  minimum_resolution: 800x400

imagemagick:
  docker_id: 9ab39821bdae
```

# Using the Fixer
The Maker also has a few "fix"-related options, such as manually creating title cards, downloading source images, etc.. These are detailed [separately](https://github.com/CollinHeist/TitleCardMaker/wiki/Using-the-Fixer).