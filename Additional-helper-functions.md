### Additional Helper Functions
There are a few additional helper functions that expose some internal variables, in case you might have a use for them. These functions are all based on the bounding box that surrounds the zone and are:

`getBoundingBoxMin()` - Minimum x and y of the bounding box **(works on PolyZone)** \
`getBoundingBoxMax()` - Maximum x and y of the bounding box **(works on PolyZone)** \
`getBoundingBoxSize()` - Size of the bounding box (max - min) **(works on PolyZone, BoxZone, and EntityZone)** \
`getBoundingBoxCenter()` - Center of the bounding box **(works on PolyZone, BoxZone, and EntityZone)** \
`getHeading()` - Heading of zone **(works on BoxZone and EntityZone)** \
`getLength()` - Length of zone **(works on BoxZone and EntityZone)** \
`getWidth()` - Width of zone **(works on BoxZone and EntityZone)** \
`getCenter()` - Center of a CircleZone **(works on CircleZone)** \
`getRadius()` - Radius of a CircleZone **(works on CircleZone)**