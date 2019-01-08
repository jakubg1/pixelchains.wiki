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
  * No more emergency shuffles are remaining (see [Time attack#Emergency shuffles]).
  * There's no chain reaction occurring.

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

### Changes in variables

This is how the game over sequence is running in the code:

(to be continued)