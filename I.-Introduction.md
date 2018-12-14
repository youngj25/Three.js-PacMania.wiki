# Introduction

## Purpose:

The objective of this project is to develop a web application that will allow up to four users to compete against one another in a real time environment. The application will provide means that will allow users on various type of devices to still operate their characters.

This idea originated when a few of my friends and I went to Barcade in downtown New Haven, Connecticut. We enjoyed playing the 4-Player Pac-man so much that one of my friends randomly said out, “There should be an online version of this!!” So, I used Namaco's Pac-man as the basis for this project.

## Background:

The original Pac-man game was on one device (The Atari 2600) made for only one player to enjoy at a time. Over the years, various versions of the beloved Pac-man sprung up on devices such as the Super Nintendo, Nintendo 64, Gameboy, Xbox, Wii and Wii U… But never has a Pac-man game allowed for multiple players to play against each other online.

There has been fan made version available online but none of them had the capabilities of allowing for multiple players to play against each other. The fan-made Pac-man games on kongregate.com and sploder.com offer similar ideas but still very different. In kongregate’s Pac-game there is no ghost and in the specified sploder’s Pac-game it is limited to two players, where the second player is the ghost.

In 2011, Namco released a multi-player Pac-man game called, “Pac-man Battle Royale” which allowed for up to four players to play at once. However, it did not have online capabilities which meant that all the players had to be in the same room. My project aims at connecting four different users, regardless of their location, into one Pac-man game where the thrills of avoiding ghost and fun of eating pellets still exist.


## Game Play:

The objective of this is game is to survive longer than the other Pac-man players while achieving the highest score possible. At the beginning of the game there are four ghosts running around the map, if any of the Pac-man sprites (character) encounter/collide with these ghosts, they will be removed from the game. So, to survive, a player basically needs to avoid all the ghosts. However, to make this interesting, I added the Pac-man fruits into the game and gave them various properties/abilities. Depending on what the player eats, the player’s character will be rewarded or penalized. If a player eats a banana the Pac-man sprite speed will double for a set amount of time but hidden with this positive fruit are a couple of bad fruits that will cause possible hindrance for Pac-man sprites. If a player consumes an orange, then that player speed is reduced 80% (which is noticeably slower than the ghost) for a brief amount of time. Additional to that, if a player eats the grapes, the Pac-man sprite speed increases by 50% but the player will have no control over the Pac-man sprite. The Pac-man sprite won’t purposely aim for a ghost, but often while the Pac-man sprite (is in this ‘drunken’ state) will end up colliding with a ghost. These small changes add various aspects of risks and rewards to the game, making players hesitate before going for the bonus points. As noted in the Tutorial, “Be careful what you Eat!”

## Ghosts:

There are four types of ghosts in Pac-man, (Blinky, Pinky, Inky & Clyde) and these ghosts spend their entire time traversing the game map. However, how they traverse the map greatly depends on the server’s ghosts setting. There are three different settings that change randomly throughout the course of the game and they are “Scatter”, “Go Home” and “Chase”. When the ghost setting is set to “Scatter”, all ghosts randomly moves throughout the map, not aiming for any location or player, but randomly going in any available directions. 

When the ghost setting is set to “Go Home”, each Ghost goes to their respective corners of the level and encircles that area. All four ghosts can be seen encircling their respective corners in the image. This is visible in the image below.

<p align="center">
<img align-text="center" src="https://github.com/youngj25/Three.js-PacMania/blob/master/Images/Github%20Wiki/ghostHome.png?raw=true">
</p>

However, when the ghost setting is set to “Chase”, then each ghost behaves in their own unique way and take on different strategies to eliminate their target. They will randomly lock onto a player and chase that player until the setting is changed or until that player has been removed. If a player being chased by a ghost is removed, it will randomly chase another player and the pursuit continues. What is amazing about their unique method of pursuing a player is that they all use the same search algorithm, A*, to find their target. For this game, the ghost behavior in “Chase” will be slightly different from the classic game to ensure a better game experience for the player. This game doesn’t only have four ghosts, but multiple numbers of the same ghosts. So, to prevent the ghosts constantly following behind Pac-man in this enlarged map, the original ghosts AI will be altered for most of the ghosts.

