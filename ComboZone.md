## Creating a ComboZone
An ComboZone is a collection of other zones, which allows you to take actions on all the zones at once. It is created by invoking the `ComboZone:Create()` method, and passing in a table of zones, and a table of options:

```lua
local points = {
    vector3(0.0, 0.0, 0.0),
    vector3(2.0, 1.0, 0.0),
    vector3(0.0, 3.0, 0.0),
}

local zones = {}

for i=1, #points do
    name = "circle_" .. tostring(i)
    zones[#zones + 1] = CircleZone:Create(points[i], 2.0, {name=name})
end

local comboZone = ComboZone:Create(zones, {
    name="combo_zone"
})
```
Notes:
* ComboZones are most useful when you have a large set of zones that all do the same thing. For example you want a circle zone around every atm in the city that when a player is inside, you can trigger some UI or allow the player to press a button to open their bank account.
* The only option a ComboZone really respects, other than `name`, is `debugPoly`. If you set `debugPoly` to true, it will draw all of the zones in the ComboZone.

### Helpers
ComboZones have access to methods like isPointInside() and helpers like onPointInOut() and onPlayerInOut(), but there is one thing that is different about them for ComboZones: they pass back the zone that was entered (and exited for onPointInOut and onPlayerInOut).
```lua
-- insideZone=the zone the point is in (or nil if isInside=false)
local isInside, insideZone = comboZone:isPointInside(GetEntityCoords(PlayerPedId()))

-- For the onPointInOut and onPlayerInOut helpers this additional value is passed to the callback
comboZone:onPlayerInOut(function(isPointInside, point, zone)
  -- zone can be nil if the player/point starts OUTSIDE of the comboZone, because onPlayerInOut will trigger once with isPointInside=false
  -- but there is no zone the player left, so zone is nil
  if zone then
    if isPointInside then
      -- zone=zone player just entered
    else
      -- zone=last zone player entered (aka zone player just left)
    end
  end
end)
```

### Exhaustive Helpers
Exhaustiveness determines whether the ComboZone will stop checking after the first zone is found to contain the point, or if it will check all the zones. This could be useful if some of the zones overlap, but is more expensive and uses more memory because it has to go through all the zones and allocate space to hold all the insideZones.
```lua
-- insideZones is a table of ALL zones the point is inside
local isInside, insideZones = comboZone:isPointInsideExhaustive(GetEntityCoords(PlayerPedId()))
```
onPointInOut() and onPlayerInOut() have this same option, and `insideZones` is passed to the callback function
```lua
comboZone:onPlayerInOutExhaustive(function(isPointInside, point, insideZones)
    -- Can loop through all the zones the point is inside here
end)
```