# Running the TitleCardMaker
The Maker is invoked from `main.py` using Python. The most basic commands for this are:

```console
# pipenv install
# pipenv run python main.py -r
```

The first command (`pipenv install`) installs all the required Python packages. The second command (`pipenv run python main.py -r`) runs the Maker.

# Runtime Options
This file's `-h` or `--help` (help) menu is shown below:

```console
# pipenv run python3 main.py --help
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
  -nc, --no-color       Whether to omit color from all print messages
```

## `-p`, `--preference-file`
Specify the global [preference file](#configuring-the-titlecardmaker) for configuring the Maker. If unspecified, the Maker looks for a file called __preferences.yml__ within the local execution directory.

## `-r`, `--run`
Whether (and how many times) to execute the TitleCardMaker. This is required to actually have the Maker do anything.

## `-m`,  `--missing`
File to write all missing assets to after the Maker has finished executing. If unspecified, the Maker writes to __missing.yml__ within the local execution directory.

## `-l`, `--log`
Minimum log level to use when executing the Maker. If unspecified, the Maker uses log level `INFO`. This must be one of `DEBUG`, `INFO`, `WARNING`, `ERROR`, or `CRITICAL`.

## `-nc`, `--no-color`
Whether to disable color printing for messages output by the Maker. This should be enabled if your terminal / command prompt does not support color output, and the print outs have text like `[33;20m` before print statements. 

## Complete Example
```console
$ pipenv run python3 main.py --run --preference-file preferences.yml --missing missing.yml --log INFO --no-color
```

# Running the Fixer
The Maker also has a few "fix"-related options, such as manually creating title cards, downloading source images, etc.. These are detailed [separately](https://github.com/CollinHeist/TitleCardMaker/wiki/Using-the-Fixer).