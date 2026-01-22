Now you can distribute your content in a more flexible way.
If you relly on other's car mod resuorces, such as 3d model files(*.kn5) or sound banks, then you can avoid to redistibute files and "borrow" these resurces during mod installation.

How does this work?

1. You need to put `.borrow` text file into root of your car mod zip file.
2. 

#
example:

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
<what/resuorce/file.txt>: <your_car_mod_name/destination/new_file_name.md>
```

Also you can use inline parameters, filtering required resources
```

; params                      1                                 ⬇️
cars/ks_porsche_991_carrera_s/*.png: aazg_porsche_991_carrera_s/$1.png

; params                            1 2 3                                   ⬇️⬇️ ⬇️ 
cars/ks_porsche_991_carrera_s/skins/*/*.*: aazg_porsche_991_carrera_s/skins/$1/$2.$3
```