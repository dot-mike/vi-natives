---
ns: MISC
confidence: rage.tools exe-behaviour-medium
---
## _ADD_MAP_STATE_REQUEST

```c
// 0xEB259A73699446F5
void _ADD_MAP_STATE_REQUEST(Hash requester, Hash key, Hash value, int p3, BOOL p4, BOOL p5, float p6, int p7);
```

Asks for a map state key to take a value. Each requester keeps one request per key and the highest priority request wins. Read the result with `_GET_ACTIVE_MAP_STATE`, withdraw the request with `_REMOVE_MAP_STATE_REQUEST`.

Map layers are map state keys. The key is `joaat` of the layer name, as listed in a layer manifest such as `levels/americas/gameshapes/americascommon.rpf/americascommon/layermanifest.#mt`. Each gameshape file names its layer key in field `0x19579573`. Protected areas (gameshapes with area rules) are such layers, so scripts switch their rules on and off with this native:

```c
// bankheistsetup: turn the bank's protected area off
_ADD_MAP_STATE_REQUEST(GET_HASH_OF_THIS_SCRIPT_NAME(), joaat("ds13_bank_1_protectedarea"), joaat("disabled"), 3000000, 1, 0, 0, 0);

// busybodyneighbourshoppingtask: turn the neighbour's protected area on
_ADD_MAP_STATE_REQUEST(GET_HASH_OF_THIS_SCRIPT_NAME(), joaat("busybodyneighbour_protected"), joaat("protected"), 20, 1, 0, 0, 0);
```

## Parameters
* **requester**: Who asks, usually `GET_HASH_OF_THIS_SCRIPT_NAME()`.
* **key**: The map state key, for example a layer name hash.
* **value**: The value hash, for example `joaat("disabled")` or `joaat("protected")`. busybodyneighbourshoppingtask also uses `0xAC154D95`.
* **p3**: Scripts pass 3000000 or 20.
* **p4**:
* **p5**:
* **p6**:
* **p7**:

## Research
```json
{
 "rva": "0x03C18770",
 "calls": 787,
 "arg_cells": 8,
 "return_cells": 0,
 "evidence": "142ad6270 into swiss map DAT_14ab7eaf0 keyed by the key hash: entries (requester, value, expiry, priority p4); an existing entry of the same requester is updated and the highest priority wins; value hashes resolved through names-text: 0x1884F554 active, 0xB6152EC3 inactive, 0x077E9145 off, 0x5B12990F enabled, 0x994EDFE1 disabled, 0x2580F5BB removed, 0x28618C59 shootout; withdrawn by 0xE52EA7D1124F"
}
```
