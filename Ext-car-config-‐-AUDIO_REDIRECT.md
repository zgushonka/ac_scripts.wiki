

Our mods we have to provide with sfx files, which more often than not we are do not own. Which also we have to download and store.

Problem: disk space, GUIDs maintainance, ownership.
Solution: reuse sfx files to from other existing mod via config.

UseCase:
- If you're creating a car pack, of sevaral variants of the same car.

in `/cars/<mod>/extension/ext_config.ini`
```ini
[AUDIO_REDIRECT]
CARS=tatuufa1, bmw_1m
```

- Game will start with a first sound files found.
- If no sfx found, then game will start without car's sound.
- You can remove sfx folder from your car mod.

Ref:
- `Specify car to take audio from if car audio is missing (also, missing car audio no longer causes a crash)`
https://gist.github.com/gro-ove/3847bb8612b276a3f591ab0e4374525a