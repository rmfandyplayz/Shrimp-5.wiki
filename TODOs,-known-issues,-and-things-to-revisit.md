running list of what's left, what's broken, and what we've deliberately punted on. split by who has to do something about it.

last swept: **2026-10-16** (battle scene + misc; the settings screen section is still from 2026-08-30), against the state of the repo at that point. if something here looks wrong it's probably because it got fixed and nobody updated this page — re-check before trusting it.

---

# 1. andy's list (scene + project setup)

the scripts all exist and compile. most of what's left is dragging things into the inspector.

## battle scene (`Assets/Testing/UITestNoTouchie.unity`)

**wired and running.** every handler and minion is in, all refs are set, and a play-mode pass through every event type ran with no exceptions. it's an ugly debug layout on purpose, the visuals are yours. how it's split up:

- the real ui went into the two prefabs: `UI (Canvas)` got the panel scripts on `Dialogue` / `MoveSelection` / `CharacterSelection` / every tile, plus a new `InfoDisplays` object (enemy top-left, player bottom-right). `BattleUIManager` got `BattleUIInput`, and an `AudioSource` on `MiscEffectHandler`
- a prefab can't point into another prefab, so the handler → `CommandBox` / `InfoDisplayGroup` refs and `BattleUIInput.commandBox` are **scene overrides**. any new battle scene has to re-wire those
- debug-only stuff lives in the scene only, never the prefabs: `BattleDebug` (the driver + a fake 3v3 of `ShrimpState`s) and `DebugCanvas` (a button grid for every event, navigable with the arrow keys like any other button)
- the driver now inits the fake battle by itself on play, and fakes the logic's own bookkeeping (hp and the status list live on the `ShrimpState`), so spamming buttons stacks properly. `target: side` / `target: next` pick who events hit

what's left:

- **all the visuals.** a few things i touched that you'll want to restyle: the 6 existing tiles got a yellow `selectedColor` (the default 96% white made the cursor invisible), and `Textbox`'s right edge moved in 130px to make room for the new `MoveIcon`
- **`BattleEndHandler`'s win/lose UnityEvents are empty.** what happens after a battle is a scene decision. remember `Die()` has them inverted (see owen's list)
- **camera shake does nothing visible.** it shakes `Main Camera` by 0.3 units, and a screen-space-overlay canvas ignores the camera completely. needs a decision: point `shakeTarget` at a ui root (and bump the strength to pixels), or move the battle canvas to screen-space-camera
- **`MiscEffectHandler.genericEffects` is empty**, so `GenericEffect` just logs "nothing bound". the debug button sends `debug.effect`
- **missing art:** `Art/UI/icon.category.attack` / `.healing` / `.effect` (the move category icons `MoveCategory` asks for) don't exist, and `PlaySound` asks for `Audio/SFX/bonk`. everything falls back to placeholders and logs once

## settings screen (`Assets/Scenes/MainMenu.unity`)

what's done (as of 2026-08-30, not re-checked since andy's mid-rework): all 8 `KeybindRow` components exist with the correct `keybind` picked (no duplicates, no gaps), and `KeybindEditSession` is on the `SettingsMenu` object, which is an ancestor of the rows — so both `GetComponentInParent` (from rows) and `GetComponentInChildren` (from `SettingsMenu`) resolve it. nothing to fix there.

what's left:

- **`bindingText` is unset on all 8 rows.** the rows are functional — submitting one starts a real rebind — they just display nothing. each row currently has only `Icon` + the static label `Text`, so a second TMP child needs adding per row.
- `labelText` is optional. leave it blank to keep whatever label you typed in the scene; assign it to have the row name itself from `KeybindRegistry`.
- **volume sliders are wired to nothing.** `m_OnValueChanged` is empty on all three, and there's nothing to call — see the audio note further down.
- **11 icon sprites unassigned** (8 keybind rows + 3 volume rows). the source art was deleted in `75096c4`; recoverable with `git show 75096c4^:Assets/Art/UI/MainMenu/Settings/keybind.png`.

## project settings

- confirm the player settings actually enforce the fixed 4:3 the UI is built around. the canvas is set up for it (`1920×1440`, match-height, `AspectRatioFitter` on `UIContainer`) but that only pillarboxes — it doesn't stop the window being any shape.
- `Assets/InputSystem_Actions.inputactions` is the untouched unity template. nothing references it, its meta says `generateWrapperCode: 0`, and the real asset is `Assets/Input/GameControls.inputactions`. safe to delete, just noise otherwise.

---

# 2. needs owen

these are all in `Assets/Scripts/UIAndLogicCommunicator/` or the shared data scripts, so they're not ours to fix. the UI codes defensively around most of them, but a few genuinely block things.

## blockers

**`ShrimpState.instanceID` is never assigned.** nothing anywhere writes to it — `TurnManager:28` only ever reads it. so it's `null` on every shrimp, which means every `BattleEvent.sourceId` is null, the UI can't tell shrimp apart, and nothing gets cached. **this is the single biggest blocker for the battle UI.** the intended format is documented in `BattleUIContract`'s own comments: `shrimp.player.1` / `shrimp.enemy.3`.

**there's no player/enemy marker anywhere.** `BattleSetupData` hands the UI one flat `List<ShrimpState>` and `UIShrimpState` has no team field. the UI currently works this out by parsing the id convention above (`BattleSideResolver`), which is why the id format matters beyond just being unique. if the format changes, a new `IShrimpSideParser` can be registered instead of touching every call site.

**`BattleController.Start()` never calls `InitializeBattle`.** it's still the commented-out example block, so the UI never receives the roster.

