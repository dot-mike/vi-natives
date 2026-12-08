---
ns: AUDIO
aliases: ["_PLAY_AMBIENT_SPEECH_FROM_ENTITY_NATIVE"]
confidence: rage.tools iter1-high
---
## _PLAY_PED_AMBIENT_SPEECH_FROM_ENTITY_NATIVE

```c
// 0x752A35F2866CD4A8
BOOL _PLAY_PED_AMBIENT_SPEECH_FROM_ENTITY_NATIVE(Entity entity, Any* speechParams);
```

The speech params object is the one [PLAY_PED_AMBIENT_SPEECH_NATIVE](PlayPedAmbientSpeechNative.md) takes: the handler reads it with the same routine. The context hash at +0x10 is a partial joaat, not the plain joaat of the name.

## Parameters
* **entity**:
* **speechParams**: Pointer to the speech params object.

## Return value

## Research
```json
{
 "rva": "0x04BF2EB0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04BF2EB0->0x04C0D940 (3/1 cells) resolves Entity, packs handle into speech params and submits to 0x14A9FBFA0 like PLAY_AMBIENT_SPEECH_FROM_POSITION_NATIVE (next handler); fits (PLAY_PAIN..PLAY_PED_AMBIENT_SPEECH_NATIVE) before FromPosition; not AND_CLONE_NATIVE."
}
```
