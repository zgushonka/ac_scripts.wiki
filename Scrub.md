# Scrub radius and Caster Trail

Lua script for drawing wheel lines so you can easily check scrub properties in Assetto Corsa.



### How to use
0. For testing, you need a flat and horisontal area.

You can try this track: https://www.overtake.gg/downloads/adac-slalom-track.5267/

1. You need to put files into `data` folder of your car mod:

    1.a [scr_scrub.lua](https://github.com/zgushonka/ac_scripts/blob/develop/scripts/scrub/scr_scrub.lua)

    1.b [scr_susp_ini_reader.lua](https://github.com/zgushonka/ac_scripts/blob/develop/scripts/scrub/scr_susp_ini_reader.lua)


2. To run the script, add these lines into `script.lua` (or create the file if it doesn't exist yet).

```
-- Script assembly
-- by: zgshnk -- SPDX-License-Identifier: MIT
-- Copyright (c) 2026 zgshnk

local scr_scrub = require("scr_scrub")

function script.update(dt)
    local isStrut = false
    scr_scrub:draw(isStrut)
end
```

3. In AssettoCorsa open `CSP Debug`, open `Physics` tab, and check `Script`.

![example](https://github.com/zgushonka/ac_scripts/blob/develop/scripts/scrub/scrub.png?raw=true)

4. Don't forget to remove/disable script before releasing the car mod.

Done.