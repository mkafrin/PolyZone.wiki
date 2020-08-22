### Creating an EntityZone Instance
An EntityZone is created by invoking the EntityZone:Create() method, and passing in an entity (Ped, Vehicle, etc) and a table of options:

```lua
local vehicle = GetVehiclePedIsIn(PlayerPedId())
local entityZone = EntityZone:Create(vehicle, {
    name="entity_zone",
    debugPoly=false,
})
```

Reminder: `@PolyZone/BoxZone.lua` and `@PolyZone/EntityZone.lua` must be included in your __resource.lua or fxmanifest.lua, in that order

Note: EntityZones follow the position and rotation of the entity. EntityZones don't use the grid optimization, since all EntityZones are simple bounding boxes. Because of this, use the `debugPoly` option to enable debug drawing, instead of `debugGrid`. Any option that can be passed into BoxZones can be passed into EntityZones, though any grid related options and minZ/maxZ are ignored. There's one additional option for EntityZones, seen in the table below.

### Options for a PolyZone Instance Around an Entity

| Property | Type    | &nbsp;&nbsp;&nbsp;&nbsp;Default&nbsp;&nbsp;&nbsp;&nbsp; | Required | Description                                                                                                                                                                                                                                                                        |
|----------|---------|---------------------------------------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| useZ     | Boolean | false                                                   | false    | You can't specify a minZ or maxZ for EntityZones. Instead, they will be automatically calculated if you set this option to true                                                                                                                                                   |

### onEntityDamaged Helper
It may be useful to know when the entity associated with an EntityZone is damaged or is destroyed/dies, and do something with that info. The `onEntityDamaged` helper can provide this information. `onEntityDamaged` takes a callback function that is run anytime the entity associated with an EntityZone is damaged, and passes some additional information to the callback. It is used as follows:

```lua
entity_zone:onEntityDamaged(function(entityDied, attacker, weaponHash, isMelee)
    -- Do stuff here!
    -- You could destroy the zone when the entity is destroyed for example:
    if entityDied then entity_zone:destroy() end
end)
```
Note: This is event-based and therefore does not run per-frame or at any regular interval. It will trigger the moment any damage to the entity occurs. This helper can only be used on EntityZones and will trigger an error if used on any other zone.