## How to Use Custom Radio
You can **modify the main mod** or create your **own addon mod** to add custom music. Below are both methods:

### Option 1: Editing the Main Mod (Not Recommended)
Directly editing the main mod works, but **any mod update or reinstall may overwrite your changes.**

1. Edit ``sm_cae_config.json`` (located in the root of the mod directory).
This file defines your audio files and playback settings:

```jsonc
{
  // "soundList" contains all available sound effects
  "soundList": {
    // Unique name used to reference the sound in effectsets
    "ExampleSoundName": {
      "path": "$CONTENT_DATA/Effects/Audio/example_sound.mp3", // Path to your .mp3 or .ogg file
      "is3D": true, // true = sound is spatial (directional); false = stereo/2D
      "reverb": "MOUNTAINS" // Optional: ambient sound effect (GENERIC, MOUNTAINS, CAVE, UNDERWATER)
    },
    "AnotherSound": {
      "path": "$CONTENT_DATA/Effects/Audio/another.mp3", // Reuse the same file if needed
      "is3D": false // 2D sound (useful for background tracks)
    }
  }
}
```

2. Edit ``Effects/custom_effects.json``
This file lists the .effectset files you want to include:
```jsonc
[
  // These are filenames of .effectset files stored in Effects/Database/EffectSets/
  "evangelion.effectset", // You can create multiple sets for different albums or categories
  "custom_events.effectset"
]
```

3. Create or modify ``.effectset`` files in ``Effects/Database/EffectSets/``
These define how sounds are played and appear in the radio UI:
```jsonc
{
  // This is the name shown in the Custom Radio menu
  "Kamazz - I'm alive (RU)" : {
    // These are configurable parameters for this effect
    "parameterList": {
      "CAE_Volume": 1.0, // 0.0 to 1.0 — loudness
      "CAE_Pitch": 1.0, // 1.0 = normal pitch
      "CAE_Reverb": 1.0, // 0.0 to 1.0 — intensity of reverb
      "CAE_ReverbIdx": -1.0, // Optional, -1 for default
      "CAE_Position": 0.0 // Start position in seconds
    },
    // The actual playable content
    "effectList": [
      {
        "delay": 0.0, // Delay before the sound starts
        "name": "ExampleSoundName", // Must match a name in sm_cae_config.json
        "type": "audio", // Always "audio" for music
        "parameters": [ "CAE_Volume", "CAE_Pitch", "CAE_Reverb", "CAE_ReverbIdx", "CAE_Position" ]
      }
    ],
    // How it appears in the Radio UI
    "radioMod": {
      "Name": "I'm alive", // Display name of track
      "Author": "Kamazz", // Artist or creator
      "Image": "Gui/Icons/phonk_playlist_one_radio.jpeg", // Cover art path
      "Duration": 22 // Track duration in minutes (used for progress bar)
    }
  }
}
```

4. (Optional) Place custom album covers or track icons in ``Gui/Icons/``

### Option 2: Creating an Addon Mod (Recommended)
This approach avoids overwriting the main mod and allows modular content.

> ⚠️ IMPORTANT:
> If you're using your own mod with Custom Radio, it must be published and enabled in the game.
> Otherwise, [Mod Database](https://steamcommunity.com/workshop/filedetails/?id=2504530003) will not detect or load your mod.

Your mod should follow this structure:
```
📁 YourAddonMod/
├── sm_cae_config.json            ← Defines audio files
├── Effects/
│   ├── custom_effects.json       ← Lists your effectsets
│   └── Database/
│       └── EffectSets/
│           ├── your_music.effectset
├── Gui/
│   └── Icons/
│       └── your_album_cover.jpeg ← Used in radioMod.Image
```

**Details:**
* ``sm_cae_config.json``: defines audio paths and settings just like in the main mod.
* ``Effects/custom_effects.json``: lists your ``.effectset`` files to be loaded by Custom Radio.
* ``Effects/Database/EffectSets/``: must contain the ``.effectset`` files referenced above.
* ``Gui/Icons/``: contains cover images used in the radio UI (``radioMod.Image`` path).

Your addon mod will be automatically detected and loaded, as long as it follows this structure and the files are correctly formatted.

### Tips
* Make sure names in ``sm_cae_config.json`` are unique across all mods to avoid conflicts.
* Reuse audio files with different settings (e.g. pitch, volume, reverb).
* Use consistent formatting and valid JSON — trailing commas or syntax errors will cause loading to fail.
* Supported reverb types: ``GENERIC``, ``MOUNTAINS``, ``CAVE``, ``UNDERWATER``.