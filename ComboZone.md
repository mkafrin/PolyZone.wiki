### Creating a ComboZone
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

### Exhaustive Parameter
ComboZones have access to methods like isPointInside() and helpers like onPointInOut() and onPlayerInOut(), but there is one thing that is different about them for ComboZones: they have an additional parameter, called `exhaustive`. This parameter determines whether the ComboZone will stop checking after the first zone is found to contain the point, or if it will check all the zones. The reason why this choice is available is because isPointInside() on ComboZones doesn't just return whether the point is inside the zone, but also all the zones it is inside. This could be useful if some of the zones overlap.
```lua
local isInside, insideZones = comboZone:isPointInside(GetEntityCoords(PlayerPedId()), true)
```
Therefore, if `exhaustive` is false, which it is by default, there will only ever be one zone in `insideZones`, but the check is also more performant. So if `exhaustive` is false, you can just ignore insideZones all together:
```lua
local isInside = comboZone:isPointInside(GetEntityCoords(PlayerPedId()))
```
onPointInOut() and onPlayerInOut() have this same option, and `insideZones` is passed to the callback function
```lua
comboZone:onPlayerInOut(function(isPointInside, point, insideZones)
    -- Can loop through all the zones the point is inside here
end, 500, true)
```