in a battle scene, this is the master script that communicates with any applicable logic code, and reacts depending on what game logic requests. logic requests are received and stored in a queue, which will be subsequently dequeued as the player progresses.

**the important takeaway here is that there is only one BattleUIManager copy in any scene, and any applicable handlers will be attached onto an empty child object, and referenced.** the below is a picture of how that could look like

![example of battle ui manager hiearchy layout](https://files.catbox.moe/y6jj6a.png)


each handler will inherit from `IBattleEventHandler`, which is a part of the ui/logic contract (`BattleUIContract`). recall that `IBattleEventHandler` has two things: `CanHandle` (`bool`) and `HandleEvent` (`IEnumerator`)

