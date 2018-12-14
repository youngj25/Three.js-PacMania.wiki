# Architecture

## System

This will be a client-server type of system, where the client(s) sends smalls bits of information to the server (the ‘Intended Direction’) to the server. The server then processes that information and will broadcast the processed data back out to the client(s). The platform for this project will be web browsers, but it was made with the intentions of running on specifically ‘Google Chrome’ browser.
 
There are 5 controls options for the game as well. On the keyboard you can use the arrow keys, the number pad or even the keys ‘w’, ‘a’, ‘s’ and ‘d’. For players that have might have difficulties operating with keyboards, an xBox controller can also be used as an alternative control. Additional to the keyboard controls and the xBox controller, a player on a mobile device can use the touch screen button to operate their Pac-man sprites. The following pictures displays the touchscreen buttons.  

<p align="center">
<img align-text="center" src="https://github.com/youngj25/Three.js-PacMania/blob/master/Images/Controls4.png?raw=true">
</p>

The major inputs for the Pac-man game are the player’s “Intended Directions”; these are set when the player selects a direction using one of the control options. The inputs are then sent to the server and become their respective Pac-man’s “Intended Direction”. The major outputs are the game state data which includes information on all the Ghosts, Pac-men, Pellets and fruits.

The user interface will be in the form of a web page and will have a canvas that is continuously updating and redrawn with an image of the updated game state. Being a web page, of course it’ll run on separate devices and connect through the server. However, this was built with the idea of with up to four clients connecting to the server at once.


## Technology

To complete this project, it required Amazon Web Services EC2, Node.js, Express.js, Socket.io and Three.js. Amazon Web Service EC2 is a web service that allows me to host programs and make it accessible for players on different devices. Node.js is a server-side language that enables me to set up instructions and functions for the server to do and then send back to the client. Express.js because it is a Node.js framework and it makes working with Node.js easier/simpler. Socket.io for its simplicity and fast communication between server and client. Three.js because of prior familiarity and excellent graphic rendering.

Bootstrap and threex Dynamic Texture were used to make the project more presentable. Bootstrap enhances the design and look of the HTML webpage, while threex Dynamic Texture allowed the render of editable 2D text to the scenes that would also resize/adjust when the window resized. Then I realized that threex had a couple complications that caused issues for me. The first issue is that Three.js regarding being used as a button, where it would dynamically alter the button click radius depending the size of the screen. In most cases, even though the button would be completely visible, the click radius would be too small for a person to activate the button.

### Technology Problems

Problems did occur when working with Three.js and threex Dynamic Texture. Starting with Three.js, there are several note worthy problems that I came across while working with this framework for the client side. 

#### Button

In Three.js the button function is unreliable and depends on the size of the window. If the width of the window is to wide, then the click radius (the area to activate the button function) because very narrow and almost impossible to activate. The first attempt to solve this issue was to attempt using HTML text and clickOn function as a substitute to the buttons. This was a good attempt because the buttons worked but the HTML text wouldn’t stay in line with the canvas if the screen was resized. My second attempt was discovered accidently while experimenting with the drag events in Three.js.  The even works perfectly and gives complete control to the developer by providing three states of a drag event. ‘Drag Start’, ‘Dragging’ and ‘Drag End’. By making the object being dragged have a button function in the ‘Drag Start’ function and then forcing the object back to its original location in the ‘Dragging’ state. This fully fixed all the buttons issues completely as well as allowed anything to become a button. I was able to load images and make them buttons or even make meshes from three.js into buttons, as an example the ‘Touch Screen Button’.


#### Text

So, rendering text in Three.js is for some reason very complicated and difficult to display in the scene. Again, the first attempted to solve this by using HTML text but a problem occurred, especially for sections with a lot of text (the About Section), that the HTML text would often overflow the canvas and look strange. Another attempt pre-making the text as images and then loading the images. However, this caused problem regarding constant spell check updates and such which lead to a long tedious process of changing the text. Finally, after some research I came upon threex Dynamic Texture which adds the functionality of text to three.js. This was great except that it didn’t follow common text practices and would create issues. 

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
