
Car mods often include SFX files that you don’t own and that users must download and store. `AUDIO_REDIRECT` lets you reuse SFX from another installed car via ext_config.ini, reducing disk usage and GUID maintenance.

Problem: disk space, GUIDs maintenance, ownership.
Solution: reuse sfx files to from other existing mod via config.

Use case:
- If you're creating a car pack, of several variants of the same car.

in `/cars/<mod>/extension/ext_config.ini`
```ini
[AUDIO_REDIRECT]
CARS=tatuufa1, bmw_1m
```

- The game will start with the first sound files it finds.
- If no sfx found, then game will start without car sound.
- You can remove sfx folder from your car mod.

Ref:
- `Specify car to take audio from if car audio is missing (also, missing car audio no longer causes a crash)`
https://gist.github.com/gro-ove/3847bb8612b276a3f591ab0e4374525a