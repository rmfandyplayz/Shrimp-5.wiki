the battle contract is the agreement between the game's logic, and the game's ui. the game's ui will expect certain things to be received from the game's logic, and in return, the game's logic will expect that ui code responds correctly.

overview of the contents of `BattleUIContract`:
- `BattleEvent`: a bundle of data that game logic will send to ui. contains stuff like the `BattleEventType`, the target and the source, initial and final values, and a section to send extra, miscellaneous data in case it's needed
  - has a `BattleEventType`: specifies what kind of event the ui should handle. basically tells ui what part of the ui should be updated
- `BattleSetupData`: a bundle of data (specifically `ShrimpState`) sent at the beginning of the battle so that the ui can display things correctly initially
- `IBattleUI`: probably only gonna be inherited by one script (which is `BattleUIManager`). inheritors of this interface will serve as the communication between logic/ui. logic will communicate to ui via the `QueueEvent()` function
- `IBattleCommands`: this is the way for ui to communicate user inputs to logic. **TODO: may want to elaborate on this as we flesh out ui inputs more**
- `IBattleEventHandler`: inherited by handler scripts. see [this page](https://github.com/rmfandyplayz/Shrimp-5/wiki/BattleUIManager,-handler-scripts,-and-minion-scripts#battle-event-handlers-inheritors-of-ibattleeventhandler) for more info 
- `BattleKeys`: a dictionary of agreed-upon string names to things like root paths and registry naming of different things. this is so there are no magic strings when doing stuff with registry namings (and also everything is organized in one place)