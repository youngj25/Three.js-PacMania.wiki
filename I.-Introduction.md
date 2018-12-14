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

This may all seem to be relatively simple but there is much precise details and strategies occurring behind the scenes. The main thing to be understood is that the server on Amazon Web Service EC2 runs and manages the game. Only bare minimum work is performed on the client side, which allows for the client to display the results faster and give an appearance of synchronous gameplay among all clients. The client sends their intended action using the arrow keys and then emit the event to the server.

Now on both the client side and the server side, there exists an array of nodes (set points and locations). For Game Level 1 there are 116 nodes, a map of their location can be seen in figure below.

<p align="center">
<img align-text="center" src="https://github.com/youngj25/Three.js-PacMania/blob/master/Images/Github%20Wiki/nodes.png?raw=true">
</p>

On the server side, every Pac-man sprite has an ‘Intended Direction’ and a ‘Direction’ variable. The ‘Direction’ variable is preset depending on the player but using player 1 as an example the ‘Direction’ variable would be set to “North”. When a Pac-man sprite’s ‘Direction’ variable is set to “North” it will look at what node is north/above its current node/location and then aim for that node.

As an example, if the Pac-man sprite was at node 28 and the ‘Direction’ variable is set to “North”, it will go to the node “North” of node 28, which is node 11. If there isn’t a “North” node above the current node, then a value of -1 will be returned and the Pac-man sprite will remain at its current location until the “Direction” has changed. So if we continue with the previous example, from node 11, the Pac-man sprite will attempt to continue “North” but since there is no “North” node available, then it will just stay at node 11 until it receives new instructions.

When the server receives the directions events from a player, it uses that information to set the ‘Intended Direction’ to either “North”, “East”, “South” or “West.” The server continuously updating the game state will check for an opportunity for the player’s Pac-man to act upon the ‘Intended Direction.’ If an opportunity arises then the player’s Pac-man Direction will change to the ‘Intended Direction’ value and will continue in that direction until further instructions. However, if no opportunity arises then the Pac-man will continue in its current direction until it is unable to move forward anymore, in which it will come to a complete stop. 

The only time the server will immediately act upon the ‘Intended Direction’, is when the ‘Intended Direction’ is the opposite direction of the current ‘Direction.’ To sum it up, ‘North’ and ‘South’ are opposites and ‘East’ and ‘West’ are opposites. If the player’s current Direction is ‘North’ and the player’s Intended Direction is set to ‘South’, then the server will immediately change the player’s Direction to ‘North’ and move the Pac-man that direction.

Every time the game state is updated, the new location of all the players, ghosts, pellets and fruits will be broadcast to all the players. The client side will receive broadcast and update the scene accordingly. 

This system follows the idea of driving a car down the road with a passenger (the user) in the backseat. When the passenger makes a request for you to “Take next right turn” (the Intended Direction), you continue down the road until the opportunity for you to take the right turn appears. Additionally, if the passenger suddenly requests for you to “go back” (the Opposite of the current Direction), then you would immediately turn around the car and to go back up the road. Of courses go back on a road may cause you into other cars (ghosts), so be mindful of your surroundings.

There are a few critical reasons why I chose this type of system over constantly checking in with every player to find their ‘Intended Direction’. The goal for the game server was to have it as self-reliant as possible with only slight influences from the players. The game server should never wait for players to instructions but simply continue updating the game state. This keep the game running at a constant fast speed regardless of the players internet connection. As a result, players with slower devices and weaker internet connection will be at a disadvantage. 