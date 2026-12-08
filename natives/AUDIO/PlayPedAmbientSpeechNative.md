---
ns: AUDIO
confidence: verified-medium
---
## PLAY_PED_AMBIENT_SPEECH_NATIVE

```c
// 0xD72BDB9D71FB0122
BOOL PLAY_PED_AMBIENT_SPEECH_NATIVE(Ped ped, Any* speechParams);
```

Makes a ped say one line of an ambient speech context, such as `GREET_FRIENDLY`, in its own voice or in a named voice. Returns true when the game accepted the request.

### The speech params object

The second argument points at a script object of type `0x9F66AC747A40A5DB`. The handler does not check the type record. It reads these fields:

| Offset | Field | Script default |
|---|---|---|
| +0x00 | pointer to the type record | |
| +0x08 | context name as a script string object, or null. Read only when +0x10 is 0 | null |
| +0x10 | context hash, see below | 0 |
| +0x14 | voice name hash, plain joaat. 0 uses the ped's own voice | 0 |
| +0x18 | variation number. 0 or less lets the game pick one | -1 |
| +0x1C | speech params preset, plain joaat of its name | `speech_params_beat` |
| +0x20 | int. Scripts set 0 to 3 | 0 |
| +0x24 | int. Scripts set 0, 1, 2 or 4 | 4 |
| +0x28 | int. Scripts set 0, 1 or 2 | 2 |
| +0x2C | 16-byte entity handle. Scripts put the ped that is spoken to here, most often the player | none |
| +0x3C | int, only the low byte is read | 2 |
| +0x40 | int, only the low byte is read | 2 |
| +0x44 | bool | true |
| +0x45 | bool | true |
| +0x46 | bool | true |
| +0x47 | bool | false |
| +0x48 | int | 0 |
| +0x4C | hash | 0 |

The meanings of +0x20 to +0x28 and +0x3C to +0x4C were not worked out. The object can live in the caller's own memory.

A script string object holds its characters from +0x28 when flag 0x04 of the byte at +0x14 is clear. With the flag set, +0x28 holds a pointer to them.

### The context hash

The context hash is a partial joaat: the joaat loop over the lower-case name, without the three final mixing steps. It is not the plain joaat of the name. `GREET_FRIENDLY` is 0x9123729A and `THANKS_CLERK` is 0x6BAB3DDF. The context names are the track names of the voice's bank in `audio.rpf/sfx/Core.Speech.Ped.rpf` without the `_NN` variation number.

When +0x10 is 0 and +0x08 holds a string, the game hashes the string itself. From the code, not observed: with a string the call also returns false when the ped is already saying that context.

### Speech params presets

Game scripts use `speech_params_force` (0xF85DD899), `speech_params_beat` (0xA7D938A5), `speech_params_allow_repeat` (0xB53AC261) and `speech_params_standard` (0x3CA9FB81).

### Shared by other natives

`_PLAY_AMBIENT_SPEECH_WITH_PARAMS`, `_PLAY_PED_AMBIENT_SPEECH_FROM_ENTITY_NATIVE`, `PLAY_AMBIENT_SPEECH_FROM_POSITION_NATIVE` and `_CREATE_NEW_SCRIPTED_PED_AMBIENT_SPEECH` read the same object through the same routine.

### Code reading

The handler's worker at 0x144C0D280 converts the script object with the routine at 0x142AAA9E0, which reads the fields in the table. 189 of the 703 literal context hashes that the game's scripts put in this object equal the partial joaat of a known clip context name.

### Observed

Tested in the game on the player and on a spawned ped, with `speech_params_force`, +0x18 = 0, +0x24 = 2, +0x28 = 1 and the other fields at the script defaults:

- With the plain joaat of `GREET_FRIENDLY` or `THANKS_CLERK` at +0x10 the call returned false and nothing played.
- With a context hash taken from a game script the call returned true and `IS_AMBIENT_SPEECH_PLAYING` turned true.
- With the name as a string at +0x08 and 0 at +0x10 the call returned true and the line played for `GREET_FRIENDLY`, `THANKS_CLERK`, `GOODBYE_STRANGER` and `GREET_COMPLIMENT_WORKING`. The first call of the run returned false. The cause is not known.
- A spawned ped spoke with voice hash 0x5F5F2E83 at +0x14, the joaat of `0537_a_m_m_civ_white_rural_low_shover_06`.

## Parameters
* **ped**: The ped that speaks.
* **speechParams**: Pointer to the speech params object described above.

## Return value
True when the game accepted the speech request. False when the ped does not exist or the game refuses the request, as it did for an unknown context hash.

## Examples
Make the player say a line of the `GREET_FRIENDLY` context

```cpp
// A script string object. Its characters start at +0x28.
alignas(16) uint8_t name[0x28 + 32] = {};
std::strcpy(reinterpret_cast<char*>(name + 0x28), "GREET_FRIENDLY");
const uint64_t nameAddress = reinterpret_cast<uint64_t>(name);

alignas(16) uint8_t params[0x50] = {};
const auto put = [&](size_t at, uint32_t value) { std::memcpy(params + at, &value, sizeof(value)); };
// The context hash at +0x10 stays 0, so the game hashes the name.
std::memcpy(params + 0x08, &nameAddress, sizeof(nameAddress));
// joaat("speech_params_force")
constexpr Hash kSpeechParamsForce = 0xF85DD899u;
put(0x1C, kSpeechParamsForce);
put(0x24, 2);
put(0x28, 1);
put(0x3C, 2);
put(0x40, 2);
params[0x44] = params[0x45] = params[0x46] = 1;
const bool accepted = AUDIO::PLAY_PED_AMBIENT_SPEECH_NATIVE(PLAYER::PLAYER_PED_ID(), params);
```

## Research
```json
{
 "rva": "0x04BF3050",
 "calls": 1169,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x8E04FEDD28D42462 (PLAY_PED_AMBIENT_SPEECH_NATIVE)"
}
```
