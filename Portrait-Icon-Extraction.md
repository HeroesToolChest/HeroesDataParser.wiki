## Overview

Portrait icons are found not in the game data. They are dynamically downloaded when Heroes of the Storm is running. The default paths where they are download to are:

Windows: `C:\ProgramData\Blizzard Entertainment\Battle.net\Cache`  
macOS: `<some path>`

The files are going to be two directory structures down which are based on the file name.  All file names are a 256-sha hash of the files themselves. The first directory is the first two characters and the next directory is the next two characters.

Image files are the `.wafl` files.  These are simply a renamed file extension and not actually the type of file.  For the portrait texture sheet files, they are `.dds`.

To obtain the portrait icons from the texture sheets, they must be manual extracted. To assist in extracting the portrait icons from the `.wafl` files, there are several portrait commands available.

## Getting Started
Two things are needed, first is the texture sheet files in the battle.net cache and second is the reward portrait data files. The reward portrait data files can be obtained from the option `--extract-data rewardportrait`. 

In order to extract the portrait icons from the texture sheets it will involve manually matching up the texture sheets with the proper texture sheet image name found in the reward portrait data.

**Before beginning, to ensure that the latest and correct texture sheets are being found either rename the `cache` folder or completely delete it. Then start Heroes of the Storm and wait for it to download all files (this is in the game not the Battle.net launcher). To confirm all files are downloaded go to the portrait collection.**

To get a jump start on the portrait extraction, start with the [Auto-Extract](https://github.com/HeroesToolChest/HeroesDataParser/wiki/Portrait-Icon-Extraction/_edit#auto-extract) section, otherwise (more here to come....).

## Auto-Extract
The `portrait-auto-extract` command works by reading from the `portrait-auto-extract.xml` file (or through another file set by the `--xml-auto-extract` option). This file contains a collection of the portrait texture sheet image names along with the original texture sheet file name (the hash name). The Zero element is the name of the first portrait icon in the texture sheet (slot 0). It's used to confirm the correct texture sheet.

**Before running the command keep in mind the following!**
- The hash file names are from the `US` region, they are most likely the same for `EU` and `KR`. `CN` **might** be different.

Run the command and wait for it to finish.
