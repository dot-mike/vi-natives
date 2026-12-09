---
ns: PED
confidence: corroborated
---
## _SET_PED_BLACKBOARD_HASH

```c
// 0x30E9A1F2589D3629
void _SET_PED_BLACKBOARD_HASH(Ped ped, Hash variableName, Hash value, int removeTimer);
```

Sets a hash value on a ped's blackboard. `_GET_PED_BLACKBOARD_HASH` reads it and `_REMOVE_PED_BLACKBOARD_HASH` removes it.

The hash is the RDR3 hash 0xA762C9D6CF165E0D (`_SET_PED_BLACKBOARD_HASH`) with its halves swapped and inverted. RDR3 takes both names as strings. GTA VI takes their joaat hashes.

### How scripts call it
Build 1.0.2.1, game mode program 17ca1d94. The disassembly pushes the ped (two cells), the variable name as a 32-bit hash, the value, then -1. That fills the 5 argument cells.

- Every call in the shipped scripts passes -1 as `removeTimer`.
- Scripts reset a variable by setting its value to 0. For example func_0426B6 sets 0xB4CD7C04, 0xC16AAD66 and 0xB291C055 to 0 on `PLAYER_PED_ID()`.
- The same variable hashes go to `_REMOVE_PED_BLACKBOARD_HASH`, so the second argument is the variable name.
- Named hashes that scripts use near this native include `incombat`, `stealth`, `cautious`, `injured`, `tired`, `buddy`, `aiming`, `intimidated` and `hug`.

Not called in the game.

## Parameters
* **ped**: The ped.
* **variableName**: Hash of the variable name. RDR3 takes a string.
* **value**: Hash of the value. RDR3 takes a string. Scripts pass 0 to reset the variable.
* **removeTimer**: -1 in every shipped call. RDR3 uses it to remove the value after a time.

## Examples
Reset a blackboard variable on the player the way the game mode script does

```cpp
constexpr Hash kVariable = 0xB4CD7C04u;
PED::_SET_PED_BLACKBOARD_HASH(PLAYER::PLAYER_PED_ID(), kVariable, 0, -1);
```

## Research
```json
{
 "rva": "0x04BD7CC0",
 "calls": 278,
 "arg_cells": 5,
 "return_cells": 0
}
```
