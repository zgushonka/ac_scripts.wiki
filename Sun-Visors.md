# Making Sun Visors active via mouse click.

If you making a car mod or upgrading one existing, then you can use this tutorial to make sun visors working and activated via mouse click.

Example:

[![Visor Demo](sunVisor.mp4)](https://player.vimeo.com/video/1167102855)

<div style="padding:64.55% 0 0 0;position:relative;"><iframe src="https://player.vimeo.com/video/1167102855?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture; clipboard-write; encrypted-media; web-share" referrerpolicy="strict-origin-when-cross-origin" style="position:absolute;top:0;left:0;width:100%;height:100%;" title="sunVisor"></iframe></div><script src="https://player.vimeo.com/api/player.js"></script>
___
#### Prerequsists:
- you need understand how car mods are assembled for AC. Please find more info in PDFs in your AssettoCorsa's folder:
`...\SteamLibrary\steamapps\common\assettocorsa\sdk\dev\car_pipeline_2.0rev\`


____
### Tutorial
Replacing existing sun visors flow:

- store mesh name(s)
- remove sun visors geo from original mesh
- put mesh name in `ext_config.ini`:

```ini
[SCRIPT_...]
SCRIPT='ext_script.lua'
SKIP_FRAMES = 0

[MODEL_REPLACEMENT_...]
ACTIVE = 1
FILE = bmw_m3_e30.kn5    ; `<Lod_A_filename>.kn5`
HIDE = <mesh name> ; 
INSERT = sun_visors.kn5
INSERT_AFTER = COCKPIT_HR
```

#### Setup new sun visors

- make visors mesh (or reuse existing)
- find visor axis, left and right
- create LandR dummies
- orient them at visor's axes, and point Z axis forward 
- build objects hierarchy 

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