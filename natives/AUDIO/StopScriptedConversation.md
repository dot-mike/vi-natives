---
ns: AUDIO
confidence: verified-medium
---
## STOP_SCRIPTED_CONVERSATION

```c
// 0xACBAA14528621104
int STOP_SCRIPTED_CONVERSATION(int conversationId, BOOL stopAfterCurrentLine, BOOL stopWithDelay);
```

Stops the scripted conversation with the given id: a conversation that is playing ends at once when both flags are false.

### Return value
Returns -1 when the id does not match a live conversation (id 0, ids never created, conversations that already ended). Otherwise it returned 0 in the runs, although the game reads a field of the conversation whose meaning is unknown.

### Flags
Both flags false: the conversation went from state 6 (playing) to state 0 and `IsScriptedConversationPlaying` became false immediately. Decoded from the executable for a playing conversation: `stopWithDelay` computes a delayed stop time, `stopAfterCurrentLine` sets a flag (0x40) so it stops after the current line, and without either it stops at once. Conversations in states 1 to 5 or 7 are switched to the ended state (8) with reason 0x11 whatever the flags.

### Observed with the flags
With `stopAfterCurrentLine` true on a playing conversation the native returned 0 but the conversation stayed in state 6 and playing for at least 3 s, longer than the ~1.4 s the same conversation takes to end by itself. This was not understood. `stopWithDelay` true was not observed on a playing conversation: the one run showed state 0 at once but the conversation had probably already died while loading.

### Caveats
After one of these tests the test conversation could no longer be loaded in the game session (state 2 then 0, play returns 5), so the flag cases could not be repeated; it is not known whether the two events are related. Stopping a conversation that another script started works: with both flags false it stopped a phone call conversation that the game's call manager played (`pv_recovery_mech_impound1`, id 0xAD3E6B45) when line index 3 began, so that line was not heard. Tested on build 1.0.2.1.

## Parameters
* **conversationId**: Conversation root hash, the same value passed to CreateNewScriptedConversation.
* **stopAfterCurrentLine**: Decoded from the executable: if true, the conversation is flagged to stop after the line being spoken. Observed to leave a playing conversation running in one run.
* **stopWithDelay**: Decoded from the executable: if true, a delayed stop time is computed for a playing conversation instead of stopping at once. Not observed.

## Return value
-1 if no live conversation has this id, otherwise 0 in the observed runs (the game returns an internal field of the conversation).

## Examples
Stop a conversation if it is playing

```lua
if IsScriptedConversationPlaying(conversation) then
    local result = StopScriptedConversation(conversation, false, false)
    print(('stopped, native returned %d'):format(result))
end
```

## Research
```json
{
 "rva": "0x04BF06D0",
 "calls": 4945,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0xD79DEEFB53455EBA (STOP_SCRIPTED_CONVERSATION)"
}
```
