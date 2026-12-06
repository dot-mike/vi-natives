---
ns: MISC
confidence: rage.tools exe-behaviour-medium
---
## _GET_ACTIVE_MAP_STATE

```c
// 0xD27A19DCD53DA5DB
Hash _GET_ACTIVE_MAP_STATE(Hash key);
```

Returns the value a map state key has now, after all requests made with `_ADD_MAP_STATE_REQUEST`.

## Parameters
* **key**: The map state key, for example a layer name hash.

## Return value
The current value hash, such as `joaat("disabled")`, or 0 when the key has no state.

## Research
```json
{
 "rva": "0x03C190F0",
 "calls": 100,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "key hash -> record of DAT_14ab7eb00 (the table 0xEB259A73699446F5 fills) -> current value hash +0x130, 0 if absent; scripts compare it with value hashes such as 0x5534050D \"destroyed\" (key 0x862CC2D5) and 0x105741FA; noun as for EB25"
}
```
