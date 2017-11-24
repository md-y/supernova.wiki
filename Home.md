# How To Play **[ALPHA]**
**TL;DR:** Turns last for 5 seconds and you can select a move to execute during this time. Some moves cost SP which is gained by doing nothing during a turn. Once you have 100SP, you can activate supernova to kill everyone and win the game.
***
## Join A Game
[![Server](https://img.shields.io/badge/Heroku-Join-brightgreen.svg)](https://midymyth.github.io/supernova/?server=aHR0cHM6Ly9zdXBlcm5vdmEtbm9kZS5oZXJva3VhcHAuY29tLw==)

## Controls
Mouse Drag / Arrow Keys: Moves the board <br>
Space / Enter / Scroll Wheel: Zoom <br>
Click: Select a move or tile
## Turns
Everything proceeds with turns that last for 5 seconds. <br>
During this time you can select a move to execute or sacrifice a move. (See below)
## Gameplay
You have one objective: activate "supernova" before anyone else. <br>
Of course, there are requirements for winning. <br>
Supernova costs 100 SP to activate. What's SP? Well...

## SP and Sacrifices
SP or "Sacrifice Points" are points gained from sacrificing turns. <br>
A sacrifice is when you do nothing during a turn. You earn 5 SP for every sacrifice. <br>
If you do nothing the whole game, you'll win in 20 turns or just over 1.5 minutes. However, <br>
people wont let you do that. (If they want to win at least) <br>

## Moves
Each turn you have two options:
* Sacrifice a turn
* Execute a move <br>

If you execute a move, you have two more options:
* Execute a natural move
* Spend SP to execute a sacrifice move

There is one difference between these moves: natural moves are free and sacrifice moves cost SP. <br>
Each move is different and below is a table to show what each one does.
***
Move|Description|Damage|Range (Tiles)|Activation Order|Cost (SP)
---|---|---|---|---|---|
Move|Move to another tile||5||
Attack|Damage another enemy|Direct Hit: 25 <br>One Tile Away: 15|5|After Movement|
Charge|Damage another enemy|25|1|Before Movement|
Guard|Reduce damage from one attack by 10%|-10%||First|5
Half Block|Reduce damage by 50% for 2 turns|-50%||First|25
Full Block|Null all attacks for 1 turn except supernova|-&#x221e;||First|50
Supernova|Kill everyone and win the game|&#x221e;|&#x221e;|Last|100
## Death
Reducing a player's health to 0 causes them to [die](http://knowyourmeme.com/photos/70976-people-die-if-they-are-killed). <br>When a player dies, they re-enter the game instantly with no SP. <br>
If you kill a player, you gain 15 SP.
