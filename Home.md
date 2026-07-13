**Custom Radio** - the same familiar in-game radio, but now with support for your own custom tracks. Listen to your favorite music anywhere, any way you want!

You can add your own music in two ways:

- **[Editing the Main Mod](Editing-the-Main-Mod-(Not-Recommended))** - quick and simple, but your changes are lost every time the mod updates. Good for private/local use.
- **[Creating an Addon Mod](Creating-an-Addon-Mod)** *(Recommended)* - a separate, standalone mod that registers its tracks through a small helper script. Survives updates, and is the only supported way to publish your music pack on the Workshop.

> ⚠️ The way custom content is registered changed in a recent update. If you followed an older tutorial (one that mentions `Effects/custom_effects.json`), it is **outdated** - see the pages above for the current process.

## What you'll need either way

- A `.ogg` audio file for each track (recommended format for size/quality/load time).
- The exact duration of each track **in milliseconds** - used to draw the progress bar and let players seek through a track. You can get this quickly by running a short script (e.g. ffprobe/mutagen based) over your audio folder; it just needs to output `seconds * 1000` per file.
- Basic knowledge of JSON and the Scrap Mechanic Mod Tool.