Directly editing the main mod works, but **any mod update or reinstall may overwrite your changes.** Use this only for quick local testing — for anything you plan to share, use [Creating an Addon Mod](Creating-an-Addon-Mod) instead.

> ⚠️ **Changed:**
> - **No `sm_cae_config.json`, `CAE_Volume`, `CAE_Position`, or `Effects/custom_effects.json` anymore.** Custom Radio now uses **FMOD Studio 2.02.05** banks natively.
> - Put all of your own tracks directly inside **`Effects/Database/EffectSets/custom_events.effectset`** — anything else you drop into `Database/EffectSets/` is ignored unless referenced from `game.effectset` or `custom_events.effectset`.

---

## 1. Build your FMOD banks

Scrap Mechanic uses **FMOD Studio 2.02.05**. Banks built with a different version may fail to load in-game.

1. Use the pre-configured FMOD project from [SM-RadioMod-Example](https://github.com/Xrisofor/SM-RadioMod-Example) (`FMOD/example/ScrapMechanic.fspro`), or your own FMOD Studio 2.02.05 project with a custom Master Bank (do **not** reuse existing bank GUIDs from other loaded mods).
2. Add your `.ogg` tracks as FMOD events under unique paths (e.g. `event:/music/my_track`) routed through the appropriate game mixer bus.
3. Build the banks in FMOD Studio (`File → Build`) and place `<bank_name>.bank` and `<bank_name>.strings.bank` into `Data/Audio/Banks/` inside the Custom Radio mod folder.

---

## 2. Add your tracks to `custom_events.effectset`

Open `Effects/Database/EffectSets/custom_events.effectset` and add one entry per track. Each entry's key is the internal track key used by Custom Radio, and the `radioMod` block controls how it appears in the UI:

```jsonc
{
   "Example - My Sound" : {
      "parameterList": {
         "volume": 1.0
      },
      "effectList" : [
         {
            "audio" : [
               "event:/music/my_track" // Must match an event path in your FMOD bank
            ],
            "type" : "audio",
            "parameters": [ "volume" ]
         }
      ],
      // How it appears in the Radio UI - optional,
      // but without it the track won't show a name/author/cover/progress bar
      "radioMod": {
         "Name": "Example",
         "Author": "You",
         "Image": "Gui/Icons/my_cover.jpg", // Path relative to the mod folder
         "Duration": 242040 // Track duration, IN MILLISECONDS - used for progress bar / seeking
         // "Subtitles": "Data/Audio/my_track.json" // Optional: .json subtitles (or .srt)
      }
   }
}
```

The track's key (`Example - My Sound` above) must not contain a colon (`:`), or Custom Radio will silently skip it.

---

## 3. (Optional) Add playlists

Open `Effects/playlists.json` if you want to group tracks into playlists (in addition to the automatic "All Tracks" playlist):

```jsonc
{
  "My Playlist": {
    "Tracks": [
      "Example - My Sound"
    ],
    "Name": "My Playlist",
    "Author": "You",
    "Image": "Gui/Icons/my_playlist_cover.jpg"
  }
}
```

`Tracks` must reference the exact keys you used in `custom_events.effectset`. If the file doesn't exist, Custom Radio falls back to only showing "All Tracks".

---

## 4. (Optional) Add cover art & subtitles

- **Cover art:** place album covers / track icons in `Gui/Icons/` and reference them from `radioMod.Image` / playlist `Image`.
- **Subtitles:** convert `.srt` files using `convert_srt_to_json.py` from [SM-RadioMod-Example](https://github.com/Xrisofor/SM-RadioMod-Example) and set `radioMod.Subtitles` to the `.json` path (relative to the mod folder). Subtitles will show in the UI and on connected vanilla **Text Signs**.

---

## Tips

- Make sure FMOD event paths, bank GUIDs, and track keys in `custom_events.effectset` are unique across all mods you use together to avoid conflicts.
- Use valid JSON — trailing commas or syntax errors will silently fail to load.
- `Duration` is optional but strongly recommended — without it, the progress bar and seeking won't reflect the real track length.
