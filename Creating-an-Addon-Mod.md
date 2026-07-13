This is the current, supported way to publish your own music pack. It's a fully separate mod, so it survives Custom Radio updates and can be uploaded to the Workshop on its own.

> ⚠️ **Changed from older tutorials:** simply dropping an `.effectset` + `Effects/custom_effects.json` into your own mod folder **no longer works**. Custom Radio only reads `game.effectset`, `events.effectset` and `custom_events.effectset` from **its own** content folder - files sitting in *your* mod are invisible to it directly.
>
> Instead, your addon mod registers its tracks by running a small script attached to a hidden **Tool**. The game preloads every Tool's script for every mod as soon as the world/save loads - regardless of whether any player ever equips it - so your script's top-level code runs automatically and pushes your tracks into a shared table (`sm.radioMod`) that Custom Radio reads from. The player doesn't need to do anything.

## Quick start: using my template (fastest way)

If you don't want to build the file structure from scratch, you can just take my ready-made template mod and swap in your own music. This is the easiest way to get a working addon:

📺 Template mod download: https://github.com/Xrisofor/SM-RadioMod-Example

1. Open the Scrap Mechanic Mod Tool, create a new mod (Blocks & Parts type), and give it a name.
2. Open its folder and **delete everything except `description.json`.**
3. Download my template mod from the link above and copy everything from it **except its own `description.json`** into your new mod's folder.
4. Go to the `Audio` folder and replace the placeholder tracks with your own `.ogg` files.
5. Open `sm_cae_config.json` and update the entries so the names/paths match your new audio files (see [step 1](#1-register-your-audio-files) below).
6. Open `Effects/Database/EffectSets/your_music.effectset` and update it the same way - one entry per track, referencing the sound names from step 5 (see [step 2](#2-create-your-effectset)).
7. Open `Scripts/CustomAudio.lua` and replace the `myTracks` table (and the playlist at the bottom, if you use one) with your own tracks' info - name, author, cover image, duration (see [step 4](#4-write-customaudiolua); for getting the duration itself, see [Calculating track duration](#calculating-track-duration) - the template's `Audio` folder includes `get_duration.py` to help with this).
8. **Generate a new, unique Tool UUID** so your addon doesn't conflict with mine or anyone else's - there are two ways to do this:
   - **Via the Mod Tool:** open the Mod Tool, use the secondary "File" button to refresh the content, then go to *Tool set* → your `.toolset` → the `uuid` field → right-click it → **Generate New UUID**. Then use the "File" menu on the toolset window to save the changes.
   - **Via an online generator:** open [UUID4 Generator](https://uuid4.com/), copy the generated UUID, and paste it into the `"uuid"` field of `tools.toolset` yourself.
9. Replace `preview.jpg` (or your cover art in `Gui/Icons`) with your own artwork.
10. **Test locally in singleplayer** first - load a world with both your addon and Custom Radio enabled, and confirm your tracks/playlist show up correctly in the radio.
11. Publish (Share → Upload to Steam), then add **Custom Radio** as a required item via "Add/remove required items", and mention in your Workshop description that Custom Radio is required to use the pack.

If you'd rather understand every file from scratch instead of starting from the template, read on below.

## Folder structure

```
📁 YourAddonMod/
├── description.json
├── Scripts/
│   └── CustomAudio.lua - registers your tracks & playlists (runs automatically)
├── Tools/
│   └── Database/
│       └── ToolSets/
│           └── tools.toolset - defines the hidden Tool that carries the script above
├── sm_cae_config.json - defines your audio files, same as in the main mod
├── Audio/
│   └── your_song.ogg
├── Effects/
│   └── Database/
│       └── EffectSets/
│           └── your_music.effectset - plain effect definitions, no "radioMod" needed here
└── Gui/
    └── Icons/
        └── your_album_cover.jpeg - used by TrackInfo.Image below (path/folder is just a convention, see step 5)
```

> ⚠️ **Everything must live in this one mod.** Your `.ogg` files, `sm_cae_config.json`, and `.effectset` all need to be inside the *same* mod folder as `tools.toolset` and `CustomAudio.lua`. All of these paths (`$CONTENT_DATA/...`) resolve relative to that mod's own folder - you can't point them at, or split them across, a different mod's content, even if that other mod also adds music. If you want to bundle tracks from another pack, copy their audio/effect files into your own addon mod as well.

## 1. Register your audio files

`sm_cae_config.json` works exactly like in the main mod:

```jsonc
{
  "soundList": {
    "Example_Luke_Bergs_Tropical_Soul_RadioMod": {
      "path": "$CONTENT_DATA/Audio/Luke_Bergs_Tropical_Soul.ogg",
      "is3D": true
    }
  }
}
```

Keep these names unique across all mods (to avoid conflicts). Prefixing them with something related to your pack - like `Example_...` or `YourModName_...`, as above - isn't required, it's just a convenient way to tell your names apart from other packs' at a glance.

## 2. Create your effectset

Unlike Option 1, you **don't** need a `radioMod` block here - the track's display name, author, cover and duration are supplied by the script in step 4 instead. Keep this file as simple as possible:

```jsonc
{
  "Example_Playlist_Luke_Bergs_Tropical_Soul": {
    "parameterList": {
      "CAE_Volume": 1.0, // 1.0 - max volume
      "CAE_Position": 0.0 // Measured in milliseconds
    },
    "effectList": [
      {
        "name": "Example_Luke_Bergs_Tropical_Soul_RadioMod", // Must match sm_cae_config.json
        "type": "audio",
        "parameters": [ "CAE_Volume", "CAE_Position" ]
      }
    ]
  }
}
```

Repeat one block like this per track. You can add more `CAE_*` parameters (`CAE_Pitch`, `CAE_Reverb`, `CAE_ReverbIdx`) the same way as in Option 1 if you need them.

## 3. Create the Tool that carries your script

`Tools/Database/ToolSets/tools.toolset`:

```json
{
   "toolList" : [
      {
         "name" : "tool_custom_music",
         "previewRenderable" : "$GAME_DATA/Character/Char_Tools/char_connecttool_preview.rend",
         "previewRotation": [1, 0, 0, 0, 0, -1, 0, 1, 0],
         "script" : {
            "class" : "CustomAudio",
            "data" : {},
            "file" : "$CONTENT_DATA/Scripts/CustomAudio.lua"
         },
         "showInInventory" : false,
         "uuid" : "GENERATE-YOUR-OWN-UUID-HERE"
      }
   ]
}
```

`"showInInventory": false` keeps it hidden from the player's inventory - its only job is to host the script.

> ⚠️ **You must generate a fresh, unique `uuid` for this entry.** Do not copy the one from an example mod - if two mods on the same server use the same tool UUID, they will conflict (the game treats it as the same tool trying to be defined twice, and one script may fail to run or overwrite the other). Two ways to generate one:
> - **Via the Mod Tool:** refresh the content ("File" button), then *Tool set* → your `.toolset` → right-click the `uuid` field → **Generate New UUID** → save via the toolset window's "File" menu.
> - **Via an online generator:** grab one from [UUID4 Generator](https://uuid4.com/) and paste it into the `"uuid"` field yourself.

## 4. Write `CustomAudio.lua`

This script runs once the world loads and pushes your tracks and playlists into the shared `sm.radioMod` table:

```lua
CustomAudio = class()

local modUUID = sm.json.open("$CONTENT_DATA/description.json").localId

sm.radioMod = sm.radioMod or {}
sm.radioMod.tracks = sm.radioMod.tracks or {}
sm.radioMod.playlists = sm.radioMod.playlists or {}

local myTracks = {
    {
        Name = "Example_Playlist_Luke_Bergs_Tropical_Soul", -- must match the key in your .effectset
        ModUUID = modUUID,
        TrackInfo = {
            Name = "Tropical Soul", -- shown in the radio UI
            Author = "Luke Bergs",
            Image = "Gui/Icons/example_playlist.jpg",
            Duration = 188688 -- Optional, but recommended. MILLISECONDS
        }
    },
    -- ...one entry per track
}

for _, track in ipairs(myTracks) do
    table.insert(sm.radioMod.tracks, track)
end

-- Optional: group your tracks into a playlist
sm.radioMod.playlists["Example"] = {
    Tracks = {
        "Example_Playlist_Luke_Bergs_Tropical_Soul",
        -- ...same keys as above, in playback order
    },
    Name = "Example Playlist",
    Author = "You",
    Image = "Gui/Icons/example_playlist.jpg",
    ModUUID = modUUID
}
```

Notes:
- `modUUID` (your mod's own `localId` from `description.json`) is attached to every track/playlist so Custom Radio can namespace the track's internal key and avoid collisions with other addon mods using the same track name.
- `Duration` is optional but strongly recommended - without it the progress bar and seeking won't reflect the real track length. It must be in **milliseconds**. Getting this right by hand is tedious; it's much easier to run any small script over your `Audio` folder that reads each file's length and multiplies seconds by 1000, then paste the results in.
- You can register as many tracks and playlists as you like from a single script - just keep adding entries to `myTracks` and `sm.radioMod.playlists`.

## Calculating track duration

`Duration` is optional, but if you want an accurate progress/seek bar you'll need each track's length in **milliseconds**. The template includes `get_duration.py` inside the `Audio` folder to do this for you - or you can calculate it by hand.

### Using `get_duration.py`

Requirements: **Python 3**, and **FFmpeg** installed (the script specifically needs `ffprobe`, which comes bundled with FFmpeg).

1. Install FFmpeg if you don't already have it - grab a build from [ffmpeg.org](https://ffmpeg.org/download.html), or install it with a package manager, e.g. `winget install Gyan.FFmpeg` on Windows.
2. By default, the script looks for `ffprobe.exe` at `C:\Program Files\FFmpeg\ffprobe.exe`. If yours is somewhere else (or already in your system PATH), point at it with `--ffprobe-path`:
   ```
   python get_duration.py --ffprobe-path "D:\Tools\ffmpeg\bin\ffprobe.exe"
   ```
3. Run the script, pointing `--path` at your `Audio` folder (or just run it from inside that folder, since it defaults to the current directory):
   ```
   python get_duration.py --path "C:\Path\To\YourAddonMod\Audio"
   ```
4. It prints a table like this for every audio file it finds:
   ```
   File                                               Seconds      Duration (ms)
   ------------------------------------------------------------------------------------------
   Luke_Bergs_Tropical_Soul.ogg                       188.688      188688
   ```
   Copy the number from the **Duration (ms)** column straight into the matching track's `Duration` field in `CustomAudio.lua`.

By default it scans `.ogg`, `.mp3`, `.wav` and `.flac` files; use `--extensions` to change that if needed.

### Calculating it by hand (no script needed)

1. Find your track's length in minutes and seconds - any media player, or your audio editor (Audacity, VLC, etc.), will show this.
2. Convert it to total seconds:
   ```
   total_seconds = (minutes * 60) + seconds
   ```
3. If the leftover fraction of a second isn't already plain decimal seconds - for example, if you got it as frames from a video editor - convert it to a fraction of a second first:
   ```
   fractional_seconds = leftover_units / units_per_second
   ```
   E.g. 24 leftover frames at 60 FPS → `24 / 60 = 0.4` seconds.
4. Multiply by 1000 and round to the nearest whole number:
   ```
   Duration_ms = round(total_seconds * 1000)
   ```
   Example: a track that's 4 minutes and 2.04 seconds long → `(4 * 60 + 2.04) * 1000 = 242040` ms.

Paste that final number into the `Duration` field.

## 5. Cover art

`TrackInfo.Image` / playlist `Image` just needs to be a path relative to your mod's own folder - it doesn't have to live under `Gui/Icons/`, that's just a common convention to keep art separate from other assets. Use whatever folder layout makes it easiest for you to tell your tracks' covers apart from your other images.

## 6. Publishing

- Add **Custom Radio** as a required dependency on your mod's Workshop page (or at least clearly mention in the description that it's required) - the Mod Database check some older guides mention is no longer relevant; what matters is that players have Custom Radio subscribed and enabled alongside your pack.
- Test locally in singleplayer first: load into a world with both mods enabled and confirm your tracks/playlist show up in the radio.

## Tips

- Keeping sound/track names unique across mods matters; prefixing them (e.g. `Evangelion_...` or `YourModName_...`) isn't required, but it's the easiest way to tell them apart from other addon packs' names at a glance.
- `.ogg` is the recommended audio format (good size/quality balance and load time compared to `.mp3`/`.wav`).
- Supported reverb types (if you use `CAE_Reverb`/`reverb`): `GENERIC`, `MOUNTAINS`, `CAVE`, `UNDERWATER`.
- Both `CAE_Position` and `TrackInfo.Duration` are measured in **milliseconds**.