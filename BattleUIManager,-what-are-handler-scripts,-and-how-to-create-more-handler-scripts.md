in a battle scene, this is the master script that communicates with any applicable logic code, and reacts depending on what game logic requests. logic requests are received and stored in a queue, which will be subsequently dequeued as the player progresses.

**the important takeaway here is that there is only one BattleUIManager copy in any scene, and any applicable handlers will be attached onto an empty child object, and referenced.** the below is a picture of how that could look like

<img width="483" height="65" alt="BattleUIManagerEx" src="https://github.com/user-attachments/assets/a969db71-b686-42a5-af99-1dac897da9a9" />

each handler will inherit from `IBattleEventHandler`, which is a part of the ui/logic contract (`BattleUIContract`). recall that `IBattleEventHandler` has two things: `CanHandle` (`bool`) and `HandleEvent` (`IEnumerator`)