**`TurnManager` ignores the move the player picked.** `RunTurn` does `ResourceManager.Get<MoveDefinition>("resources/movedata")` — a hardcoded, wrong-cased path — instead of resolving `playerActionID`. line 25 also loads `Get<ShrimpDefinition>("ShrimpData")` into a `newShrimp` local that's never used. note that move/shrimp assets live in `Assets/Shrimp/`, **not** under `Resources/`, so they can't be loaded by path at all as things stand.

## crashes

| where | what |
| --- | --- |
| `DeathManager.CheckForDeath` | `if (playerTeam.Count == 0) { Die(...); }` doesn't `return`, then unconditionally does `playerTeam[0]` → **`ArgumentOutOfRangeException` on the final KO**. same pattern in the enemy branch |
| `StatusManager.DecreaseStatusTurnsLeft` | `shrimp.statuses.Remove(status)` inside `foreach (... in shrimp.statuses)` → **`InvalidOperationException`** as soon as any status expires |
| `DeathManager.CheckForDeath` | `definition.ability.trigger` is dereferenced with no null check. any shrimp with no ability assigned → **`NullReferenceException`** |

## logic bugs

- **`Die()` has win/lose inverted.** `Die(User.Player)` — reached when the *player's* team is empty — queues `BattleWon`. `Die(User.Enemy)` queues `BattleLost`. so losing shows the victory screen. `BattleEndHandler` has a comment warning about this; whoever wires up its two UnityEvents should check which one actually fires rather than trusting the names.
- `DecreaseStatusTurnsLeft` tests `remainingTurns == 0` rather than `<= 0`. a status that somehow lands on a negative count never expires.

## data gaps

- **`statusID` is blank on all ~40 status assets.** `StatusApplied`/`StatusRemoved` pass it in `strings[0]`, so that string is empty and the UI can't tell which status changed. it falls back to "the one on the end of the list", which is a guess.
- **`iconID` is placeholder keyboard-mash** on moves/statuses/abilities (`frghjk`, `ghjk`, …) with no matching art. `pfpID` is blank on 17 of 18 shrimp. `UISprites` falls back to `test.placeholder` so nothing renders as a broken null, but nothing renders *correctly* either.
- **status stat changes are never reported.** statuses change what attack/speed resolve to, but nothing tells the UI the new numbers — `UIShrimpState.speed`/`attack` are snapshots taken at battle start. recomputing them UI-side would mean copy-pasting `ShrimpState.GetSpeed`/`GetAttack` into the UI where it'd rot the moment the formula changes. **ask:** put the new value in `deltaValue`/`finalValue` on the status events, or add a stat-changed event.
- **`MoveDefinition` has no category field.** the UI guesses from the sign of `power` (`< 0` → healing, `> 0` → attack, else effect). all of that guessing is quarantined in `MoveCategory.cs` so swapping to a real enum later is a one-file change — but it is a guess, and it needs a real decision.
- `targetId`, `flavorText`, `maxValue`, `ints`, `floats`, `bools` on `BattleEvent` are never populated by anything. that's fine and probably intended — they're escape hatches for designers. the UI generates its own flavor text and treats a populated `flavorText` as an override. worth knowing they're not a source of truth.

---

# 3. later / misc

nothing here is blocking, just things we've deliberately left.

**the DOTween animation pass.** every minion mutator already takes an `Action onComplete` and every handler already waits on it — the callbacks just fire immediately for now. when animations land, the tween goes *inside* the minion method and calls `onComplete` when it finishes, and **no handler changes**. every spot is marked `// TODO (animation):`.

**keybind visuals.** two deliberate holes in `KeybindRow`, both marked:
- `SetWaitingForInput(bool)` — currently just swaps the text for `"..."`. the "press a key" treatment (blinking, overlay, whatever) goes here.
- `SetConflicting(bool)` — currently empty. detection is *done and correct*: `KeybindEditSession` works out conflicts and pokes every row when they change. only the highlight is missing.
- the screen-wide "duplicate binds, these will reset if you leave" warning has no home yet either. the behaviour it warns about **is** already wired — leaving with conflicts factory-resets.

**audio is gone.** `AudioManager.cs` and `AudioMixer.mixer` were deleted by `fe5fc78` (the same revert that killed the old rebind screen), which is why the three volume sliders have nothing to call. recoverable with `git show fe5fc78^`. `MiscEffectHandler` also wants an `AudioSource` for `PlaySound` events.

**`BattleUIModel.cs` is 100% commented out.** every line. it references a dead design (`IBattleUIModel`, `BattleSnapshot`, `ButtonData`) whose types don't exist anywhere. safe to delete once owen confirms.

**there is no test suite.** the test-framework package is installed but there are no test assemblies or test files, and no asmdefs. the automated check is `python Tools/compilecheck.py`, which compiles everything against unity's assemblies and exits non-zero on any error. **it's currently broken:** `dotnet build` dies with `MSB3107` on the `Assembly-CSharp-firstpass.csproj` project reference before compiling anything.

**the unity cli can drive the editor now.** `com.unity.pipeline` was added to the manifest (2026-10-16), so with unity open, `unity command ...` can edit scenes/prefabs, recompile, enter play mode and screenshot the game view. that's how the battle scene got wired and tested. it's an experimental package (`0.8.0-exp.1`), so if it ever causes trouble it's safe to remove

**no wiki page for the keybinding system yet.** the pending-edit model (edits don't go live until you leave the settings screen, so you can't bind everything to one key and lock yourself out) is probably the least guessable thing in the UI layer and deserves its own page.

---

*written by Claude Opus 5, battle scene section rewritten by Claude Opus 5.5. findings verified against the repo, not recalled — but re-check anything here before acting on it, since the code moves faster than the wiki.*
