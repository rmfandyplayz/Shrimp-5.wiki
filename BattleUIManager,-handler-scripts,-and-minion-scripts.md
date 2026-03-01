in a battle scene, there will be three types of scripts that handle all the ui magic.
- `BattleUIManager`
- battle event handlers (which all will inherit `IBattleEventHandler`)
- minion/worker scripts

## `BattleUIManager`
in a giant corporation, `BattleUIManager` can be thought of as the CEO. it is the person that is responsible for delegating tasks, and communicating with other companies (scripts)

`BattleUIManager` is the master script that serves as the only method of talking with game logic. ui update requests are received from game logic and stored in a queue, which will be subsequently dequeued as needed. when processing an event, the code will look through the list of referenced handlers, and find the first handler that can take care of the current `BattleEvent` at hand.

in an applicable scene, there can only be one instance of BattleUIManager, and any applicable handlers will be attached onto an empty child object, and referenced. the below is a picture of how that could look like

<img width="483" height="65" alt="example of BattleUIManager hiearchy in a scene" src="https://github.com/user-attachments/assets/a969db71-b686-42a5-af99-1dac897da9a9" /><br>

## battle event handlers (inheritors of `IBattleEventHandler`)
a handler is like an underling of `BattleUIManager`, but a master of [minion scripts](https://github.com/rmfandyplayz/Shrimp-5/wiki/BattleUIManager,-handler-scripts,-and-minion-scripts#minionworker-scripts). think of it as managers of a corporation. they take tasks from the CEO, and delegate them to workers.

a handler script determines if it is able to process a given `BattleEvent`. if it could, then it will do so in its coroutine. `BattleUIManager` will wait for the handler to finish its task before proceeding to the next.

each handler will inherit from `IBattleEventHandler`, which is a part of `BattleUIContract`. recall that `IBattleEventHandler` has three functions: *bool* `CanHandle()`, *IEnumerator* `HandleEvent()`, and *void* `ForceSkip()`. `CanHandle()` tells battle ui manager whether or not this handler can take care of the current event at hand. `HandleEvent()` will process the event until it's finished. and in the event that the player is impatient and wants to skip the beautifully crafted animations we've made, `ForceSkip()` will skip animations and apply any changes immediately

event handlers itself should ideally *not* do the actual visual updates (i.e. change the value of a healthbar). that should be the job of the minion/worker scripts.

as stated before, any handlers created should be referenced by `BattleUIManager`, and should be an empty object that is a child of `BattleUIManager`

## minion/worker scripts
in a giant corporation, these scripts would be like the employees. they are specialized and each will do either one thing, or a few things. for example, `CommandBox` will handle all visual updates for the elements that go on the bottom of the screen, and take orders from scripts like `DialogueHandler`.

on their own, they will do absolutely nothing, except maybe doing initialization on start/awake. they are to only do something when told by event handlers. **in other words, these scripts just contain utility functions to change certain parts of the ui at will**, and they will be referenced by handler scripts

these scripts don't need to be organized into anywhere specific, since they actually do the work of changing ui (which means they might be in different places)

