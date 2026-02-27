# Ackermann

Lua script for drawing wheel lines so you can easily check Ackermann geometry in Assetto Corsa.



### How to use
0. For testing, you need a flat and horisontal area.

You can try this track: https://www.overtake.gg/downloads/adac-slalom-track.5267/

1. You need to put [scr_ackermann.lua](https://github.com/zgushonka/ac_scripts/blob/develop/scripts/ackermann/scr_ackermann.lua) into `data` folder of your car mod.

2. To run the script, add these lines into `script.lua` (or create the file if it doesn't exist yet).

```
-- Script assembly
-- by: zgshnk -- SPDX-License-Identifier: MIT
-- Copyright (c) 2026 zgshnk

local scr_ackermann = require("scr_ackermann")

function script.update(dt)
    scr_ackermann:draw()
end
```

3. In AssettoCorsa open `CSP Debug`, open `Physics` tab, and check `Script` and `Wheel outlines`.

![example](https://github.com/zgushonka/ac_scripts/blob/develop/scripts/ackermann/ackermann_test_02.jpg?raw=true)

4. You might need to offset rear axle line for some cars. In that case, add an offset value in meters:
```
    scr_ackermann:draw(-1.0)
```

5. Don't forget to remove/disable script before releasing the car mod.

Done.
