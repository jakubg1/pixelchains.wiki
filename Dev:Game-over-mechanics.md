# Game over mechanics

When you run out of shuffles, the game ends. In order to display all animations associated with it properly, there's a couple of variables that are working together.

## Requirements

The game over sequence starts once all of following conditions are met:

* If it's a standard mode:
  * No more moves are available.
  * No more shuffles are remaining.
  * There's no chain reaction occurring.

* If it's a time attack mode:
  * All of the time remaining is gone.
  * No more emergency shuffles are remaining (see [[Time attack#Emergency shuffles]]).
  * A player has the control granted (a player can rotate a chain).

## End user point of view

From the view of the player, the game over event sequence doesn't differ much from the original game. The following things are appearing:

* All chains are starting to shake.
* After a few seconds, the chains are dropped. The drop looks same like the collected chain animation.
* Once there are no more chains visible onscreen, the screen starts darkening and a red label is shown onscreen, showing the cause of the end of the game.
* After next few seconds, the effects from the point above are fading, and the board tiles are disappearing.
* _A window appears, showing the game stats, new high score information if so, and a button that will send the player back to main menu (not coded yet)._

A gif showing the majority of things that happen above:

![](https://cdn.discordapp.com/attachments/531166596840947713/532306699877351427/chain7.gif)

## Developer point of view

### Variables

Following variables are used to handle the game over event:

* `gameOver` (bool)
* `gameOverActive` (bool)
* `gameOverDrop` (bool)
* `gameOverTime` (number)

There are several other variables that are as important as these above, but they're designed also for other things: `interactionAllowed`, `onscreenMessage`, `chains` etc.

### Changes in variables

This is how the game over sequence is running in the code:

#### Standard mode

Every time the control is given back to the player, a `detectChainMatches()` function is checking if there are any matches left. If none, and all other requirements are met, an `endGame()` function is executed.

#### Time attack mode

In a `calculateAnimations()` function that is called every frame, in the "Time counting" section a frame time is subtracted, making time flow regardless of FPS. If the timer goes to or below 0, it's set back to 0 and an `endGame()` function is executed.

---

When `endGame()` function is executed, the game is over. It sets `gameOverActive` to `true` and `interactionAllowed` to `false` (revokes the permission to rotate chains). The true start of the game over sequence is setting a `gameOverActive` variable to `true`.

Now two things happen, both in the `calculateAnimations()` function.

The first is happening in the "Chain animating" section. For each chain, the only requirement to activate a block (i. e. `gameOverActive == true`) is met. Inside, every 0.02 seconds (it's counted in a `gameOverTime` key of each chain data), a `gameOverOffset` key of the chain data is changed to a random position in a small range. That value is interpreted when drawing chain sprites, and because the values are random, the chains seem to shake.

The second thing that happens when `gameOverActive == true` is happening in the "Game over" section and it's basically counting up the time for how long the chains were shaking. The counter is stored in a variable called `gameOverTime` (it's not a key in the chain data, it's a global variable!). When it exceeds 2, the following things happen:

* `gameOverActive` is set back to `false`.
* `gameOverTime` is set back to 0.
* `gameOver` is set to `true`.
* `gameOverDrop` is set to `true`.
* All chains are dropped.

Next, the game is waiting until there are no more falling chains remaining (a table containing data of them is empty). When it is, and, of course, when `gameOverDrop == true`, then it's set back to `false` and a proper message is displayed onscreen.

After the message fades (see [[Dev:Messages#End]]), an `endLevel()` function is executed and all board tiles are fading.