# Game Design

## Objective
The objective of the game is to stay alive while achieving the highest score possible.

## Rules
Whatever the server Game State rules, is absolute regardless of how the client may seen it.
So even if a client may strongly believe there opponent lost first, if the server said they lost first then that is the ruling. 
If a client disconnects during a game, they automatically surrender, which means they lost.
No one is allowed to join a game that has already started. 

King - Highest Score and Survived the Longest <br>
Winner - Survived the Longest but doesn't have the highest score <br>
Fallen King - Has the Highest Score but has Fallen before the end <br>
Sorry... - Maybe next time you'll place better.. <br>

## Ghosts/AI

Ghosts play a major part in Pac-man, and having them remain a threat in this new larger spread out version of Pac-man was always part of the main focus. With a large amount of room and the number of players increased to 4, it would be difficult for the four ghosts to chase and capture them. Honestly, it some cases the game would simply become a bore. So to keep the ghost threatening, the game starts with the four ghosts (Blinky, Pinky, Inky and Clyde) coming out into the maze. In the original game, Blinky would initially come out and the rest would queue out one at a time after some time as has passed. 

Additionally, to keep the game challenging and to increase the difficulty in the latter stages of the game; random ghost will appear every now and then. When the game is initialized a random number is set for the Ghost Addition countdown, this countdown decreases by one every time the ghosts goes into 'Scatter' mode. Scatter mode is one of the three status that affect a ghost behavior. 

### Three Ghost Modes

The Three Ghosts modes are 'Scatter', 'Home' and 'Chase'. 

#### Scatter
When the Ghosts mode is set to 'Scatter', the ghosts will randomly transverse the game level. In simple terms, wandering around without any real aim/target. As previously noted, in 'Scatter' mode ghosts are randomly added into the game level. While developing and testing, many players didn't notice when a ghost would slip in to the game at this mode, until it was too late. Every time 'Scatter' mode is activated the countdown to an additional ghost decreases and when it hits zero, another ghost is then created and the countdown is set to random number. 
#### Home
Every Ghosts has a corner of the game level, that they call home. As shown in the Picture, Blinky's home is the top right corner of the border, Pinky's home is the top left corner, Inky's home is the bottom left corner and Clyde's home is the bottom right corner. When the Ghost modes is set to 'Home', every ghost go towards there home and circles there home until the mode is changed. 
### Chase
For 'Chase' mode, each ghosts is assigned a target player and will attempt to capture their respective target player. For this version of the game, we will be using A* algorithm for each ghost to find their respective target. However, how the ghosts attempt this feat, depends on the type of ghost it is.
#### Blinky
Blinky has always been known to be the most aggressive ghost of the bunch. A behavior that has been implemented into this version as well.  When 'Chase' mode is active, Blinky will aim directly for his targeted player and won't give up until the target is eliminated or the mode is changed. 
#### Pinky
#### Inky
#### Clyde



## Pellets/Fruits
The Pellets/Super Pellets

Inspired by Nintendo  giving the Pac-man character unique properties to the fruits in Super Smash Brothers. The fruits in this game have their own properties as well. 

### Apple
The red Apple is a simple low reward fruit. A player will gain 50 points for eating an Apple. There is no fruit effect, this is a safe fruit... for now.
### Banana - 10
If you want speed, this is the fruit for you. Pac-man speed will double when this 10 point fruit is consumed. Perfect for when you need a quick escape or see a potential victory bump. Just be careful, because your will be reduced density.
### Cherry - 100
Cherries are simply high reward fruits. A player will gain 350 points for eating a Cherry. There is no fruit effect for cherries, it simply just gives you a lot of points. 
### Grape - 200
Pac-mans are surprising very light-weight and this fruit is enough for the yellow munchers to becomes drunk. The Grapes are definitely the most interesting fruits in the bunch. You do get a slight speed boost, but the price is that you'll lose all control of this drunkard.
### Orange - 250
The Plump Dense Orange fills you up and slows you down. The Pac-mans character slows down to 60% of the thier base speed. This many seem like it could be self-destructive, but used correctly, and this fruit can win you the game. 
### Pear - 50
The Pear/Melon gives you 50 points but the fruit effect is TBD.
### Pretzel - 50
The Pretzel gives you 50 points but the fruit effect is TBD.
### Strawberry - 150
The Strawberry gives you 150 points but the fruit effect is TBD.

### Here's a table cheat sheet for the fruits properties:
| Fruit      | Points/Worth | Fruit Effects on the Pac Characters  |
| -----------|:------------:| :---------------------------------------:|
| Apple      | *50*         | No Effect                            |
| Banana     | *10*         | Speed Increase & Density Decrease    |
| Cherry     | *100*        | No Effect                            |
| Grape      | *200*        | Speed Increase & Lose Control of Pac |
| Orange     | *250*        | Speed Decrease & Density Increase    |
| Pear       | *50*         | TBD                                  |
| Pretzel    | *50*         | TBD                                  |
| Strawberry | *150*        | TBD                                  |


