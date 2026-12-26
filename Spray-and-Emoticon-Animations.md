## Overview
Some sprays and emoticons are animated. When their images are extracted (`-e spray:i` or `-e emoticon:i`), two files are created for each one:
- The animated image, as an `.apng` file by default. It can be changed to `.gif`, see [Additional Settings](https://github.com/HeroesToolChest/HeroesDataParser#additional-settings)
- The original texture sheet, as a `.png` file. It has all of the frames and can be used to create a custom animation

## Animation Properties
Only animated sprays and emoticons have the `animation` property. For example, from `emoticondata`:
```json
"image": "storm_emoji_cat_blink_anim_sheet.apng",
"animation": {
  "width": 38,
  "rows": 8,
  "columns": 4,
  "texture": "storm_emoji_cat_blink_anim_sheet.png",
  "frames": 29,
  "duration": 50
}
```

| Property | Available for | Description |
| --- | --- | --- |
| `texture` | Both | The file name of the original texture sheet |
| `frames` | Both | The number of frames in the animation |
| `duration` | Both | The duration in milliseconds. For emoticons, it is how long each frame is shown. For sprays, see [Sprays](#sprays) |
| `width` | Emoticons | The width of the visible part of a frame, in pixels. It can be less than the width of the frame on the texture sheet |
| `rows` | Emoticons | The number of rows on the texture sheet |
| `columns` | Emoticons | The number of columns on the texture sheet |

## Creating Animations
The frames are ordered from left to right, then top to bottom. The animation repeats forever.

### Emoticons
The last row of the texture sheet may not be full, so use `animation.frames` for the number of frames and not `rows * columns`.

Pseudocode to get the frames from the texture sheet:
```
// load the texture sheet file
Set texture_sheet = Load(animation.texture)

// the size of each frame on the texture sheet; frame_width may not be the same as animation.width
Set frame_width = texture_sheet.width / animation.columns
Set frame_height = texture_sheet.height / animation.rows

For i = 0 to animation.frames - 1
  // the top left position of the frame; (0,0) is the top left of the texture sheet
  Set x_position = (i mod animation.columns) * frame_width
  Set y_position = floor(i / animation.columns) * frame_height

  // only animation.width is used for the width, which removes the unused space on the right side
  Set image_frame = GetRectangle(Point(x_position, y_position), Size(animation.width, frame_height))

  // in milliseconds
  Set image_frame.duration = animation.duration
End For
```

### Sprays
The frames of a spray are in a single row and use the full height of the texture sheet.

Pseudocode to get the frames from the texture sheet:
```
// load the texture sheet file
Set texture_sheet = Load(animation.texture)

Set frame_width = texture_sheet.width / animation.frames

For i = 0 to animation.frames - 1
  Set image_frame = GetRectangle(Point(i * frame_width, 0), Size(frame_width, texture_sheet.height))

  // in milliseconds; half of the duration is used
  Set image_frame.duration = animation.duration / 2
End For
```

> [!NOTE]
> These are the durations used for the extracted images. They may need to be adjusted for the animation to look correct. Some image formats and libraries also use a different unit, such as `gif`, which uses hundredths of a second (`animation.duration / 10` for emoticons and `animation.duration / 20` for sprays).