### Blinky
<p align="center">
<img align-text="center" src="https://github.com/youngj25/Three.js-PacMania/blob/master/Images/OriginalSprites/Ghosts/Blinky/BlinkyR1.png?raw=true">
</p>
Blinky, the red ghost, has always been the most aggressive ghost. It will always take the most direct route (without turning around) to get to its target. In the classic game of Pac-man, Blinky will always go directly for Pac-man taking the shortest path possible. For this variation of the game, Blinky aggressive approach will remain the same. When the ghost setting is changed to “Chase,” Blinky uses the A* algorithm to find the shortest path to the target player current node location and finds the fastest route to its goal. Although this mean that in cases with multiple Blinky, they will group up together on the shortest path with no variety whatsoever. This will be allowed to keep Blinky as the most aggressive ghost in the game. 

### Pinky
<p align="center">
<img align-text="center" src="https://github.com/youngj25/Three.js-PacMania/blob/master/Images/OriginalSprites/Ghosts/Pinky/PinkyR1.png?raw=true">
</p>
Pinky is the pink ghost; whose original name means “ambusher”. It will always take an indirect route to not chase the target player but meet the target player a few steps in the future. If Blinky and Pinky had the same target player, Blinky would chase the player around the map and Pinky would see which direction the player was going and where it will be if it continued its course. In the classic Pac-man game, Pinky would target the node location two ahead of where the target player currently was, to “Ambush” the player. But keeping this idea for the enlarged map, would often time cause the multiple Pinky ghosts to bunch together like the Blinky ghosts. For this game, Pinky, in “Chase” mode, will look at all the nodes with 3 squares of the target Pac-man current node location. Then randomly select one of those nodes locations and then use A* algorithm to find the shortest path there. Yes, at times it may lock onto Pac-man current location and chase it like Blinky, but most often it causes Pinky to approach the Pac-man character from an unforeseeable angle and cause the Player to make panic choices. At the end of this Ghost section will be a image demonstrating Pinky Sectional search.

### Inky
<p align="center">
<img align-text="center" src="https://github.com/youngj25/Three.js-PacMania/blob/master/Images/OriginalSprites/Ghosts/Inky/InkyR1.png?raw=true">
</p>
In the classic Game of Pac-man Inky, the blue ghost, chases the targeted player in an unusual matter. It uses both Blinky and Pac-man positioning to decide on a target location instead of Pac-man which make it very difficult to predict how Inky will move. Which is why Inky original name, “whimsical” makes sense. But for a similar reason to Pinky, to stop multiple Inkys from bunching up together like Blinky; Inky targeting node will be changed. Inky will now randomly aim for a node that is located within 4 blocks of the targeted player. At the end of this Ghost section will be a image demonstrating Inky Sectional search.

### Clyde
<p align="center">
<img align-text="center" src="https://github.com/youngj25/Three.js-PacMania/blob/master/Images/OriginalSprites/Ghosts/Clyde/ClydeR1.png?raw=true">
</p>
In the classic game, Clyde, the orange ghost, will chase Pac-man the same way Blinky does until Pac-man is within a certain range of Pac-man, then it will run towards home and try again once it’s out of range. For a ghost to have this kind of such inconsistency on such a large maze will mean you’ll literally have to just. On this enlarged map, the players would never have to worry about Clyde, because it will rare for the players to entrapped by Clyde or simply impossible. So, to accommodate, Clyde looks at all the nodes that are within 6 blocks of the target Pac-man and then randomly choose a node and pursues. Often this will result with Clyde going to bizarre locations on that map, but at times it will provide additional support in entrapping the target player. At the end of this Ghost section will be a image demonstrating Clyde Sectional search.

