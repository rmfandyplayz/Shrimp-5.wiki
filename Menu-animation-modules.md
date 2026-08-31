how the main menu / settings / credits screens animate, and why the animation isn't written inside the menus any more.

if you just want to change a timing, skip to [the inspector fields](#what-the-inspector-actually-shows-you). if you're adding a whole new kind of animation, see [adding a new module type](#adding-a-new-module-type).

## the idea

a menu doesn't know how it animates. it just announces "i'm opening" / "i'm closing", and anything attached that cares responds.

this is the same pattern as `MenuInteractable` + `IMenuFeedback` (`Assets/Scripts/UI/Generic/`) that the buttons already use — the button doesn't know what "being selected" looks like, it just tells its `UIFeedback_*` components that it happened. menu animation works the same way, except animations take *time*, so the modules get a completion callback instead of being fire-and-forget.

so the whole system is four pieces:

| script | what it is |
| --- | --- |
| `MenuBase` | the menu. collects whatever animation modules are attached, plays them, waits for the slowest one to finish |
| `IMenuAnimation` | the contract. `PlayIn(onComplete)`, `PlayOut(onComplete)`, `ResetState()` |
| `MenuAnimationBase` | base class for modules. remembers where everything started so it can put it back |
| `MenuAnim_Transition` | the actual workhorse module. slides / fades / scales a group of things |

everything except `MenuBase` lives in `Assets/Scripts/UI/Menus/MenuAnimationModules/`.

**to give a menu an animation, add a `MenuAnim_Transition` to it. to take it away, delete the component.** nothing in `MenuBase` changes either way, which is the entire point.

## `MenuBase`

on `Awake` it does `GetComponentsInChildren<IMenuAnimation>(includeInactive: true)` and keeps the list. so modules can sit on the menu root *or* on the child they animate, whichever reads better.

`AnimateIn` / `AnimateOut` fire every module at once and count them back in — `onComplete` runs when the **last** one reports done. it's a counter and not a timer because a module has no way of knowing how long the others take.

> ⚠️ **a module must call `onComplete` exactly once.** if it never does, `MenuManager` sits there waiting and the menu never becomes interactable. if it does it twice, the next menu can get unlocked early.

if a menu has **no** modules at all it falls back to a plain fade (`fallbackFadeDuration`), so a menu with nothing attached still appears instead of popping in.

`MenuBase` also exposes `onMenuOpenedEvent` / `onMenuClosedEvent` `UnityEvent`s next to the virtual `OnMenuOpened()` / `OnMenuClosed()` hooks, for when you want something to react on open/close but don't want to write a class for it. `SettingsMenu` uses the virtual hooks to start and commit the keybind session (`KeybindEditSession`, in `Assets/Scripts/UI/Input/`).

## `MenuAnim_Transition`

one module = **"these things animate together, like this."**

that's the bit worth remembering: modules are grouped by *shared timing*, not by property. it's tempting to imagine a Slide module and a Fade module, but that falls apart immediately — on the main menu the logo slides for 0.35s on `OutCubic` while fading for 0.35s on the default ease, and the background art slides for 0.7s on `OutQuint` while fading for 0.45s. duration and ease differ **per channel on the same element**, so splitting them into separate components would just mean keeping two components' delays in sync by hand forever.

so instead one module has three channels you can independently switch on:

- **move** — axis (X/Y), space (anchored/world), value, duration, ease
- **fade** — value, duration, ease
- **scale** — value, duration, ease

plus a `targets` list, a `delay`, and a `stagger`. and two complete copies of all that: one for opening, one for closing, because they're usually different.

### `value` always means "hidden"

the single most confusing thing if you forget it:

- **opening** tweens `.From(value)` up to wherever the element actually sits in the scene
- **closing** tweens from where it sits *out to* `value`

so `value` is always the offscreen/invisible state, in both directions. you never type the element's real position anywhere — that's just wherever you dragged it in the scene, and the module reads it at runtime.

### `stagger` is what the target list is for

the four main menu buttons cascading in 0.1s apart ("the waterfall") are **one module with four targets and `stagger: 0.1`**, not four components.

a **negative stagger runs the cascade backwards**, which is exactly how the exit works — the buttons leave in reverse order. `delay: 0.5, stagger: -0.05` gives 0.5, 0.45, 0.4, 0.35 down the list. delays are clamped at 0 so you can't accidentally go negative.

### what the inspector actually shows you

```
MainMenu (GameObject)
├── MainMenu (script)                ← no animation data in here at all
├── MenuAnim_Transition  "black panel"
│     targets: [BlackPanel]
│     IN   move: AnchorX 500 · delay 0    · 0.5s · OutQuad
│     OUT  move: AnchorX 500 · delay 0.3  · 0.5s · OutQuad
├── MenuAnim_Transition  "logo"
│     targets: [GameLogo]
│     IN   move: AnchorX 300 · delay 0.4  · 0.35s · OutCubic   fade: 0 · 0.35s
│     OUT  move: AnchorX 300 · delay 0.55 · 0.2s  · OutCubic   fade: 0 · 0.2s
├── MenuAnim_Transition  "button waterfall"
│     targets: [Play, Settings, Credits, Exit]
│     IN   move: AnchorX 300 · delay 0.5 · stagger  0.1  · 0.5s · OutQuad   fade: 0
│     OUT  move: AnchorX 300 · delay 0.5 · stagger -0.05 · 0.2s · OutQuad   fade: 0
└── MenuAnim_Transition  "background art"
      targets: [BackgroundArt]
      IN   move: AnchorY -50 · delay 0.2  · 0.7s · OutQuint   fade: 0 · 0.45s
      OUT  move: AnchorY -50 · delay 0.35 · 0.7s · OutQuint   fade: 0 · 0.45s
```

that `label` field at the top of each module does nothing — it's purely so four identical-looking components on one object are tellable apart in the inspector.

current module counts: **main menu 4, settings 3, credits 2.**

## `MenuAnimationBase`

every module inherits this, and it handles the two boring things every animation needs.

**the target list.** leaving `targets` empty means "animate the object i'm attached to", same convention `UIFeedback_Scale` already uses for its target field. if you fill the list in but every slot is empty it warns instead of silently animating the menu root, because that looks like the animation is broken rather than the references being broken.

**putting things back.** on `Awake` it snapshots every target's anchored position, world position, local scale and alpha. `ResetState()` kills any running tweens and restores all of that. `MenuBase.AnimateIn` calls it before playing, so replaying a menu always starts from a clean slate.

> this used to live in `MenuBase`, which meant `MenuBase` had to know about every property any menu might ever want to animate. now a module cleans up after itself and `MenuBase` doesn't care.

⚠️ **the snapshot is taken at `Awake`.** whatever position an element has in the scene is its "home". if something else moves it before `Awake` runs, that becomes home instead.

## adding a new module type

a new kind of animation is a new class implementing `IMenuAnimation`. inherit `MenuAnimationBase` to get the target list and the snapshot/restore for free, then implement `PlayIn` and `PlayOut`:

```csharp
public class MenuAnim_Shake : MenuAnimationBase
{
    public override void PlayIn(Action onComplete) { /* ... */ onComplete(); }
    public override void PlayOut(Action onComplete) { /* ... */ onComplete(); }
}
```

drop it on a menu and `MenuBase` picks it up automatically. **no changes to `MenuBase`, `MenuManager`, or any existing module.**

## gotchas

**anchored vs world space.** the move channel has a `space` setting and it's almost always `Anchored`. the one exception is the settings menu's scroll panel, which was originally written with `DOMoveX` — converting it to anchored makes it slide in from a visibly different place. if a slide starts from somewhere weird, check this first.

**`cg` has to be the menu's own `CanvasGroup`.** `MenuBase` resolves it with `GetComponent`, deliberately not `GetComponentInChildren` — the latter used to reach down and grab the scroll area's `CanvasGroup` on the settings screen, so `cg.interactable` was gating the wrong thing. if a menu has no `CanvasGroup` of its own one gets added at runtime with a warning.

**`MenuManager` is unchanged by all this.** it still just calls `AnimateIn` / `AnimateOut` and doesn't know modules exist.

## the migration button

the animations were originally hardcoded DOTween sequences inside `MainMenu.cs` / `SettingsMenu.cs` / `CreditsMenu.cs`. converting them by hand would've meant re-dragging every target and re-typing every timing, so each of those three scripts has:

**right click the component → "Migrate animation to modules"**

which reads the old serialized references still on the component and builds the modules with the exact original values. safe to re-run — it clears the modules it made last time instead of stacking more.

those three classes are otherwise empty now (`SettingsMenu` still owns the keybind session hookup). the `[Header("legacy refs")]` fields on them exist *only* to feed the migration button — once you're happy the animations look right, those fields and `MenuAnimMigration.cs` can be deleted.

---

*written by Claude Opus 5 alongside the refactor it describes*
