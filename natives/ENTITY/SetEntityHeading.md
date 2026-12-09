---
ns: ENTITY
confidence: corroborated
---
## SET_ENTITY_HEADING

```c
// 0xBA3B9AE430D463F9
void SET_ENTITY_HEADING(Entity entity, float heading);
```

Sets the heading of an entity. The heading is in radians, like the value GET_ENTITY_HEADING returns.

The unit comes from the game's scripts. The result was not checked in the game.
- The 27 literal headings that are not 0 in script calls run from -3.00 to 2.94.
- Scripts pass GET_ENTITY_HEADING plus or minus π to turn an entity around.

## Parameters
* **entity**: The entity to turn.
* **heading**: The new heading in radians.

## Examples
Turn an entity to face the other way, as the game's scripts do

```cpp
const float heading = ENTITY::GET_ENTITY_HEADING(entity);
ENTITY::SET_ENTITY_HEADING(entity, heading + 3.1415927f);
```

## Research
```json
{
 "rva": "0x03C13B80",
 "calls": 192,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xCF2B9C0645C4651B (SET_ENTITY_HEADING)"
}
```