<p align="center">
<img align-text="center" src="https://github.com/youngj25/Three.js-PacMania/blob/master/Images/Github%20Wiki/sections.png?raw=true">
</p>

All four of these Ghosts uses the A* algorithm to eliminate their selected targets in their very own unique way. 

Ghost Additional Information Source: http://gameinternals.com/post/2072558330/understanding-pac-man-ghost-behavior

## Behind the Scenes:

This may all seem to be relatively simple but there is much precise details and strategies occurring behind the scenes. The main thing to be understood is that the server on Amazon Web Service EC2 runs and manages the game. Only bare minimum work is performed on the client side, which allows for the client to display the results faster and give an appearance of synchronous gameplay among all clients. The client receives the user inputs from the arrow keys and then emit the event to the server. 

Now on both the client side and on the server side, there exists an array of nodes (set points and locations). For Game Level 1 there are 41 nodes, a map of their location can be seen in figure below.

On the server side, every Pac-man sprite has an ‘Intended Direction’ and a ‘Direction’ variable. The ‘Direction’ variable is preset depending on the player but using player 1 as an example the ‘Direction’ variable would be set to “North”. When a Pac-man sprite’s ‘Direction’ variable is set to “North” it will look at what node is north/above its current node/location and then aim for that node. As an example, if my Pac-man sprite was at node 22 and the ‘Direction’ variable is set to “North”, it will go to the node “North” of node 22, which is node 6.  If there isn’t a “North” node above the current node, then a value of -1 will be returned and the Pac-man sprite will remain at its current location until the “Direction” has changed.  So, when all the client’s report that a specific player Pac-man has all arrived at a specified node, then the server uses the ‘Direction’ to determine the next node to send out to all the clients. The ‘Direction’ variable cannot be directly set by the user, it can only be changed by the ‘Intended Direction’ variable.

When the server receives the arrow keys events from a player, it uses that information to set the ‘Intended Direction’ to either “North”, “East”, “South” or “West.” When all the Pac-man sprite of a player arrive at a node and that node allows for the opportunity to go in the ‘Intended Direction’ from the user, then the ‘Direction’ variables changes to the ‘Intended Direction’ variable and follows that path.  As an example, whenever a Pac-man sprite ‘Direction’ is set to “East” and it is currently moving from node 21 to node 30,  the up-arrow key is pressed and sent to the server, the “Intended Direction” will be set to “North”.  However, when the Pac-man sprite arrives at node 30, the opportunity for it to move “North” is unavailable and thus the ‘Direction’ variable is not changed, and it continues to the “East” node, node 31.  Now when the Pac-man sprite arrives at node 31, it will have the opportunity to go “North” and this will cause for the ‘Direction’ variable to be set to the ‘Intended Direction’ variable value, “North”.  Once the ‘Direction’ variable is changed, it emits to all players that the specified Pac-man sprite should go to node 16.  Therefore, there is only one condition for when the user can technically instantly change the ‘Direction’ variable and that is when the ‘Intended Direction’ variable is opposite to the ‘Direction’ variable. So, if the Pac-man ‘Direction’ variable is “North” and the ‘Intended Direction’ variable is set to “South”, then the server will immediately set the ‘Direction’ to “South” and emit all the players to the Pac-man sprite new direction. 

This system follows the idea of driving a car down the road with a passenger (the user) in the backseat. When the passenger makes a request for you to “Take next right turn” (the Intended Direction), you continue down the road until the opportunity for you to take the right turn appears.  Additionally, if the passenger suddenly requests for you to “go back” (the Opposite of the current Direction), then you would immediately turn around the car and to go back up the road. 

There are a few critical reason why I chose this type of system over just instructing the Pac-man sprite at every the intersection point. The main reason is that I believe that it is very difficult to send a message to the server to “Make a right turn” and then have that message sent to all the clients in time for the all the clients to accurately make the right turn. I believe that kind of system would make it too difficult for players to enjoy the game. Especially in the case of being pursued by Blinky, the red ghost, players would want to have their Pac-man sprites change direction as fast as possible.