rapid fire list of every handler and minion script that currently exists, so you don't have to go digging through folders to remember what does what.

for the *concepts* behind the three tiers (why handlers don't touch images, etc), see [BattleUIManager, handler scripts, and minion scripts](https://github.com/rmfandyplayz/Shrimp-5/wiki/BattleUIManager,-handler-scripts,-and-minion-scripts). this page is just the "what exists right now" list.

## handlers

all of these live in `Assets/Scripts/UI/Battle/BattleEventHandlers/` and inherit `BattleEventHandlerBase`. between them they cover all 15 `BattleEventType`s with no overlap, which matters because **`BattleUIManager` picks the FIRST handler that says it can handle something and ignores the rest.** if two handlers claim the same event type, one of them silently never runs.

| script | handles | what it actually does |
| --- | --- | --- |
| `CommandBoxHandler` | `ChoosingMove`, `LogMessage` | fills the move + shrimp buttons, hands control to the player, and waits for them to pick something. also says plain designer-written log lines |
| `CombatHandler` | `Attack`, `TakeDamage`, `Heal` | says the line first, then flinch/heal reaction, then moves the hp bar. in that order on purpose so you read what happened before the number changes |
| `StatusHandler` | `StatusApplied`, `StatusRemoved`, `AbilityTriggered` | adds/drops status icons on the right info display, says the line |
| `RosterHandler` | `SwitchingShrimp`, `CharacterDied` | KO reaction, and repointing an info display at whoever just switched in. also binds both displays to the starting shrimp when the manager fires `BattleInitialized` (the logic never sends a "battle started" event, so without this the displays stay blank until the first switch) |
| `BattleEndHandler` | `BattleWon`, `BattleLost` | says the result, holds it, then fires a UnityEvent so the scene decides what comes next (results screen, transition out, whatever) |
| `MiscEffectHandler` | `PlaySound`, `GenericEffect`, `CameraShake` | the junk drawer. `GenericEffect` is an inspector list of id → UnityEvent, so designers can ask for one-offs without anyone writing a new event type |

### `BattleEventHandlerBase`
the base class all of them inherit. it does the boring bits:
- `CanHandle()` is driven off a `HandledTypes` array, so a new handler just lists its event types instead of writing a switch
- `ForceSkip()` sets an `isSkipping` flag that's cleared at the start of every event, so a skip can't leak into the next one
- `WaitFor(...)` lets a coroutine wait on a minion's `Action onComplete` callback
- `WaitOrSkip(seconds)` is a `WaitForSeconds` the player can cut short

**to add a handler:** subclass it, fill in `HandledTypes` and `Handle()`, stick it on an empty child of `BattleUIManager`, add it to the `handlerScripts` list. that's it.

## minion scripts

### the big ones
| script | in charge of |
| --- | --- |
| `CommandBox` | the whole box at the bottom. it's a **coordinator** now, not a do-everything script — it owns a list of panels and just decides which one is up. handlers only ever talk to this, never to the panels underneath |
| `ShrimpInfoDisplay` | one shrimp's info panel: name, pfp, hp bar, speed, attack, status row. there's one instance for the player and one for the enemy |
| `InfoDisplayGroup` | tiny router that turns a shrimp id into the right `ShrimpInfoDisplay`. saves every handler doing the same "is this the player or the enemy" dance |

### the smaller ones (`MinionScripts/EvenSmallerScripts/`)
| script | in charge of |
| --- | --- |
| `DialoguePanel` | the text area. typewriter effect + move details. stays visible (but not interactable) during move select so it has somewhere to show move info |
| `SelectionPanel` | a group of selectable tiles. **used twice** — once for moves, once for shrimp switching. grows/shrinks the tile list to fit whatever it's given |
| `SelectionTile` | one button: icon + label + the thing you press. doesn't know what a move or a shrimp is, it just gets handed an id and hands it back when pressed |
| `HealthBar` | the fill bar + the "12 / 40" text on top of it |
| `StatusIconList` | the row of status icons. pools them instead of respawning |
| `StatusIcon` | one status icon + its remaining-turns counter |

### helpers (`Battle/Others/`)
not really minions since they're static, but they're where the shared logic lives.

| script | what it's for |
| --- | --- |
| `BattleTextBuilder` | builds every line of battle text. the ui writes its own flavor text, but if `flavorText` is filled in on the event it uses that verbatim instead |
| `UISprites` | sprite loading with the `Art/UI/` prefix baked in, falling back to `test.placeholder` when an id doesn't resolve |
| `BattleSide` | works out whether a shrimp id is player or enemy. pluggable via `IShrimpSideParser` so the id format can change without touching callers |
| `MoveCategory` | attack / healing / effect classification + the icon that goes with it |
| `ICommandBoxPanel` | the interface `CommandBox` uses to talk to its panels |
| `BattleUIDebugDriver` | test rig — fakes a 3v3 battle on play and fires any event type by hand, either from the right-click menu or the on-screen buttons. fakes the logic's bookkeeping too (hp + status list on the `ShrimpState`) so repeated events stack |
| `BattleDebugPanel` | the on-screen button grid for the driver. buttons are plain unity `Button`s wired in the inspector; this just shows who events are pointed at and puts the cursor back on a button whenever the selection falls off screen |

## the animation thing
every visual method on a minion takes an optional `Action onComplete`, and handlers wait on it via `WaitFor`. right now they all call back immediately since nothing's animated.

when we do the DOTween pass, the tween goes **inside the minion method** and calls `onComplete` when it lands. no handler code changes. every spot that needs one is marked `// TODO (animation):`.

## stuff that's still held together with tape
worth knowing before you go debugging something that looks broken:

- **`instanceID` isn't assigned anywhere in the logic yet.** it's always null, so the ui can't tell shrimp apart. `BattleUIDebugDriver` stamps them (`shrimp.player.1` etc) for testing
- **nothing marks which team a shrimp is on**, so the ui parses it out of that id convention
- **there's no move category field** on `MoveDefinition` — the ui guesses from `power` (negative = healing). all quarantined in `MoveCategory.cs`
- **`statusID` is blank on every status asset**, and most `iconID`s are placeholder text
- **statuses change attack/speed but nothing tells the ui the new numbers**, so those readouts go stale after a buff
- `DeathManager.Die` queues `BattleWon` when the *player's* team wipes — check which one actually fires before wiring up `BattleEndHandler`'s UnityEvents
