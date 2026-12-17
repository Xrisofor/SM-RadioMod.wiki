This is the current, supported way to publish your own music pack. It's a fully separate mod, so it survives Custom Radio updates and can be uploaded to the Workshop on its own.

> ⚠️ **Changed from older tutorials:**
> - **No `sm_cae_config.json`, DLL Injector, or `SM-CustomAudioExtension` needed anymore.** Scrap Mechanic now loads **FMOD Studio** banks (`.bank` / `.strings.bank`) natively.
> - Simply dropping an `.effectset` into your own mod folder still won't register tracks in Custom Radio on its own — Custom Radio only reads its own effectsets directly. Instead, your addon mod registers its tracks by running a small script attached to a hidden **Tool**. The game preloads every Tool's script for every mod as soon as the world/save loads (regardless of whether any player ever equips it), so your script's top-level code runs automatically and pushes your tracks into the shared `sm.radioMod` table.

---

## Quick start: using the template (fastest way)

If you don't want to build the file structure from scratch, take the ready-made template mod and swap in your own music:

📺 Template mod download: https://github.com/Xrisofor/SM-RadioMod-Example

1. Open the **Scrap Mechanic Mod Tool**, create a new mod (**Blocks and Parts** type), and give it a name.
2. Open its folder and **delete everything except `description.json`**.
3. Download the template mod from the link above and copy everything from it **except its own `description.json`** into your new mod's folder.
4. Put your audio files in `Data/Audio/` (if they aren't `.ogg` yet, you can batch-convert them with `Data/Audio/convert_to_ogg.py`).
5. Build your own FMOD banks (`.bank` and `.strings.bank`) in **FMOD Studio 2.02.05** and place them in `Data/Audio/Banks/` (see [Step 1](#1-build-your-fmod-banks)).
6. Open `Effects/Database/EffectSets/example.effectset` (you can rename it if you like) and point each effect entry to your FMOD event path (`event:/...`) (see [Step 2](#2-create-your-effectset)).
7. Open `Scripts/CustomAudio.lua` and update `myTracks` (and `sm.radioMod.playlists`) with your track metadata — name, author, cover image, duration in ms, and optional subtitles (see [Step 4](#4-write-customaudiolua) and [Calculating track duration](#calculating-track-duration)).
8. **Generate a new, unique Tool UUID** in `Tools/Database/ToolSets/tools.toolset` so your addon doesn't conflict with any other mod:
   - **Via the Mod Tool:** refresh content (*File* → refresh), then go to *Tool set* → `tools.toolset` → right-click the `uuid` field → **Generate New UUID** → save via the toolset window's *File* menu.
   - **Via an online generator:** grab a UUID from [UUID4 Generator](https://uuid4.com/) and paste it into the `"uuid"` field.
9. Replace `preview.jpg` and the cover art in `Gui/Icons/` with your own artwork.
10. **Test locally in singleplayer** with both your addon and Custom Radio enabled.
11. **Clean up before publishing:** remove the `FMOD/` project folder (or at least `.cache`, `.user`, and `Build`) so Workshop subscribers don't download your raw FMOD source project.
12. Publish (*Share → Upload to Steam*), add **Custom Radio** as a required item on the Workshop page, and mention in your description that Custom Radio is required.

If you'd rather understand every file from scratch, read on below.

---

## Folder structure

```
📁 YourAddonMod/
├── description.json
├── preview.jpg
├── Data/
│   └── Audio/
│       ├── Banks/
│       │   ├── your_pack.bank          - built FMOD Studio 2.02.05 master bank
│       │   └── your_pack.strings.bank  - built FMOD strings bank
│       ├── convert_to_ogg.py           - helper: converts .mp3/.wav/.flac/.m4a/.wma -> .ogg
│       ├── get_duration.py             - helper: prints Duration (ms) for CustomAudio.lua
│       └── convert_srt_to_json.py      - helper: converts .srt subtitles -> .json
├── Effects/
│   └── Database/
│       ├── effectsets.effectdb
│       └── EffectSets/
│           └── example.effectset       - maps effect names to FMOD event:/ paths
├── FMOD/                               - FMOD Studio project (remove before publishing!)
│   ├── README.md                       - detailed FMOD setup notes
│   └── example/ScrapMechanic.fspro
├── Gui/
│   └── Icons/
│       └── example_playlist.jpg        - cover art used by TrackInfo.Image
├── Scripts/
│   └── CustomAudio.lua                 - registers your tracks & playlists (runs automatically)
└── Tools/
    └── Database/
        ├── toolsets.tooldb
        └── ToolSets/
            └── tools.toolset           - defines the hidden Tool that runs CustomAudio.lua
```

> ⚠️ **Everything must live in this one mod.** Your `.bank` files, `.effectset`, cover images, subtitles, `tools.toolset`, and `CustomAudio.lua` must all be inside the *same* mod folder. `$CONTENT_DATA/...` paths always resolve relative to the mod's own directory.

---

## 1. Build your FMOD banks

Scrap Mechanic uses **FMOD Studio 2.02.05**. Banks built with a different version may fail to load in-game.

The template already includes a pre-configured FMOD project at `FMOD/example/ScrapMechanic.fspro` — use it directly:

1. Open `FMOD/example/ScrapMechanic.fspro` in **FMOD Studio 2.02.05** (the original game banks are already removed and a custom Master Bank is set up for Custom Radio).
2. Add your `.ogg` tracks as FMOD events under a unique path (e.g. `event:/music/your_pack_track_name`) to avoid colliding with other mods, and remove the example track event if you don't need it.
3. Make sure your new events are routed through the appropriate game mixer bus (just like the example event) and assigned to your mod's Master Bank.
4. Build the banks in FMOD Studio (`File → Build`), then copy the built `.bank` and `.strings.bank` files from `FMOD/example/Build/Banks/...` into `Data/Audio/Banks/` (replacing `example.bank` and `example.strings.bank`).

*(Optional)* If your source audio files are `.mp3`, `.wav`, `.flac`, `.m4a`, or `.wma`, you can batch-convert them to `.ogg` first using `Data/Audio/convert_to_ogg.py` (requires Python 3 and FFmpeg):

```
python Data/Audio/convert_to_ogg.py --path "C:\Path\To\Your\Audio"
```

---

## 2. Create your effectset

You don't need any custom metadata blocks in `.effectset` — display name, author, cover, duration, and subtitles are supplied by `CustomAudio.lua` in Step 4. Each track just needs one effect entry pointing to its FMOD event:

```json
{
   "Example_Playlist_Luke_Bergs_Tropical_Soul" : {
      "parameterList": {
         "volume": 1.0
      },
      "effectList" : [
         {
           "audio" :
				[
					"event:/music/luke_bergs_tropical_soul"
				],
				"type" : "audio",
            "parameters": [ "volume" ]
         }
      ]
   }
}
```

Repeat one block like this per track. Make sure the effect key (e.g. `"Example_Playlist_Luke_Bergs_Tropical_Soul"`) is unique across mods and matches `Name` in `CustomAudio.lua`.

---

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

`"showInInventory": false` keeps it hidden from the player's inventory — its only job is to host the script.

> ⚠️ **You must generate a fresh, unique `uuid` for this entry.** Do not reuse the UUID from the example mod — if two mods on the same server share a tool UUID, they will conflict.

---

## 4. Write `CustomAudio.lua`

This script runs once the world loads and pushes your tracks and playlists into `sm.radioMod`:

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
            Duration = 188688, -- Optional, but recommended. MILLISECONDS
            -- Subtitles = "Data/Audio/tropical_soul.json" -- Optional: path to .json subtitles
        }
    }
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
- `modUUID` (your mod's own `localId` from `description.json`) namespaces your tracks and playlists so they won't collide with other packs.
- `Duration` is optional, but strongly recommended — without it, the progress bar, seeking, and `SComputers` duration/position won't reflect the real track length. It must be in **milliseconds**.
- `Subtitles` (optional) accepts a path to a subtitle `.json` file generated by `Data/Audio/convert_srt_to_json.py` (or an inline SRT string). Subtitles appear both in the radio's subtitle overlay and on connected vanilla **Text Signs**.

---

## Calculating track duration

The template includes `Data/Audio/get_duration.py` to print exact durations in milliseconds, or you can calculate them by hand.

### Using `get_duration.py`

Requirements: **Python 3** and **FFmpeg** (`ffprobe`).

1. Install FFmpeg from [ffmpeg.org](https://ffmpeg.org/download.html) or via `winget install Gyan.FFmpeg` on Windows.
2. By default, the script checks `C:\Program Files\FFmpeg\ffprobe.exe` and falls back to your system `PATH`. You can also pass `--ffprobe-path`:
   ```
   python get_duration.py --ffprobe-path "D:\Tools\ffmpeg\bin\ffprobe.exe"
   ```
3. Run the script pointing `--path` at your audio folder (or run it directly inside that folder):
   ```
   python get_duration.py --path "C:\Path\To\YourAddonMod\Data\Audio"
   ```
4. It prints a table like this:
   ```
   File                                               Seconds      Duration (ms)
   ------------------------------------------------------------------------------------------
   Luke Bergs - Tropical Soul.ogg                     188.688      188688
   ```
   Copy the **Duration (ms)** value into `TrackInfo.Duration` in `Scripts/CustomAudio.lua`.

By default it scans `.ogg`, `.mp3`, `.wav`, `.flac`, `.m4a`, and `.wma` files (override with `--extensions`).

### Calculating it by hand

1. Check the track's length in minutes and seconds in any media player.
2. Convert to total seconds: `total_seconds = (minutes * 60) + seconds`.
3. Multiply by 1000 and round: `Duration_ms = round(total_seconds * 1000)`.
   - Example: 4m 2.04s → `(4 * 60 + 2.04) * 1000 = 242040` ms.

---

## Adding subtitles (optional)

Custom Radio supports synchronized subtitles/lyrics in the UI and on connected vanilla **Text Signs**.

1. Place your `.srt` subtitle file in `Data/Audio/` (or any folder in your mod).
2. Run `Data/Audio/convert_srt_to_json.py`:
   ```
   python Data/Audio/convert_srt_to_json.py --path "C:\Path\To\YourAddonMod\Data\Audio"
   ```
3. Add `Subtitles = "Data/Audio/your_song.json"` inside that track's `TrackInfo` table in `Scripts/CustomAudio.lua`.

---

## 5. Cover art

`TrackInfo.Image` and playlist `Image` just need to be paths relative to your mod's own folder (e.g. `Gui/Icons/example_playlist.jpg`).

---

## 6. Publishing

- **Remove the `FMOD/` folder** (or at least `.cache`, `.user`, and `Build`) before uploading — Scrap Mechanic only needs the built banks in `Data/Audio/Banks/`, and Steam Workshop uploads your entire mod folder.
- Test locally in singleplayer first with both your addon and Custom Radio enabled.
- Add **Custom Radio** as a required item on your mod's Workshop page and mention it in the description.

## Tips

- Prefix your effect keys and FMOD event paths with your pack name (e.g. `YourPack_...` and `event:/music/yourpack_...`) to avoid collisions with other music packs.
- `.ogg` is the recommended source audio format for FMOD Studio.
- `TrackInfo.Duration` is always measured in **milliseconds**.
