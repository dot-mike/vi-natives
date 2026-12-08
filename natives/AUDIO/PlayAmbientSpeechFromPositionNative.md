---
ns: AUDIO
confidence: rage.tools hash-proven
---
## PLAY_AMBIENT_SPEECH_FROM_POSITION_NATIVE

```c
// 0x12CC81BA129BFFE8
BOOL PLAY_AMBIENT_SPEECH_FROM_POSITION_NATIVE(Vector3 position, Any* speechParams);
```

The speech params object is the one [PLAY_PED_AMBIENT_SPEECH_NATIVE](PlayPedAmbientSpeechNative.md) takes: the handler reads it with the same routine. The context hash at +0x10 is a partial joaat, not the plain joaat of the name. Not called in the game. The example follows the game's own script calls.

## Parameters
* **position**:
* **speechParams**: Pointer to the speech params object.

## Return value

## Examples
Play a line in Jason's voice at the player's position

```cpp
// params: a speech params object, filled as on the PLAY_PED_AMBIENT_SPEECH_NATIVE page.
// No ped speaks, so the voice at +0x14 is named.
// joaat("jason")
constexpr Hash kVoice = 0x257E5BACu;
std::memcpy(params + 0x14, &kVoice, sizeof(kVoice));
const Vector3 position = ENTITY::GET_ENTITY_COORDS(PLAYER::PLAYER_PED_ID(), false);
const bool accepted = AUDIO::PLAY_AMBIENT_SPEECH_FROM_POSITION_NATIVE(position, params);
```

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
