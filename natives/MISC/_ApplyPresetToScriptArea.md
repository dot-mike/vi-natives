---
ns: MISC
confidence: rage.tools exe-ghidra-medium
---
## _APPLY_PRESET_TO_SCRIPT_AREA

```c
// 0xD83ECC83805F6A82
BOOL _APPLY_PRESET_TO_SCRIPT_AREA(int area, Hash presetHash);
```

Copies a preset's components into a script area. Presets are the keyed component lists in `data.rpf/data/gameshapetemplates.#mt`. A component is for example the area rules (struct `0xA9A4A9EF`: `Rules` and `WantedRules`, bitsets of enum `0xD4B5CA29`).

A preset **replaces** components of the same type. If the area already has a component of a type the preset carries, every component of that type is removed first, then the preset's copy is added. Rules bitsets are not merged: after two presets that both carry rules, only the last one's rules apply.

When the area is registered, the changed components take effect at once: the handler re-registers each component with the engine after the copy. Scripts create the area with `_CREATE_SCRIPT_AREA` and apply the preset right after, for example `gtapgarage` and `segarage`:

```c
int area = _CREATE_SCRIPT_AREA(0xDFC8B191, sphere /* center, radius 5.0 */, 0);
_APPLY_PRESET_TO_SCRIPT_AREA(area, 0x9EF92042);
```

Preset `0x9EF92042` holds a rules component (values 0, 2, 5, 6, 9, 11, 14, 17, 18, 22, 31; wanted rules 17, 18) and three other components.

### How the handler works

Read from the code of build 1.0.2.1:

- The handler locks, finds the area by id (`0x1413975D0`) and calls `0x142B08DE0(area, presetHash)`.
- The preset table is at `0x14AB5D1F8`: capacity at +0, entries at +8. An entry is 0x18 bytes: key at +0, item array at +8, item count (u16) at +0x10. The slot is `hash & (capacity - 1)`, with linear probing.
- Each item is cloned (`0x141153A10`). Its type id comes from vtable +0x20. When the area's type bitmask (+0x54) has that type, all components of the type are removed from the area's array (pointer +0x28, count +0x24, capacity +0x20). The clone is then appended.
- `0x140F139D0(area)` runs last. When `area + 0x40 & 3` is set, it rebuilds the type bitmask and registers each component again.

## Parameters
* **area**: The area id returned by `_CREATE_SCRIPT_AREA`.
* **presetHash**: The preset key in `gameshapetemplates.#mt`.

## Return value
`false` when the area does not exist, the hash is 0 or no preset has this key. `true` otherwise.

## Research
```json
{
 "rva": "0x03C18850",
 "calls": 340,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Script area + hash: looks the hash up in a table of item lists, clones each item into the area replacing extensions of the same type; returns found. 340 calls with _TAG_GET_AREA + constant hashes."
}
```
