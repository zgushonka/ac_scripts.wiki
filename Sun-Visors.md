# Enable sun visors via mouse click.

If you are making a car mod or upgrading an existing one, then you can use this tutorial to make sun visors working and activated via mouse click.

Example: https://jumpshare.com/share/NLoiNhueYlvECNSQD37G
___
#### Prerequisites:
- you need to understand how car mods are assembled for AC. 
- be able to work with 3d model and know for to export it to kn5

Please find more info in PDFs in your AssettoCorsa's folder:
`...\SteamLibrary\steamapps\common\assettocorsa\sdk\dev\car_pipeline_2.0rev\`


____
### Tutorial

You need to make sun visors meshes (separately left and right) and nodes to control them.

Possible use cases:

I. You are working on mod from scratch, so you can edit 3d mesh as you need.

II. Upgrading existing mod, so you want to add new functionality.


For Flow I please add SunVisors mesh `GEO_SunVisor_L` and `GEO_SunVisor_R`, and control nodes named: `HLP_Sun_L` and `HLP_Sun_R`. If you want to use other names, then please update corresponding strings in the `scr_sun_visors.lua` script.

For flow II you also make a `kn5` file, with sun visors. Later you'll insert it in a car using `ext_config.ini`.
___

#### Setup new sun visors.

- make visors mesh (or reuse existing):

![visor](https://github.com/zgushonka/ac_scripts/blob/develop/tools/sun_visors/001_visor.png)

- find visor axis, left and right:

![visor holder](https://github.com/zgushonka/ac_scripts/blob/develop/tools/sun_visors/001_visor_handler.png)

![visor's axis](https://github.com/zgushonka/ac_scripts/blob/develop/tools/sun_visors/002_handler_axis.png)

- add Left and Right dummies and axes center (only one presented on the image)
- orient them at visor's axes, and point Z axis forward (blue)

![](https://github.com/zgushonka/ac_scripts/blob/develop/tools/sun_visors/003_add_dummy.png)

- assembly:

![](https://github.com/zgushonka/ac_scripts/blob/develop/tools/sun_visors/004_add_visor.png)

- remove or hide axis helper (we don't need it to export):

![](https://github.com/zgushonka/ac_scripts/blob/develop/tools/sun_visors/005_remove_axis.png)

- create node at `COCKPIT_HR` location and build objects hierarchy:
Please note: Orient your nodes Z axis forward !

![](https://github.com/zgushonka/ac_scripts/blob/develop/tools/sun_visors/006_visors_scene.png)

![](https://github.com/zgushonka/ac_scripts/blob/develop/tools/sun_visors/007_visors_hierarchy.png)


- for flow II your export might look like this:

![](https://github.com/zgushonka/ac_scripts/blob/develop/tools/sun_visors/008_visors_mesh_hierarchy.png)

Please note that original mesh (with deleted sun visors parts) needs to retain its own hierarchy after `COCKPIT_HR`.

___
For flow II you need to hide original mesh and insert newly created.

- Update `ext_config.ini`:

```ini
[SCRIPT_...]
SCRIPT='ext_script.lua'
SKIP_FRAMES = 0

[MODEL_REPLACEMENT_...]
ACTIVE = 1
FILE = bmw_m3_e30.kn5            ; `<Lod_A_filename>.kn5`
HIDE = polymsh_extracted15_SUB4  ; example name
INSERT = sun_visors.kn5
INSERT_AFTER = COCKPIT_HR
```

- export scene to FBX
- make kn5 file and put it in `extension` folder
(also please check export automation example [here](https://www.youtube.com/watch?v=57a3QnL-i2s))

#### Scripts
- add two scripts to `extension` folder

`ext_script.lua`:
```lua
-- Script assembly
-- by: zgshnk -- SPDX-License-Identifier: MIT
-- Copyright (c) 2026 zgshnk
local script_sun_visors  = require("scr_sun_visors")

function update(dt)
    if car.isAIControlled then return end
    script_sun_visors(dt)
end
```

`scr_sun_visors.lua`
```lua
-- Sun Visor
-- by: zgshnk v1.06 2026 -- SPDX-License-Identifier: MIT
-- Copyright (c) 2026 zgshnk
-- Source link: https://github.com/zgushonka/ac_scripts/wiki/Sun-Visors

local maxAngle = 140
local durationSec = 0.5
--
local maxAngleRad = const(math.rad(maxAngle))
local targetFps = 100
local axisX = vec3( 1, 0, 0)
local unfoldedTargetSteps = const(durationSec * targetFps)
local stepAngle = const(maxAngleRad / unfoldedTargetSteps)
--
---@class StepMotor
local StepMotor = class('StepMotor')
function StepMotor:setup(nodeName, meshName)
    self.nodeName = nodeName
    self.meshName = meshName
    self.node = ac.findNodes("{"..nodeName.."}")
    self.axis = axisX:clone()
    self.stepAngle = stepAngle
    self.unfoldedTargetSteps = unfoldedTargetSteps
    self.targetStep = 0
    self.currStep = 0
    self.counter = 0
    self.isFolded = true
    return self
end
function StepMotor:update()
    if ac.isMeshClicked(self.meshName) then
        if self.counter == 0 then
            self.counter = self.counter + 1
            return
        end
        self.isFolded = not self.isFolded
        self.targetStep = self.isFolded and 0 or -self.unfoldedTargetSteps
    end
    if self.targetStep == self.currStep then return end
    self:rotate()
end
function StepMotor:rotate()
    local dir = (self.targetStep < self.currStep) and -1 or 1
    self.node:rotate(self.axis, self.stepAngle * dir)
    self.currStep = self.currStep + dir
end
--
local sunVisorL = StepMotor():setup('HLP_Sun_L', 'GEO_SunVisor_L')
local sunVisorR = StepMotor():setup('HLP_Sun_R', 'GEO_SunVisor_R')
local function script_sunvisors(dt)
    if car.isAIControlled then return end
    sunVisorL:update()
    sunVisorR:update()
end
return script_sunvisors
```

You can tune unfolded angle, and animation duration in lua file:
```
local maxAngle = 140
local durationSec = 0.5
```

Please note: animation duration depends on your FPS, so real duration will vary a bit.


Result:
https://jumpshare.com/share/8nBLEq1HOZ6SM4NROx43

Thank you for reading.
Hope this is helpful.
 