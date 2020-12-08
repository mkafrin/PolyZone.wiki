## Additional Helper Functions
There are a few additional helper functions that expose some internal variables, in case you might have a use for them. These functions are all based on the bounding box that surrounds the zone and are:

`getBoundingBoxMin()` - Minimum x and y of the bounding box **(works on PolyZone)** \
`getBoundingBoxMax()` - Maximum x and y of the bounding box **(works on PolyZone)** \
`getBoundingBoxSize()` - Size of the bounding box (max - min) **(works on PolyZone, BoxZone, and EntityZone)** \
`getBoundingBoxCenter()` - Center of the bounding box **(works on PolyZone, BoxZone, and EntityZone)** \
`getHeading()` - Heading of zone **(works on BoxZone and EntityZone)** \
`getLength()` - Length of zone **(works on BoxZone and EntityZone)** \
`getWidth()` - Width of zone **(works on BoxZone and EntityZone)** \
`PolyZone.ensureMetatable(zone)` - Ensures the correct metatable is present on the passed-in zone **(works with any zone)** \
Note: ensureMetatable will only work if you import the same files you would if you were creating the zone (i.e. if you are calling it on a BoxZone, then you must import client.lua and BoxZone.lua) \
`printInfo()` - Prints some helpful info about a ComboZone **(works on ComboZone)**

## Additional Helper Commands

`pzcomboinfo` - Calls printInfo() on every created ComboZone