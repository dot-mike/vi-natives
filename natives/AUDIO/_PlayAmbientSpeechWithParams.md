---
ns: AUDIO
aliases: ["_PLAY_AMBIENT_SPEECH_REQUEST"]
confidence: rage.tools exe-ghidra-medium
---
## _PLAY_AMBIENT_SPEECH_WITH_PARAMS

```c
// 0xEF211A4EE7D4075D
BOOL _PLAY_AMBIENT_SPEECH_WITH_PARAMS(Any* speechParams, BOOL p1);
```

The speech params object is the one [PLAY_PED_AMBIENT_SPEECH_NATIVE](PlayPedAmbientSpeechNative.md) takes: the handler reads it with the same routine. The context hash at +0x10 is a partial joaat, not the plain joaat of the name.

## Parameters
* **speechParams**: Pointer to the speech params object.
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF2D80",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Copies a speech-params struct with the builders PLAY_PED_AMBIENT_SPEECH_NATIVE uses and submits it to the speech manager, returning success; script fills a struct with line/voice hashes and calls it once."
}
```
