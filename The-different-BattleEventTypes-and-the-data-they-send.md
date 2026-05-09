# Event types and the contents of a `BattleEvent`
When sending `BattleEvent`s, the UI must know what type of event it's supposed to handle, which is what `BattleEventType` is for.
There are a variety of `BattleEventType`, and each type will mean that the `BattleEvent` it's bundled with will contain different data.

Here are all the `BattleEventType`s available:

| Event Type  | Description |
| ------------- | ------------- |
| `BattleWon` | Tells the UI to do its thing for when the player wins a battle |
| `BattleLost` | Same as the above, but for when the player loses a battle  |
| `ChoosingMove` | Replace Text |
| `SwitchingShrimp` | Replace Text |
| `CharacterDied` | Replace Text |
| `StatusApplied` | Replace Text |
| `StatusRemoved` | Replace Text |
| `AbilityTriggered` | Replace Text |
| `Heal` | Replace Text |
| `TakeDamage` | Replace Text |
| `Attack` | Replace Text |
| `LogMessage` | Replace Text |
| `PlaySound` | Replace Text |
| `GenericEffect` | Replace Text |
| `CameraShake` | Replace Text |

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

Example: `Attack` (owen, delete this later and replace with ur own) 
- `sourceID`: The character performing the attack
- `targetID`: The character receiving the attack
- `moveID`: The move that the character performing the attack used
- `flavorText`: (optional) Any special text to show
- `deltaValue`: How much `targetID`'s HP changed
- `finalValue`: `targetID`'s final HP value
- `maxValue`: `targetID`'s max HP
- `ints`: A multi-attack means the attack animation will need to be played 3 times

\
Another EventType here
- data type 1
- data type 2





