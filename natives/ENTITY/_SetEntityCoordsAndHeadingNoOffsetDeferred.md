---
ns: ENTITY
confidence: rage.tools exe-behaviour-medium
---
## _SET_ENTITY_COORDS_AND_HEADING_NO_OFFSET_DEFERRED

```c
// 0x15BCF836160842C5
void _SET_ENTITY_COORDS_AND_HEADING_NO_OFFSET_DEFERRED(Entity entity, Vector3 coords, float heading, BOOL p3, BOOL p4, float p5);
```

The queued form of _SET_ENTITY_COORDS_AND_HEADING_NO_OFFSET. It stores the move and the heading, and the game applies them later in the frame. See _SET_ENTITY_COORDS_NO_OFFSET_DEFERRED for why a plugin should use the queued form.

The heading is in radians.

Tested in the game on build 1.0.2.1 with `(vehicle, coords, heading, false, true, -1.0)`:
- A parked car 152.8 m away was moved to a spot 7.5 m behind a tow truck, with the truck's heading from GET_ENTITY_HEADING. The truck's tow hook took the car 1.2 s later, on the first try.
- The car's heading was not read back after the move.

The game's scripts call it about 1250 times:
- 1166 calls end with `false, true, -1.0`.
- 199 calls pass a literal heading that is not 0. 197 of them are between -3.14 and 5.18. The other two are 10.0 and 304.0.

## Parameters
* **entity**: The entity to move.
* **coords**: The new position. No offset is applied.
* **heading**: The new heading in radians.
* **p3**: Unknown. Scripts pass false in most calls.
* **p4**: Unknown. Scripts pass true in most calls.
* **p5**: Unknown. Scripts pass -1.0.

## Examples
Put a car behind a truck, facing the same way

```cpp
const Vector3 spot = ENTITY::GET_OFFSET_FROM_ENTITY_IN_WORLD_COORDS(truck, Vector3{0.0f, -7.5f, 0.0f});
const float heading = ENTITY::GET_ENTITY_HEADING(truck);
ENTITY::_SET_ENTITY_COORDS_AND_HEADING_NO_OFFSET_DEFERRED(car, spot, heading, false, true, -1.0f);
```

## Research
```json
{
 "rva": "0x03CD7190",
 "calls": 1247,
 "arg_cells": 8,
 "return_cells": 0,
 "evidence": "queues {entity, vector, heading, bool, bool, float} in DAT_1492df860; FUN_141b74230 drains it via FUN_141b74350 -> FUN_141b74440, the core _SET_ENTITY_COORDS_AND_HEADING_NO_OFFSET and SET_ENTITY_COORDS_NO_OFFSET call; heading replaced by FLT_MAX when invalid; same 8-cell shape as _SET_ENTITY_COORDS_AND_HEADING_NO_OFFSET"
}
```
