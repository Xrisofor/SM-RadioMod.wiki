## How to use
* Edit `sm_core_config.json` in the root directory of the mod.
* An example of how `sm_cae_config.json`` structure should look like:
```jsonc
{
  // Make the names more unique to avoid name collisions with other mods
  "soundList": {
    // You can reference the same sound multiple times, but configure it differently
    "ExampleSoundName": {
      "path": "$CONTENT_DATA/Effects/Audio/example_sound.mp3",
      "is3D": true, // Should the sound be surround
      "reverb": "MOUNTAINS", // Reverb is optional, possible parameters: GENERIC, MOUNTAINS, CAVE, UNDERWATER
    },
    "ExampleSoundName2": {
      "path": "$CONTENT_DATA/Effects/Audio/example_sound.mp3",
      "is3D": false
    }
  }
}
```

* Edit the `custom_effects.json` in the mod's ``Effects`` folder.
* An example of how `custom_effects.json`` structure should look like:
```jsonc
[
    "evangelion.effectset", // Path to the effects file example `evangelion.effectset`
    "custom_events.effectset"
]
```

* Create or edit any ``effectset`` file in the ``Database/EffectSets`` folder
* An example of how `effectset`` structure should look like:
```jsonc
{
   "Kamazz - I'm alive (RU)" : { // Effect Name
      "parameterList": {
         "CAE_Volume": 1.0, // 1.0 - Max volume
         "CAE_Pitch": 1.0, // 1.0 - Normal pitch
         "CAE_Reverb": 1.0, // 1.0 - Max reverb
         "CAE_ReverbIdx": -1.0,
         "CAE_Position": 0.0 // Measured in seconds
      },
      "effectList" : [
         {
            "delay" : 0.0,
            "name" : "Russian_Kamazz_I_Alive", // The name of the audio from the file `sm_cae_config.json`
            "type" : "audio",
            "parameters": [ "CAE_Volume", "CAE_Pitch", "CAE_Reverb", "CAE_ReverbIdx", "CAE_Position" ]
         }
      ],
      "radioMod": { // Information for the game menu
         "Name": "I'm alive", // Name of the track or album
         "Author": "Kamazz", // Author
         "Image": "Gui/Icons/phonk_playlist_one_radio.jpeg", // Cover of a track or album
         "Duration": 22 // Duration in minutes
      }
   } */
}
```