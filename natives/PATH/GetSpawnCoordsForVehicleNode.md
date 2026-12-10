---
ns: PATH
aliases: ["_GET_SPAWN_DATA_FOR_ROAD_NODE", "_GET_SPAWN_COORDS_FOR_VEHICLE_NODE"]
confidence: verified-medium
---
## GET_SPAWN_COORDS_FOR_VEHICLE_NODE

```c
// 0xA4747B395C86E46E
void GET_SPAWN_COORDS_FOR_VEHICLE_NODE(int nodeId, Vector3 coords, Vector3* outCoords, float* outHeading);
```

Gives a place on the road at a node to put a vehicle that will drive toward a point: a spot a few metres along the road and the heading that faces the point.

The heading is in degrees. Most other heading natives of this build use radians, so multiply it by 0.017453292 before passing it on.

`outCoords` must be 16-byte aligned and 16 bytes long. The handler takes a lock and then writes the spot with an aligned 16-byte store (`vmovaps`). An unaligned buffer faults inside the lock.

The handler at 0x14445F450 reads the node id, the packed `coords` and the two pointers, and calls 0x1435EC400. That routine picks the node's link that points most toward `coords`. The spot is the middle of that link, moved sideways by the lane offset. The heading runs along the link. A node id that is not valid, or a node whose road region is not loaded, leaves both outputs unchanged.

Tested in the game on build 1.0.2.1. The node id came from `GET_NTH_CLOSEST_VEHICLE_NODE_ID_WITH_HEADING(coords, 1, &heading, &p3, 1, 3.0, false)` and `coords` was the player's position:
- The headings were -64.18, -64, 57.55 and 149. GET_CLOSEST_VEHICLE_NODE_WITH_HEADING gave -1.12, -1, 1.00 and 3 radians for the same nodes. The second and fourth pair were logged as whole numbers. -64.18 degrees is -1.120 radians and 57.55 degrees is 1.004 radians.
- In all four calls the heading pointed along the road to the side the player was on.
- The spot was 4.0 to 6.6 m from the node along the heading.
- In three calls the spot was also 1.9 to 2.0 m to the right of the heading. There the node lookup wrote 2 to its int output. In the fourth call the spot was on the node's line, and the int output was 1.
- A vehicle created at the spot with 57.55 degrees turned into 1.00 radians reported 1.00 from GET_ENTITY_HEADING.
- One later call faulted at the aligned store. Its `outCoords` was a struct member with 4-byte alignment.
- With `outCoords` as `alignas(16) float[4]`, six later calls in a row ran without a fault. Each gave a spot 2.3 to 9.1 m from its node, and a heading within 0.01 radians of the node heading once turned into radians. A tow truck was then created at each spot with that heading.

The game's scripts multiply the heading by 0.017453292 after 2 of their 6 calls.

## Parameters
* **nodeId**: A road node id. Check it with IS_VEHICLE_NODE_ID_VALID first.
* **coords**: The point the vehicle should drive toward.
* **outCoords**: Receives the spot on the road (x, y, z, padding). 16 bytes, 16-byte aligned.
* **outHeading**: Receives the heading at the spot, in degrees.

## Examples
Get a spot and heading for a vehicle that should drive to the player

```cpp
float nodeHeading = 0.0f;
int p3 = 0;
const int nodeId = PATH::GET_NTH_CLOSEST_VEHICLE_NODE_ID_WITH_HEADING(coords, 1, &nodeHeading, &p3, 1, 3.0f, false);
if (PATH::IS_VEHICLE_NODE_ID_VALID(nodeId)) {
    // x, y, z and padding.
    alignas(16) float spot[4] = {};
    float degrees = 0.0f;
    PATH::GET_SPAWN_COORDS_FOR_VEHICLE_NODE(nodeId, playerCoords, &spot, &degrees);
    // Radians for the natives that create or place the vehicle.
    const float heading = degrees * 0.017453292f;
}
```

## Research
```json
{
 "rva": "0x0445F450",
 "calls": 5,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "0x0445F450->0x04483090->0x1435ec400 validates node in CPathFind 0x14a9e88c0, finds link toward Vector3, outputs offset spawn pos and atan2f*57.2958 deg heading (5/0, packed Vector3). Matches GTA5 official PATH::GET_SPAWN_COORDS_FOR_VEHICLE_NODE; shared.cs:442603. [RDR2 same native: _GET_SPAWN_DATA_FOR_ROAD_NODE] [RDR2 "
}
```
