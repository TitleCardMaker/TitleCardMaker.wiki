# Background
If Plex is [globally enabled](https://github.com/CollinHeist/TitleCardMaker/wiki/Plex-Attributes), the Maker can monitor an episode's watched status (i.e. watched/unwatched) and modify its card accordingly (such as blurring/un-blurring). Enabling this functionality is detailed [here](https://github.com/CollinHeist/TitleCardMaker/wiki/Series-YAML-Files#styles). Normally, the process of replacing a card only happens every time the Maker is run, which most users will not schedule very frequently (on the order of hours).

To address this, the Maker can integrate with [Tautulli](https://tautulli.com/) and bypass the normal (long) run process to specifically remake cards almost immediately after an episode has been watched (usually within 20 seconds). This is done by using Tautulli's ability to execute a custom script after an episode has been watched.

# Setup
The Maker cannot set up this Tautulli integration for you, as setting up the custom notification agent must be done within the web interface. The process is quite simple, and detailed below.

> NOTE: The process of installing and setting up Tautulli is not covered here. But it is fairly easily, especially compared to some other Plex-integration apps.

<details><summary><h2>Step 1. Adding the Script</h2></summary>

Because most users have Tautulli (and TitleCardMaker) running in Docker containers, it is not feasible to have the Maker and Tautulli directly communicate with eachother. To circumvent this, the two containers "communicate" only through a shared file. Adding this is step 1.

1. Navigate to the configuration directory for your instance of Tautulli. This might be `/Documents/Tautulli/config`, or `/mnt/user/appdata/tautulli/` on Unraid. The specific directory isn't important, but it must be accessible within both your Tautulli docker container, and your host computer (if it is running in Docker).
2. Within the configuration directory from 1.1, create a file called `update_card.sh` and put the following text:

   ```bash
   #!/bin/sh
   echo "$@" >> update.txt
   ```
   The technical details of this file aren't relevant, but it basically writes whatever text we send to the file from Tautulli to a local file `update.txt`.
3. If you're on Linux/MacOS, make sure the created file is executable by executing `chmod +x ./update_card.sh` from the command line/terminal.

---

</details>

<details><summary><h2>Step 2. Setting up Tautulli</h2></summary>

We now need to tell Tautulli to execute the above script whenever an episode has been watched.

1. Navigate to your Tautulli web UI (probably some URL like `http://196.168.x.xx:8181/home`). 
2. In the top right corner, click the Gear icons and then enter the Settings menu.
  
   <details><summary><b>Image</b></summary><img src="https://user-images.githubusercontent.com/17693271/176352432-bd9c988b-e9e5-4004-925d-7dc70a5cb4e5.jpg" width="500"/></details>
3. From the sidebar, select `Notification Agents`

   <details><summary><b>Image</b></summary><img src="https://user-images.githubusercontent.com/17693271/176352740-854c8c9d-4a67-470b-bbf8-e27417143bc7.jpg" height="400"/></details>
4. Select `Add a new Notification Agent`

   <details><summary><b>Image</b></summary><img src="https://user-images.githubusercontent.com/17693271/176352841-481b1ca4-ddfd-4955-941f-0c330e1d6325.jpg" width="700"/></details>
5. Scroll down to and click `Script`

   <details><summary><b>Image</b></summary><img src="https://user-images.githubusercontent.com/17693271/176352943-834277b9-19a9-4939-a103-fe4817635f6b.jpg" width="400"/></details>
6. On the `Configuration` tab, select the `Script Folder` from the dropdown menu and navigate to the folder where the file from [Step 1](#step-1-adding-the-script).
7. Select the `Script File` as the file we created, `update_card.sh`
8. Enter some script timeout - I'd recommend between 30-120 seconds
9. Optionally enter some description like `Update TitleCardMaker`.

   <details><summary><b>Image</b></summary><img src="https://user-images.githubusercontent.com/17693271/176354761-0dde0993-df35-4d18-bcb4-1d369735a4cf.jpg" height="600"/></details>

10. Go to the `Triggers` tab and toggle the `Watched` checkbox.

    <details><summary><b>Image</b></summary><img src="https://user-images.githubusercontent.com/17693271/176355039-b2160214-a3f9-48d9-bc3e-6b26f61195c9.jpg" height="500"/></details>
11. Go to the `Conditions` tab and add two conditions (replacing YOUR USERNAME with your actual username): 
    | Condition | Operator | Value |
    | :---: | :---: | :---: |
    | `Username` | `is` | YOUR USERNAME |
    | `Media Type` | `is` | `episode` |

    <details><summary><b>Image</b></summary><img src="https://user-images.githubusercontent.com/17693271/176355357-85cd1481-8856-417d-829d-e5bc458e1e6e.jpg" height="500"/></details>

    This ensures the script is only run when **you** watch an episode of TV (not anyone watching anything).
12. Go to the `Arguments` tab, expand `Watched` and in the text box enter the following:
    ```console
    {rating_key}
    ```
    <details><summary><b>Image</b></summary><img src="https://user-images.githubusercontent.com/17693271/176356064-90ec4d56-2149-4901-9a45-b35e0bf46ad3.jpg" height="500"/></details>
13. Select `Save` to exit the Notification Agent setup.
14. Finally, Plex reports episodes as "watched" when 90% of their runtime has been viewed, so Tautulli needs to be configured to match this as well. Go to `General` on the sidebar, then `TV Episode Watched Percent` and enter `90` (the other settings don't matter).

    <details><summary><b>Image</b></summary><img src="https://user-images.githubusercontent.com/17693271/176942307-adb77cfe-b63f-47eb-bd01-0e7513003d53.jpg" height="500"/></details>

---

</details>

<details><summary><h2>Step 3. Integrating with TitleCardMaker</h2></summary>

Now that Tautulli will write the rating key (think of this as a unique number the Maker can use to identify which episode you just watched) to the file (`update.txt`) every time you watch an episode of TV, the only remaining part is to tell the Maker what file to look at, and how often.

<details><Summary><h3>Docker</h3></summary>

1. You need to make sure the file we created in Step 1 is accessible _within_ the TitleCardMaker container. This means passing the volume into the container. For example, if I created `update_card.sh` at `/mnt/user/appdata/tautulli/update_card.sh`, then I need to ensure that `/mnt/user/appdata/tautulli/` is passed into the container, let's choose to mount this at `/tautulli`.
2. Now we want to define the environment variables `TCM_TAUTULLI_UPDATE_LIST` and (optionally) `TCM_TAUTULLI_UPDATE_FREQUENCY` in our Docker container so the Maker _knows_ what file to look at. In my example, this is `-e TCM_TAUTULLI_UPDATE_LIST="/tautulli/update.txt"` since the script `update_card.sh` writes to `update.txt` in that same directory. 
3. Launch the updated TitleCardMaker container. This command might look like:

   ```console
   $ docker run -dit --name TitleCardMaker \
   {...} \
   -v "/mnt/user/appdata/tautulli/":"/tautulli/" \
   -e TCM_TAUTULLI_UPDATE_LIST="/tautulli/update.txt" \
   -e TCM_TAUTULLI_UPDATE_FREQUENCY="4m" \
   collinheist/titlecardmaker:master
   ```
   Where `{...}` is the rest of your normal Docker configuration.

</details>

<details><Summary><h3>Non-Docker</h3></summary>

1. Identify the full path to the `update_card.sh` file we created in Step 1. For example, if my `update_card.sh` was at `/Documents/tautulli/update_card.sh`, then the update file would be `/Documents/tautulli/update.txt`.
2. Identify how often you want the Maker to check this file - the more frequent, the faster cards will be remade but the more processing power is spent checking the file (although minor). For this example, I'll check the file every minute (`1m`).
3. Specify this filepath and frequency as arguments to `main.py` run command. In my example, this looks like:

   ```console
   $ pipenv run python main.py --run \
   --tautulli-update-list "/Documents/tautulli/update.txt" \
   --tautulli-update-frequency 1m
   ```

---

</details>
 