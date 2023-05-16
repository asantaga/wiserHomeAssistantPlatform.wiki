## Code Installation

We highly recommend using [HACS Home Assistant Community Store](https://github.com/hacs), for more information on how to install HACS please see their documentation website at [https://hacs.xyz/](https://hacs.xyz/)

## Manual Code Installation

This method is best used when you want to play with the "latest and greatest" from the repository. The github repository contains two primary branches, **master** and **dev**. Master is the latest released version (and the most stable branch), whereas **dev** is the branch that we're currently working on.

1. On your server clone the github repository into a suitable directory using the following command
   git clone `https://github.com/asantaga/wiserHomeAssistantPlatform.git`

2. Change to the wiserHomeAssistantPlatform directory

3. Switch to either the master or dev branch as per your requirements (it will default to master branch after cloning).
   e.g.
   `git checkout master`
   or
   `git checkout dev`

4. Create a `custom_components` directory (if it does not already exist) within your Home Assistant config directory

5. Within the wiserHomeAssistantPlatform/custom_components directory copy the `wiser` folder to your HA installations `custom components` directory, so that you have custom_components/wiser directory with the files in.