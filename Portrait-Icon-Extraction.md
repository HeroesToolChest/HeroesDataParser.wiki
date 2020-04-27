## Overview

Portrait icons are found not in the game data. They are dynamically downloaded when Heroes of the Storm is running. The default paths where they are download to are:

Windows: `C:\ProgramData\Blizzard Entertainment\Battle.net\Cache`  
macOS: `<some path>`

The files are going to be two directory structures down which are based on the file name.  All files are a 256-sha hash of the files themselves. The first directory is the first two characters and the next directory is the next two characters.

The portrait image files are the `.wafl` files.  These are simple a renamed file extension and not actually the type of file.  For the portrait files, they are `.dds`.

To obtain the portrait icons form, they must be manual extracted. To assist in extracting the portrait icons from the `.wafl` files, there are several commands available.

## Getting Started
Two things are needed first is the texture sheet files in the battle.net cache and second the reward portrait data files. The reward portrait data files can be obtained from the option `--extract-data rewardportrait`. 

In order to extract the portrait icons from the texture sheets it will involve manually matching up the texture sheets with the proper image name found in the reward portrait data.




