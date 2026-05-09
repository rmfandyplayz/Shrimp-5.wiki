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
