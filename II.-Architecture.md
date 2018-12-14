# Architecture

## System

This will be a client-server type of system, where the client will only send smalls bits of information for the server to fully process the game and then sending back the results to be displayed to the client. The platform for this project will be web browsers, but it was made with the intensions of running on the web browser Google Chrome.  For the Multiplayer Pac-man Game, a mouse and the keyboard’s arrow keys are required, but for the other two games, Flappy Bird and Dominoes, it can be played on any touch screen device.

The major inputs for the Pac-man game are the user’s “Intended Directions”; these are set when the user’s selects a direction using the arrow keys on the keyboard. The inputs are then sent to the server and become their respective Pac-man’s “Intended Direction”. A flow of the information is shown in the Figure 4 above. The major outputs are the Ghosts & the players’ Pac-man destination nodes. The destination node is the next set location that the respective sprite on the client side will move towards.  

The user interface will be in the form of a web page and will have a canvas that is continuously updating and redrawing the image. Being a web page, of course it’ll run on separate devices and connect through the server.  However, this was built with the idea of only four clients connecting to the server at once. 

## Technology

To complete this project, it required Amazon Web Services EC2, Node.js, Express.js, Socket.io and Three.js. Amazon Web Service EC2 is a web service that allows me to host programs and make it accessible for players on different devices. Node.js is a server-side language that enables me to set up instructions and functions for the server to do and then send back to the client. Express.js because it is a Node.js framework and it makes working with Node.js easier/simplier. Socket.io for its simplicity and fast communication between server and client. Three.js because of prior familiarity and excellent graphic rendering. 

Bootstrap and threex Dynamic Texture were used to make the project more presentable. Bootstrap enhance the design and look of the HTML webpage, while threex Dynamic Texture allowed the render of editable 2D text to the scenes that would also resize/adjust when the window resized. Then I realized that threex had a couple complications that caused issues for me. The first issue is that Three.js regarding being used as a button, where it would dynamically alter the button click radius depending the size of the screen. In most cases, even thought the button would be completely visible, the click radius would be to small for a person to activate the button. 

### Technology Problems

Problems did occur when working with Three.js and threex Dynamic Texture.

Trying to use Three.js click event function changed the click radius depending on the size of the window. In some cases, if the window was large enough the click radius of the button would completely vanish. A solution appeared while working on a Pong game demo to test out a new server architecture. While settings the pong paddles to incorporate the drag event function, an idea occurred that if the drag-portion of the drag event was removed and replaced with a function, it would result basically be a button. So the dragging event was changed to forced/relocate to the same position to stop the dragging. Then additionally, once the drag started, it would automatically call a function, thus solving the Three.js button problem. 

The second issue was that even though threex was great for dynamic text rendering, it did not follow common text practices and would such create issues.

> **Example:** Cutting off words without dashes\
From this malfunction words wo\
uld sometimes appear like this in-\
stead of cutting off like this.

Luckily a close associate, Alex Dias, was able to look into the threex code and find a solution to the problem. With his changes the presentable text in the "About", "Credits" and the "How to Play" sections were possible. 

## Faceless Game Server

Once the Game has started the server will constantly update the state of the game and broadcast it to active clients. The server takes the available data provided ('Intended Direction', 'Direction', x location and y location) and then uses that to process the state of the game after one step. Clients/players can only make indirect actions to the Game Server, which would only be accounted for under special circumstances. The Clients only have access to their respective Pac-man's 'Intended Direction' variable. The 'Intended Direction' is the direction that you want the Pac-man character to go, but the server will only allow for the Pac-man character to go in this direction when and if it's available. 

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
