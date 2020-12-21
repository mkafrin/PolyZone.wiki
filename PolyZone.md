## Creating a PolyZone
A PolyZone is created by invoking the Create method, and passing in a table of vector2s and a table of options:

```lua
local pinkcage = PolyZone:Create({
    vector2(328.41662597656, -189.42219543457),
    vector2(347.90512084961, -196.81504821777),
    vector2(336.11190795898, -227.95924377441),
    vector2(306.11798095703, -216.42715454102),
    vector2(314.41293334961, -194.19380187988),
    vector2(324.84567260742, -198.19834899902)
}, {
    name="pink_cage",
    minZ=51.0,
    maxZ=62.0,
    debugGrid=false,
    gridDivisions=25
})
```
Note: The points MUST be in sequential order. You could write down the points yourself, but PolyZone comes with a creation script that will auto-generate the code for you. To see how this works, check out: [How to use the creation script](https://github.com/mkafrin/PolyZone/wiki/How-to-use-the-creation-script)

### Options for a PolyZone Instance

| Property            | Type    | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Required | Description                                                                                                                                                                                                                                                                            |
|---------------------|---------|---------------------------------------------------------------------------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name                | String  | nil                                                                             | false    | Name of the zone                                                                                                                                                                                                                                                                       |
| minZ                | Float   | nil                                                                             | false    | Minimum height of the zone                                                                                                                                                                                                                                                             |
| maxZ                | Float   | nil                                                                             | false    | Maximum height of the zone                                                                                                                                                                                                                                                             |
| gridDivisions       | Integer | 30                                                                              | false    | Number of times the optimization grid is divided. The higher this number, the higher the grid coverage. 80-90% grid coverage is optimal, and setting debugGrid=true will print the zone's coverage. The default of 30 will achieve 80-90% coverage with most zones.                    |
| debugGrid           | Boolean | false                                                                           | false    | Debug drawing of the optimization grid. Setting this to true also sets debugPoly to true                                                                                                                                                                                               |
| lazyGrid            | Boolean | true                                                                            | false    | When true, computes the grid optimization cell-by-cell, as necessary, rather than all at once on zone creation. This reduces startup cost to near-zero and lowers memory requirements. This will be automatically disabled when debugGrid=true. This option only applies to PolyZones. |
| debugPoly           | Boolean | false                                                                           | false    | Debug drawing of the points and walls of the zone                                                                                                                                                                                                                                      |
| debugColors         | Table   | see below                                                                       | false    | Used to customize the colors of the debug drawing in rgb format. Each color is a table with three integers between 0 and 255 representing red, green, and blue. See below for all the colors you can change                                                                            |
| debugColors.walls   | Table   | {0, 255, 0}                                                                     | false    | Color of the walls that connect the zone's points together                                                                                                                                                                                                                             |
| debugColors.outline | Table   | {255, 0, 0}                                                                     | false    | Color of the outline of the zone's walls                                                                                                                                                                                                                                               |
| debugColors.grid    | Table   | {255, 255, 255}                                                                 | false    | Color of the zone's optimization grid                                                                                                                                                                                                                                                  |
| data                | Table   | {}                                                                              | false    | Any arbitrary data you want to store on the zone. Anything you can put in a table, you can put in this. Useful for metadata.                                                                                                                                                           |
