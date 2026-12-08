---
ns: AUDIO
confidence: rage.tools listing-guess
---
## _CREATE_NEW_SCRIPTED_PED_AMBIENT_SPEECH

```c
// 0x9C643B9A8D1B2E3B
int _CREATE_NEW_SCRIPTED_PED_AMBIENT_SPEECH(Ped ped, Any* speechParams);
```

Prepares an ambient speech line for a ped and returns its id, or -1 when the game refuses it. The speech params object is the one [PLAY_PED_AMBIENT_SPEECH_NATIVE](PlayPedAmbientSpeechNative.md) takes: the handler reads it with the same routine. The context hash at +0x10 is a partial joaat, not the plain joaat of the name.

Tested in the game on the player: six calls with a context hash from a game script returned the ids 0 to 5 in order. Calls with the plain joaat of a context name returned -1.

## Parameters
* **ped**: The ped that will speak.
* **speechParams**: Pointer to the speech params object.

## Return value
The id of the prepared speech, or -1.

## Research
```json
{
 "rva": "0x04BF33C0",
 "calls": 307,
 "arg_cells": 3,
 "return_cells": 1
}
```
