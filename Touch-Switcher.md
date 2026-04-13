## Mouse click reaction script
You can add extra interactivity to your Assetto Corsa car mod, for example by allowing buttons to respond to mouse clicks (convenient in VR).

This is especially convenient if you’re already using extra functions. You can also change the state of car flags that are accessible in Lua.


***

**Video demo**: https://www.youtube.com/watch?v=mw8SJOrV-uY
You can find this car here: https://www.patreon.com/posts/lada-samara-vaz-155081039


**Preconditions**: some basic mod-making and Lua skills are required.

***

### How to:

You need to add and configure Lua script.

#### Option 1

1. All you need is to create an instance of `Toucher`, with mesh name and extra index:

Instead of using `extraA`, `extraB`, `extraC`, and so on, you use the letter index starting from zero.

![alphabet](https://github.com/zgushonka/ac_scripts/blob/develop/img/LetterNumbers.png?raw=true)

`local salonLight = Toucher('GEO_Light_InTop', 16)`

Here, the scrip will react to the mesh named `GEO_Light_InTop` and switch the `extraQ` flag.

2. Then add it to `function script_lightswitch`:

```lua
local function script_lightswitch(dt)
    if car.isAIControlled then return end

    salonLight:updateExtra()
end
```

***
#### Option 2
Instead of using extras, you can create a function that receives the updated switch state for you to use.

1. For example, if you want to make the hazard button react, create a function to switch its state:
```Lua
local hazard = Toucher('GEO_Hazard_Button')

local function setHazards(isOn)
    ac.setTurningLights(isOn and 3 or 0)
end
```

2. Then add it to `function script_lightswitch`:
```lua
local function script_lightswitch(dt)
    if car.isAIControlled then return end

    hazard:updateWith(setHazards)
end
```

***

## Script example
`content/cars/<your_car>/extension/scr_touchswitch.lua`

```lua
-- Touch Switcher
-- by: zgshnk v1.04 2026 -- SPDX-License-Identifier: MIT
-- Copyright (c) 2026 zgshnk

---@class Toucher
local Toucher = class('Toucher')
function Toucher:initialize(meshName, channelIndex)
    self.meshName = meshName
    self.channelIndex = channelIndex or -1
    self.isOn = false
    return self
end
function Toucher:updateExtra()
    if ac.isMeshClicked(self.meshName) then
        self.isOn = not self.isOn
        ac.setExtraSwitch(self.channelIndex, self.isOn)
    end
end
function Toucher:updateWith(func)
    if ac.isMeshClicked(self.meshName) then
        self.isOn = not self.isOn
        if func ~= nil then func(self.isOn) end
    end
end

--- Part you need to configure for your car (here you can find example from VAZ-2113 car)
local lDoor    = Toucher('{ GEO_Door_Plastic_L_In, GEO_Door_Handle_L_Out }', 0)
local rDoor    = Toucher('{ GEO_Door_Plastic_R_In, GEO_Door_Handle_R_Out }', 1)
local lWindow  = Toucher('GEO_Door_WinKnob_L', 2)
local rWindow  = Toucher('GEO_Door_WinKnob_R', 3)

local rearDoor   = Toucher('GEO_Door_Glass_Rear_In', 4)
local salonLight = Toucher('GEO_Light_InTop', 16)
local magnitola  = Toucher('GEO_Magnitola_Knob', 15)
local hazard     = Toucher('GEO_Hazard_Button')

local function setHazards(isOn)
    ac.setTurningLights(isOn and 3 or 0)
end

local function script_lightswitch(dt)
    if car.isAIControlled then return end
    lDoor:updateExtra()
    rDoor:updateExtra()

    lWindow:updateExtra()
    rWindow:updateExtra()

    rearDoor:updateExtra()
    salonLight:updateExtra()
    magnitola:updateExtra()
    hazard:updateWith(setHazards)
end
return script_lightswitch

```

***

1. Also you need to add the `ext_config.ini` file with the script launcher:

```ini
[SCRIPT_...]
SCRIPT='ext_script.lua'
```


2. Then add the Lua script assembly file `ext_script.lua` so you can add other scripts here later:

```lua
-- Script assembly
-- by: zgshnk -- SPDX-License-Identifier: MIT
-- Copyright (c) 2026 zgshnk

local scr_touchswitch   = require("scr_touchswitch")

function update(dt)
    if car.isAIControlled then return end
    scr_touchswitch(dt)
end
```

Done!

***

1. To find mesh names please use Object inspector.

2. You can find existing Lua functions here: 
`...\SteamLibrary\steamapps\common\assettocorsa\extension\internal\lua-sdk\ac_car_cphys\lib.lua`

