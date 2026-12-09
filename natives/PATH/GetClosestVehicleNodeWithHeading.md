---
ns: PATH
confidence: verified-medium
---
## GET_CLOSEST_VEHICLE_NODE_WITH_HEADING

```c
// 0x34DBCCABDC3002B3
BOOL GET_CLOSEST_VEHICLE_NODE_WITH_HEADING(Vector3 coords, Vector3* outPosition, float* outHeading, int p3, float p4, BOOL p5);
```

Finds the road node closest to a point and gives its position and the direction of the road there.

The heading is in radians and runs from -π to π. GET_ENTITY_HEADING uses 0 to 2π for the same directions. Heading 0 points along +Y and a positive heading turns counter-clockwise, so the road runs along `(-sin(heading), cos(heading))`.

Tested in the game on build 1.0.2.1 with `p3 = 1`, `p4 = 3.0` and `p5 = false`, the values every script call uses:
- Points 55 m from the player gave nodes 42 to 71 m from the player.
- The headings were -2.14, -1.12, -0.58, -0.50, 1.00 and 1.01. One more node gave 3, logged as a whole number.
- The node at (-2278.0, -5625.9) gave -1.12. The next node on the same road is at (-2266.1, -5620.1). The line between them has heading -1.117.
- GET_SPAWN_COORDS_FOR_VEHICLE_NODE gave -64.18 degrees for that node, which is -1.120 radians.
- A vehicle created with the heading -1.12 reported 5.17 from GET_ENTITY_HEADING.

## Parameters
* **coords**: The point to search from.
* **outPosition**: Receives the position of the node.
* **outHeading**: Receives the heading of the road at the node, in radians.
* **p3**: Unknown. Scripts pass 1.
* **p4**: Unknown. Scripts pass 3.0.
* **p5**: Unknown. Scripts pass false.

## Return value
True when a node was found.

## Examples
Find the closest road and the direction it runs in

```cpp
Vector3 node{};
float heading = 0.0f;
if (PATH::GET_CLOSEST_VEHICLE_NODE_WITH_HEADING(coords, &node, &heading, 1, 3.0f, false)) {
    // Unit vector along the road.
    const float forwardX = -std::sin(heading);
    const float forwardY = std::cos(heading);
}
```

## Research
```json
{
 "rva": "0x0445DBE0",
 "calls": 10,
 "arg_cells": 7,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x23CFFD4CCB243354 (GET_CLOSEST_VEHICLE_NODE_WITH_HEADING)"
}
```
