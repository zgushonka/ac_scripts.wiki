## Now you can distribute your content in a more flexible way.

If you relly on other's car mod resources, such as 3d model files(*.kn5) or sound banks, then you can avoid to redistibute files and "borrow" these resurces during mod installation.

### Why?
- So you able to publish only YOUR content.
- Significantly reduce distributed file size.

### How does this work?

ContentManager (CM) starting from `v0.8.2790.39895` is able to get additional install instructions from your zip file.
You can reuse existing on a PC content


1. You need to put `.borrow` text file into root of your car mod zip file.
2. `.borrow` works at the ContentManager's ZIP scanner level and adds virtual files to the returned list of files before copy.
3. ContentManager first copies borrowed files according to your instructions.
4. Then ContentManager copies files from your zip .

#
### example:

`aazg_porsche_991_carrera_s.zip` file content:
- `aazg_porsche_991_carrera_s` folder
- `.borrow` file

#
`.borrow` file content:
```
cars/ks_porsche_991_carrera_s/sfx/ks_porsche_991_carrera_s.bank: aazg_porsche_991_carrera_s/sfx/aazg_porsche_991_carrera_s.bank
cars/ks_porsche_991_carrera_s/*.kn5: aazg_porsche_991_carrera_s/$1.kn5
cars/ks_porsche_991_carrera_s/*.knh: aazg_porsche_991_carrera_s/$1.knh
cars/ks_porsche_991_carrera_s/*.png: aazg_porsche_991_carrera_s/$1.png
cars/ks_porsche_991_carrera_s/animations/*.ksanim: aazg_porsche_991_carrera_s/animations/$1.ksanim
cars/ks_porsche_991_carrera_s/skins/*/*.*: aazg_porsche_991_carrera_s/skins/$1/$2.$3 
```
every line is a file copy instruction:
```
<what/resuorce/file.ext>: <your_car_mod_name/destination/new_file_name.new_ext>
```

Also you can use inline parameters, filtering required resources
```

; params                     1️⃣                                ⬇️
cars/ks_porsche_991_carrera_s/*.png: aazg_porsche_991_carrera_s/$1.png

; params                           1️⃣2️⃣3️⃣                                 ⬇️⬇️ ⬇️ 
cars/ks_porsche_991_carrera_s/skins/*/*.*: aazg_porsche_991_carrera_s/skins/$1/$2.$3
```