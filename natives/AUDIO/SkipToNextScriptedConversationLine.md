---
ns: AUDIO
confidence: verified-medium
---
## SKIP_TO_NEXT_SCRIPTED_CONVERSATION_LINE

```c
// 0x859E14FF699C0194
void SKIP_TO_NEXT_SCRIPTED_CONVERSATION_LINE(int conversationId);
```

Ends the line being spoken in a playing scripted conversation and goes on with the next line.

It also works on a conversation that another script started. A phone call that the game's call manager plays is a scripted conversation, and its id is the joaat of the conversation name. So a plugin can play only a later line of a call.

Tested in the game on build 1.0.2.1, on Joey's phone call `pv_recovery_mech_impound1` (joaat 0xAD3E6B45). The game's call manager in `gamemodes` queued and played it. The plugin called no conversation native before the call started.
- `IS_SCRIPTED_CONVERSATION_PLAYING(0xAD3E6B45)` became true when the call started to play.
- `GET_CURRENT_SCRIPTED_CONVERSATION_LINE` gave 0. One call of this native moved it to 1 within 50 ms. A second call moved it to 2.
- Line 2 ("Ahh, sorry man. No can do this time.") then played to its end, 2.7 s, with its subtitle. In the game it sounded like a single line.
- The plugin called it once per line and waited for the line number to change before the next call. Calling it again before the number changes may skip one line too many. That was not tested.

## Parameters
* **conversationId**: Conversation root hash: the joaat of the conversation name, the same value passed to CreateNewScriptedConversation.

## Examples
Play only the third line (index 2) of a phone call conversation, then stop it

```cpp
// joaat("pv_recovery_mech_impound1")
constexpr int kConversation = static_cast<int>(0xAD3E6B45u);
constexpr int kWantedLine = 2;
// Run every 50 ms while the call plays. skippedFrom starts at -1.
if (AUDIO::IS_SCRIPTED_CONVERSATION_PLAYING(kConversation)) {
    const int line = AUDIO::GET_CURRENT_SCRIPTED_CONVERSATION_LINE(kConversation);
    if (line < kWantedLine && skippedFrom != line) {
        skippedFrom = line;
        AUDIO::SKIP_TO_NEXT_SCRIPTED_CONVERSATION_LINE(kConversation);
    } else if (line > kWantedLine) {
        AUDIO::STOP_SCRIPTED_CONVERSATION(kConversation, false, false);
    }
}
```

## Research
```json
{
 "rva": "0x04BF98B0",
 "calls": 21,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x9663FE6B7A61EB00 (SKIP_TO_NEXT_SCRIPTED_CONVERSATION_LINE)"
}
```
