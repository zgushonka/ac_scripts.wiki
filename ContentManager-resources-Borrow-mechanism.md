## Now you can distribute your content in a more flexible way.

If you rely on other car mod resources — such as 3D model files (*.kn5) or sound banks — you can avoid redistributing those files by borrowing them during mod installation, using content already present on the user’s PC.

### Why?
- You only publish your own content.
- Distributed file size is significantly smaller.
- You can avoid manual installation instructions for your mod.
- You can avoid writing and debugging install scripts yourself, and focus on your content.


### How does it work?

Starting from **Content Manager (CM)** [v0.8.2790.39895](https://github.com/zgushonka/ac_scripts/blob/develop/img/01_1_update_main_CM.png?raw=true) (late 2025), CM can read additional installation instructions from your mod’s ZIP file. This allows you to **reuse content already present on the user’s PC**.

**The user simply downloads your ZIP file and drags it into Content Manager — that’s it.**

Installation via URL link is also available.

### How to use?

0. Use a standard ZIP archive. (Avoid .7z / RAR formats.).
1. To enable this, place a `.borrow` text file in the root of your car mod ZIP.
2. `.borrow` works at the CM's ZIP scanner level and adds virtual files to the returned list of files before copying.
3. CM first copies the borrowed files according to your instructions, and then copies the files from your ZIP.

### Use case
You can create a car mod only with three files now: 
1. `.borrow` will take all the resources from donor car mod.
2. `data.acd` file with YOUR car data.
3. **A** `sfx\GUIDs.txt` sound map file. (You can create it with CM)

you can reuse sound with other option:

3. **B** Alternatively, you can use [AUDIO_REDIRECT](https://github.com/zgushonka/ac_scripts/wiki/Ext-car-config-%E2%80%90-AUDIO_REDIRECT)

So your ZIP might be only a few kB. Isn't it awesome?


### Example:

`aazg_porsche_991_carrera_s.zip` file content:
- `aazg_porsche_991_carrera_s` folder
- `.borrow` file


`.borrow` file content:
```
cars/ks_porsche_991_carrera_s/sfx/ks_porsche_991_carrera_s.bank: aazg_porsche_991_carrera_s/sfx/aazg_porsche_991_carrera_s.bank
cars/ks_porsche_991_carrera_s/*.kn5: aazg_porsche_991_carrera_s/$1.kn5
cars/ks_porsche_991_carrera_s/*.knh: aazg_porsche_991_carrera_s/$1.knh
cars/ks_porsche_991_carrera_s/*.png: aazg_porsche_991_carrera_s/$1.png
cars/ks_porsche_991_carrera_s/animations/*.ksanim: aazg_porsche_991_carrera_s/animations/$1.ksanim
cars/ks_porsche_991_carrera_s/skins/*/*.*: aazg_porsche_991_carrera_s/skins/$1/$2.$3 
```
Let's check what the first line does:
- CM will look for file `ks_porsche_991_carrera_s.bank` at its path.
- If found, CM copies the file with the new name.

Next lines:
- All *.kn5 files will be copied in your car mod folder with same names.
- copy all `*.knh` files
- copy all `*.png` files
- copy animation files

The last line:
- copy all skins folder and files

#### Done!


Every line is a file copy instruction:
```
<what/resource/file.ext>: <your_car_mod_name/destination/new_file_name.new_ext>
```

Also you can use inline parameters to include and/or filter required resources.
```
; params                          1️⃣ 2️⃣ 3️⃣                                 ⬇️ ⬇️ ⬇️ 
cars/ks_porsche_991_carrera_s/skins/*/*.*: aazg_porsche_991_carrera_s/skins/$1/$2.$3

; params                      1️⃣                                 ⬇️
cars/ks_porsche_991_carrera_s/*.png: aazg_porsche_991_carrera_s/$1.png
```


### Working example
You can check this free mod as an example:


https://www.patreon.com/posts/porsche-boxster-143250527