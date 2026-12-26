## Overview

The reward portraits are not found in the game data. They are downloaded while Heroes of the Storm is running. On Windows, the default directory that they are downloaded to is `C:\ProgramData\Blizzard Entertainment\Battle.net\Cache`.

The image files (`.wafl` files) are located two directory levels down, in subdirectories based on the file name. All file names are a SHA-256 hash of the files themselves. The first directory is the first two characters and the next directory is the next two characters.

These image files are not the individual reward portraits but the texture sheets, which contain multiple portraits in numbered slots, starting at `0`.

## Getting Started
Two things are needed:
- The texture sheet files in the Battle.net cache
- The `rewardportraitdata` JSON file, which is created with the `-e rewardportrait` option. Do not use `--localized-text extract`, since the file then does not have the names of the portraits

> [!NOTE]
> Before beginning, make sure that the cache has the latest texture sheets. Close the game and the Battle.net app, then rename or delete the `Cache` directory. Start Heroes of the Storm and wait on the main menu for it to download all files. To confirm that all files are downloaded, go to the portrait collection.

Start with [Auto-Extract](#auto-extract). Only the texture sheets that it cannot extract need [Manual Extraction](#manual-extraction).

## Auto-Extract
Run the [`portrait extract-auto`](https://github.com/HeroesToolChest/HeroesDataParser#portrait-extract-auto) command:
```
portrait extract-auto "path\to\rewardportraitdata_20000_enus.json"
```

The cache directory is only found automatically on Windows. For any other location or operating system, use the `-c, --battlenet-cache` option.

The command finds the texture sheets with the `config-files/portrait-extract.xml` file, or with another file set by the `-x, --xml-config` option. This file has the name of each texture sheet and its file name in the cache (the hash).

> [!NOTE]
> The hash file names are from the `US` region and **might** be different for other regions. They may also change when the game is updated.

The summary at the end shows the texture sheets that are missing from the cache or from the XML file. If there are any, extract them with [Manual Extraction](#manual-extraction). If a portrait was skipped because it was not found, its texture sheet in the cache may be out of date.

## Manual Extraction
This requires finding the image of each texture sheet by eye, so it may take a while if there are many of them.

### 1. Copy the images
Run the [`portrait battlenet-cache`](https://github.com/HeroesToolChest/HeroesDataParser#portrait-battlenet-cache) command. This copies the images from the Battle.net cache to an output directory and gives them the correct file extension:
```
portrait battlenet-cache -o "path\to\texture-sheets"
```

Most of the images are `.dds` files, which need an image viewer or editor that supports them, such as GIMP or Paint.NET.

The original files in the Battle.net cache are not used from this point on.

### 2. Find the names of the texture sheets
The summary of the auto-extract shows the names of the missing texture sheets. To show the names of all of them, use the [`portrait info`](https://github.com/HeroesToolChest/HeroesDataParser#portrait-info) command:
```
portrait info "path\to\rewardportraitdata_20000_enus.json" -t
```

To help with recognizing the images, this shows the first portrait of every texture sheet:
```
portrait info "path\to\rewardportraitdata_20000_enus.json" -s 0
```
Some texture sheets do not have a portrait in slot `0`. Use `-s 1` for these.

### 3. Extract the portraits
Run the [`portrait extract`](https://github.com/HeroesToolChest/HeroesDataParser#portrait-extract) command without the `-i, --texture-sheet-image` and `-c, --cache-texture-sheet-image` options:
```
portrait extract "path\to\rewardportraitdata_20000_enus.json"
```

1. Enter the name of a texture sheet, such as `ui_heroes_portraits_sheet5.png`. A table with the `Slot`, `Name`, and `Id` of its portraits is displayed.
2. Compare the table with the copied images to find the matching one. The slots go from left to right, then top to bottom, with 6 portraits in each row.
3. Enter the path of the matching image. The reward portraits are then extracted.

> [!IMPORTANT]
> Check that the image matches the texture sheet. If it is another texture sheet, the portraits are still extracted, but they have the wrong file names.

Repeat this for each missing texture sheet.

### 4. Update the XML file (optional)
Add the texture sheets that were found to a copy of the `portrait-extract.xml` file, so that they are extracted automatically the next time. Use the copy with the `-x, --xml-config` option.

```xml
<TextureSheet>
  <Image>ui_heroes_portraits_sheet5.png</Image>
  <Zero>TreasureGoblinPortrait</Zero>
  <File>cd5096f2fbaf2a93498f8195870068317fa783b1448f3c214b0b3161e6bfb05e</File>
</TextureSheet>
```
- `Image` - the name of the texture sheet
- `Zero` - the id of the portrait in slot `0`, or use `One` for slot `1`. These are optional and only help with finding the texture sheet if it is missing
- `File` - the file name of the image, without the file extension

If the texture sheet is already in the file, only change its `File` value.