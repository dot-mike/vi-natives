---
ns: AUDIO
confidence: rage.tools hash-proven
---
## PLAY_AMBIENT_SPEECH_FROM_POSITION_NATIVE

```c
// 0x12CC81BA129BFFE8
BOOL PLAY_AMBIENT_SPEECH_FROM_POSITION_NATIVE(Vector3 position, Any* speechParams);
```

The speech params object is the one [PLAY_PED_AMBIENT_SPEECH_NATIVE](PlayPedAmbientSpeechNative.md) takes: the handler reads it with the same routine. The context hash at +0x10 is a partial joaat, not the plain joaat of the name.

## Parameters
* **position**:
* **speechParams**: Pointer to the speech params object.

## Return value

## Research
```json
{
 "rva": "0x04BF2F80",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0xED640017ED337E45 (PLAY_AMBIENT_SPEECH_FROM_POSITION_NATIVE)"
}
```
