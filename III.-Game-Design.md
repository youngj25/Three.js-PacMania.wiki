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
Every Ghosts has a corner of the game level, that they call home. As shown in the following Picture, Blinky's home is the top right corner of the border, Pinky's home is the top left corner, Inky's home is the bottom left corner and Clyde's home is the bottom right corner. When the Ghost modes is set to 'Home', every ghost go towards there home and circles there home until the mode is changed.

<p align="center">
<img align-text="center" src="https://github.com/youngj25/Three.js-PacMania/blob/master/Images/Github%20Wiki/ghostHome.png?raw=true">
</p>

#### Chase
For 'Chase' mode, each ghosts is assigned a target player and will attempt to capture their respective target player. For this version of the game, we will be using A* algorithm for each ghost to find their respective target. However, how the ghosts attempt this feat, depends on the type of ghost it is.

##### Ghosts:

There are four types of ghosts in Pac-man, (Blinky, Pinky, Inky & Clyde) and these ghosts spend their entire time traversing the game map. However, how they traverse the map greatly depends on the server’s ghosts setting. There are three different settings that change randomly throughout the course of the game and they are “Scatter”, “Go Home” and “Chase”. When the ghost setting is set to “Scatter”, all ghosts randomly moves throughout the map, not aiming for any location or player, but randomly going in any available directions. 

However, when the ghost setting is set to “Chase”, then each ghost behaves in their own unique way and take on different strategies to eliminate their target. They will randomly lock onto a player and chase that player until the setting is changed or until that player has been removed. If a player being chased by a ghost is removed, it will randomly chase another player and the pursuit continues. What is amazing about their unique method of pursuing a player is that they all use the same search algorithm, A*, to find their target. For this game, the ghost behavior in “Chase” will be slightly different from the classic game to ensure a better game experience for the player. This game doesn’t only have four ghosts, but multiple numbers of the same ghosts. So, to prevent the ghosts constantly following behind Pac-man in this enlarged map, the original ghosts AI will be altered for most of the ghosts.

###### Blinky
<p align="center">
<img align-text="center" src="https://github.com/youngj25/Three.js-PacMania/blob/master/Images/OriginalSprites/Ghosts/Blinky/BlinkyR1.png?raw=true">
</p>
Blinky, the red ghost, has always been the most aggressive ghost. It will always take the most direct route (without turning around) to get to its target. In the classic game of Pac-man, Blinky will always go directly for Pac-man taking the shortest path possible. For this variation of the game, Blinky aggressive approach will remain the same. When the ghost setting is changed to “Chase,” Blinky uses the A* algorithm to find the shortest path to the target player current node location and finds the fastest route to its goal. Although this mean that in cases with multiple Blinky, they will group up together on the shortest path with no variety whatsoever. This will be allowed to keep Blinky as the most aggressive ghost in the game. 

###### Pinky
<p align="center">
<img align-text="center" src="https://github.com/youngj25/Three.js-PacMania/blob/master/Images/OriginalSprites/Ghosts/Pinky/PinkyR1.png?raw=true">
</p>
Pinky is the pink ghost; whose original name means “ambusher”. It will always take an indirect route to not chase the target player but meet the target player a few steps in the future. If Blinky and Pinky had the same target player, Blinky would chase the player around the map and Pinky would see which direction the player was going and where it will be if it continued its course. In the classic Pac-man game, Pinky would target the node location two ahead of where the target player currently was, to “Ambush” the player. But keeping this idea for the enlarged map, would often time cause the multiple Pinky ghosts to bunch together like the Blinky ghosts. For this game, Pinky, in “Chase” mode, will look at all the nodes with 3 squares of the target Pac-man current node location. Then randomly select one of those nodes locations and then use A* algorithm to find the shortest path there. Yes, at times it may lock onto Pac-man current location and chase it like Blinky, but most often it causes Pinky to approach the Pac-man character from an unforeseeable angle and cause the Player to make panic choices. At the end of this Ghost section will be a image demonstrating Pinky Sectional search.

###### Inky
<p align="center">
<img align-text="center" src="https://github.com/youngj25/Three.js-PacMania/blob/master/Images/OriginalSprites/Ghosts/Inky/InkyR1.png?raw=true">
</p>
In the classic Game of Pac-man Inky, the blue ghost, chases the targeted player in an unusual matter. It uses both Blinky and Pac-man positioning to decide on a target location instead of Pac-man which make it very difficult to predict how Inky will move. Which is why Inky original name, “whimsical” makes sense. But for a similar reason to Pinky, to stop multiple Inkys from bunching up together like Blinky; Inky targeting node will be changed. Inky will now randomly aim for a node that is located within 4 blocks of the targeted player. At the end of this Ghost section will be a image demonstrating Inky Sectional search.

###### Clyde
<p align="center">
<img align-text="center" src="https://github.com/youngj25/Three.js-PacMania/blob/master/Images/OriginalSprites/Ghosts/Clyde/ClydeR1.png?raw=true">
</p>
In the classic game, Clyde, the orange ghost, will chase Pac-man the same way Blinky does until Pac-man is within a certain range of Pac-man, then it will run towards home and try again once it’s out of range. For a ghost to have this kind of such inconsistency on such a large maze will mean you’ll literally have to just. On this enlarged map, the players would never have to worry about Clyde, because it will rare for the players to entrapped by Clyde or simply impossible. So, to accommodate, Clyde looks at all the nodes that are within 6 blocks of the target Pac-man and then randomly choose a node and pursues. Often this will result with Clyde going to bizarre locations on that map, but at times it will provide additional support in entrapping the target player. At the end of this Ghost section will be a image demonstrating Clyde Sectional search.

<p align="center">
<img align-text="center" src="https://github.com/youngj25/Three.js-PacMania/blob/master/Images/Github%20Wiki/sections.png?raw=true">
</p>

All four of these Ghosts uses the A* algorithm to eliminate their selected targets in their very own unique way. 

Ghost Additional Information Source: http://gameinternals.com/post/2072558330/understanding-pac-man-ghost-behavior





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
The Pretzel gives you 50 points but the fruit effect is that all ghosts will immediately stop there current action and run home. The ghost settings will immediately be set to 'Home' with a set countdown. 
### Strawberry - 150
The Strawberry gives you 150 points but the fruit effect is that Ghosts will immediately start chasing after the player who ate the fruit. The ghost settings will immediately be set to 'Chase' with an extended countdown. 

### Here's a table cheat sheet for the fruits properties:
| Fruit      | Points/Worth | Fruit Effects on the Pac Characters  |
| -----------|:------------:| :---------------------------------------:|
| Apple      | *50*         | No Effect                            |
| Banana     | *10*         | Speed Increase & Density Decrease    |
| Cherry     | *100*        | No Effect                            |
| Grape      | *200*        | Speed Increase & Lose Control of Pac |
| Orange     | *250*        | Speed Decrease & Density Increase    |
| Pear       | *50*         | TBD                                  |
| Pretzel    | *50*         | Repels Ghosts and send them Home     |
| Strawberry | *150*        | Attract Ghosts to the Players        |


