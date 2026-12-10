---
ns: AUDIO
confidence: rage.tools hash-proven
---
## GET_CURRENT_SCRIPTED_CONVERSATION_LINE

```c
// 0x76F3D6A5B7FCA811
int GET_CURRENT_SCRIPTED_CONVERSATION_LINE(int conversationId);
```

Gives the index of the line being spoken in a playing scripted conversation. The first line is 0.

Tested in the game on build 1.0.2.1, on Joey's phone call `pv_recovery_mech_impound1` (joaat 0xAD3E6B45), played by the game's call manager. It gave 0 when the call started to play. After each SKIP_TO_NEXT_SCRIPTED_CONVERSATION_LINE call it went up by one within 50 ms: 1, then 2. Line 2 is the conversation's third line in its subtitle labels (`PV_RECOVERY_MECH_IMPOUND1_3`).

## Parameters
* **conversationId**: Conversation root hash: the joaat of the conversation name.

## Return value
The index of the line being spoken, from 0.

## Examples
Log which line of a phone call is playing

```cpp
// joaat("pv_recovery_mech_impound1")
constexpr int kConversation = static_cast<int>(0xAD3E6B45u);
if (AUDIO::IS_SCRIPTED_CONVERSATION_PLAYING(kConversation)) {
    const int line = AUDIO::GET_CURRENT_SCRIPTED_CONVERSATION_LINE(kConversation);
    log("line %d", line);
}
```

## Research
```json
{
 "rva": "0x04BF4AB0",
 "calls": 879,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x480357EE890C295A (GET_CURRENT_SCRIPTED_CONVERSATION_LINE)"
}
```
