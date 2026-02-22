# Making Sun Visors active via mouse click.

If you making a car mod or upgrading one existing, then you can use this tutorial to make sun visors working and activated via mouse click.

Example: [Visor Demo](https://player.vimeo.com/video/1167102855)

___
#### Prerequsists:
- you need understand how car mods are assembled for AC. Please find more info in PDFs in your AssettoCorsa's folder:
`...\SteamLibrary\steamapps\common\assettocorsa\sdk\dev\car_pipeline_2.0rev\`


____
### Tutorial
Possible use cases:
1. You are working on mod from scratch, so you can edit 3d mesh as you need.
2. Upgrading existing mod, so you want to add new functionality.

___

#### I. Setup new sun visors.

- make visors mesh (or reuse existing)
![visor](https://github.com/zgushonka/ac_scripts/blob/develop/tools/sun_visors/001_visor.png)

- find visor axis, left and right.
![visor holder](https://github.com/zgushonka/ac_scripts/blob/develop/tools/sun_visors/001_visor_handler.png)

![visor's axis](https://github.com/zgushonka/ac_scripts/blob/develop/tools/sun_visors/002_handler_axis.png)

- create Left and Right dummies
![](https://github.com/zgushonka/ac_scripts/blob/develop/tools/sun_visors/003_add_dummy.png)

- orient them at visor's axes, and point Z axis forward 
- build objects hierarchy 
You need to make sun visors meshes (separatley left and right) and nodes to control them.


- put mesh name in `ext_config.ini`:

```ini
[SCRIPT_...]
SCRIPT='ext_script.lua'
SKIP_FRAMES = 0

[MODEL_REPLACEMENT_...]
ACTIVE = 1
FILE = bmw_m3_e30.kn5    ; `<Lod_A_filename>.kn5`
HIDE = <mesh name>       ;
INSERT = sun_visors.kn5
INSERT_AFTER = COCKPIT_HR
```


- export scene (with updated original mesh if needed)
- make kn5 file and put it in `extension` folder

- add scripts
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

```lua
-- Sun Visor
-- by: zgshnk v1.05 2026 -- SPDX-License-Identifier: MIT
-- Copyright (c) 2026 zgshnk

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
    self.isFolded = true
    self.currStep = 0
    self.axis = axisX:clone()
    self.stepAngle = stepAngle
    self.targetStep = 0
    self.unfoldedTargetSteps = unfoldedTargetSteps
    self.counter = 0
    return self
end
function StepMotor:update()
    if ac.isMeshClicked(self.meshName) then
        if self.counter == 0 then
            self.counter = self.counter + 1
            return
        end
        self.isFolded = not self.isFolded
    end
    self.targetStep = self.isFolded and 0 or -self.unfoldedTargetSteps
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