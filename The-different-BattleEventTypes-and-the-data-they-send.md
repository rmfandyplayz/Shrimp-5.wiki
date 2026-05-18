# Event types and the contents of a `BattleEvent`
When sending `BattleEvent`s, the UI must know what type of event it's supposed to handle, which is what `BattleEventType` is for.
There are a variety of `BattleEventType`, and each type will mean that the `BattleEvent` it's bundled with will contain different data.

Here are all the `BattleEventType`s available:

| Event Type  | Description |
| ------------- | ------------- |
| `BattleWon` | Tells the UI to do its thing for when the player wins a battle |
| `BattleLost` | Same as the above, but for when the player loses a battle |
| `ChoosingMove` | Tells the UI that the player is selecting a move. |
| `SwitchingShrimp` | Tells the UI that the player is selecting a new shrimp to switch into |
| `CharacterDied` | Tells the UI that a shrimp has died |
| `StatusApplied` | Tells the UI that a status effect has been applied to a shrimp |
| `StatusRemoved` | Tells the UI that a status effect has been removed from a shrimp|
| `AbilityTriggered` | Tells the UI that a shrimp's ability triggered |
| `Heal` | Tells the UI that a shrimp healed HP |
| `TakeDamage` | Tells the UI that a shrimp took damage |
| `Attack` | Tells the UI that a shrimp attacked|
| `LogMessage` | Replace Text |
| `PlaySound` | Plays a sound effect (not sure why it's needed tbh) |
| `GenericEffect` | Lowk idk the real purpose of this it's just here in case ig lol |
| `CameraShake` | Shakes the camera (pretty self explanatory) |

\
Each `BattleEvent` acts like a chunk of data. The event contains the following possible fields:
| Data & Data Type  | Description |
| ------------- | ------------- |
| `eventType` *(BattleEventType)* | An identifier for what kind of event this is. Refer to the above table for a list of possible `BattleEventType`s |
| `sourceId` *(string)* | The character that is responsible, or the cause of something |
| `targetId` *(string)* | The character that is the target of something |
| `moveId` *(string)* | The move that was used by a character in the scene |
| `flavorText` *(string)* | The ID of the flavor text to display, or a custom text to display |
| `deltaValue` *(int)* | How much some int value changed |
| `finalValue` *(int)* | The final state of some int value |
| `maxValue` *(int)* | The max of some int value |
| `ints` *(List\<int\>)* | A junk drawer of extra `int` data that is necessary for the UI to function |
| `floats` *(List\<float\>)* | A junk drawer of extra `float` data that is necessary for the UI to function |
| `strings` *(List\<string\>)* | Junk drawer of `string`s |
| `bools` *(List\<bool\>)* | Junk drawer of `bool`s |

**NOTE** that each of those fields in the above list may or may not be used depending on the event type. For example, a `BattleWon` event will simply not contain any other data, since it's not necessary. However, an `Attack` event will probably contain a source ID, a target ID, final value, delta value, max value, and move ID. On top of that, depending on the move, it may also need to send UI extra information to function correctly. 

In other words, it simply could've been the case that there would be absolutely nothing else except for the junk drawer of miscellaneous data. However, that probably wouldn't be the best idea.

<br> <br>
# `EventType` data sending specifications
Because each `EventType` will send different information to the UI, the UI will need to know exactly what fields contain what data. List of what kinds of data each event will send:

`BattleWon`
- No information is sent other than the eventType

\
`BattleLost`
- No information is sent other than the eventType

\
`ChoosingMove`
- No information is sent other than the eventType

\
`SwitchingShrimp`
- `sourceID`: The shrimp being switched in 

\
`CharacterDied`
- `sourceID`: The shrimp that died

\
`StatusApplied`
- `sourceID`: The shrimp the status is being applied to
- `strings`: A list with 1 string item that is the ID of the status being applied

\
`StatusRemoved`
- `sourceID`: The shrimp the status is being removed from
- `strings`: A list with 1 item that is the ID of the status being removed

\
`AbilityTriggered`
- `sourceID`: The shrimp whose ability is triggering
- `strings`: A list with 1 item that is the ID of the ability being triggered

\
`Heal`
- `sourceID`: The shrimp that is healing
- `deltaValue`: The amount of HP `sourceID` healed
- `finalValue`: `sourceId's` final HP value after healing

\
`TakeDamage`
- `sourceID`: The shrimp taking damage
- `deltaValue`: How much damage `sourceID` took
- `finalValue`: `sourceId's`'s final HP value after taking damage

\
`Attack`
- `sourceID`: The shrimp performing the attack
- `moveID`: The attack being used