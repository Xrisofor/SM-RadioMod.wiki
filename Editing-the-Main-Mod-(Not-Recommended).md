# Option 1: Editing the Main Mod (Not Recommended)

Directly editing the main mod works, but **any mod update or reinstall may overwrite your changes.** Use this only for quick local testing - for anything you plan to share, use [Creating an Addon Mod](Creating-an-Addon-Mod) instead.

> ⚠️ **Changed:** there is no longer an `Effects/custom_effects.json` list of effectset files to include. Custom Radio now loads three effectset files by fixed name, in this order:
> `Effects/Database/EffectSets/game.effectset`, `events.effectset`, and `custom_events.effectset`.
> Put all of your own tracks directly inside **`custom_events.effectset`** - anything else you drop into `Database/EffectSets/` is ignored unless you reference it from one of those three files.

## 1. Register your audio files

Edit `sm_cae_config.json` (located in the root of the mod directory). This file defines your audio files and playback settings:

```jsonc
{
  // Make the names more unique to avoid name collisions with other mods
  "soundList": {
    // You can reference the same sound multiple times, but configure it differently
    "Evangelion_Cruel_Angels_Thesis_RadioMod": {
      "path": "$CONTENT_DATA/Audio/01_Cruel_Angels_Thesis_Directors_Edit_Version.ogg", // Path to your .ogg (or .mp3/.wav) file
      "is3D": true, // true = sound is spatial (directional); false = stereo/2D
      "reverb": "MOUNTAINS" //Reverb is optional, possible parameters: GENERIC, MOUNTAINS, CAVE, UNDERWATER
    },
    "Evangelion_Fly_Me_To_The_Moon_RadioMod": {
      "path": "$CONTENT_DATA/Audio/02_Fly_Me_To_The_Moon.ogg",
      "is3D": false // 2D sound (useful for background tracks)
    }
  }
}
```

Keep names unique across all mods to avoid conflicts.

## 2. Add your tracks to `custom_events.effectset`

Open (or create) `Effects/Database/EffectSets/custom_events.effectset` and add one entry per track. Each entry's key is the internal track name shown to Custom Radio; the `radioMod` block is what actually shows up in the radio UI:

```jsonc
{
  "Evangelion_Playlist_Cruel_Angels_Thesis": {
    // Configurable parameters for this effect
    "parameterList": {
      "CAE_Volume": 1.0, // 1.0 - max volume
      "CAE_Position": 0.0 // Measured in seconds
    },
    // The actual playable content
    "effectList": [
      {
        "delay": 0.0,
        "name": "Evangelion_Cruel_Angels_Thesis_RadioMod", // Must match a name in sm_cae_config.json
        "type": "audio",
        "parameters": [ "CAE_Volume", "CAE_Position" ]
      }
    ],
    // How it appears in the Radio UI - this whole block is optional,
    // but without it the track won't show a name/author/cover/progress bar
    "radioMod": {
      "Name": "Cruel Angel's Thesis", // Display name of the track
      "Author": "Yoko Takahashi", // Artist or creator
      "Image": "Gui/Icons/evangelion_playlist.jpeg", // The path to the cover is relative to the folder with the mod
      "Duration": 242040 // Track duration, IN MILLISECONDS - used for the progress bar / seeking
    }
  }
}
```

The track's key (`Evangelion_Playlist_Cruel_Angels_Thesis` above) must not contain a colon (`:`), or Custom Radio will silently skip it.

## 3. (Optional) Add playlists

Open (or create) the `Effects/playlists.json` file if you want to group tracks into playlists (in addition to the automatic "All Tracks" playlist):

```jsonc
{
  "My Playlist": {
    "Tracks": [
      "Evangelion_Playlist_Cruel_Angels_Thesis",
      "Evangelion_Playlist_Fly_Me_To_The_Moon"
    ],
    "Name": "My Playlist",
    "Author": "You",
    "Image": "Gui/Icons/my_playlist_cover.jpeg"
  }
}
```

`Tracks` must reference the exact keys you used in `custom_events.effectset`. If the file doesn't exist, Custom Radio just falls back to only showing "All Tracks".

## 4. (Optional) Add cover art

Place album covers / track icons in `Gui/Icons/` and reference them from `radioMod.Image` / playlist `Image` fields.

## Tips

- Make sure names in `sm_cae_config.json` and track keys in `custom_events.effectset` are unique across all mods you use together, to avoid conflicts.
- You can reuse the same audio file with different playback settings (pitch, volume, reverb).
- Use valid JSON - trailing commas or syntax errors will silently fail to load.
- Supported reverb types: `GENERIC`, `MOUNTAINS`, `CAVE`, `UNDERWATER`.
- `Duration` is optional but strongly recommended - without it the progress bar and seeking won't reflect the real track length.
