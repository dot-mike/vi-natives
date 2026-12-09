---
ns: ENTITY
confidence: verified-medium
---
## GET_ENTITY_HEADING

```c
// 0x91D0AAF83DCF226A
float GET_ENTITY_HEADING(Entity entity);
```

Returns the heading of an entity in radians. Earlier games gave degrees here.

The value runs from 0 to 2π. Natives that take a heading accept this value as it is.

Tested in the game on build 1.0.2.1:
- A vehicle created with heading -1.12 returned 5.17, which is -1.12 + 2π.
- A vehicle created with heading 1.00 returned 1.00.
- 24 readings from vehicles and the player ped were all between 0.00 and 5.17.

The game's scripts treat the value the same way. They add or subtract π in 53 places and π/2 in 13. One script adds 180.0 and 90.0 instead.

## Parameters
* **entity**: The entity to read.

## Return value
The heading in radians, from 0 to 2π.

## Examples
Read the player ped's heading and turn it into degrees

```cpp
const float heading = ENTITY::GET_ENTITY_HEADING(PLAYER::PLAYER_PED_ID());
// Only for display. Other natives take the radian value.
const float degrees = heading * 57.29578f;
```

## Research
```json
{
 "rva": "0x03C09ED0",
 "calls": 794,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xC230DD956E2F5507 (GET_ENTITY_HEADING)"
}
```
