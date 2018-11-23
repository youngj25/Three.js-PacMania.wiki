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

Luckily a close associate of mine, Alex Dias, was able to look into the threex code and find a solution to the problem. This allowed me into write a presentable text for the "About", "Credts" and the "How to Play" sections.

## Faceless Game Server

Once the Game has started the server will constantly update the state of the game and broadcast it to active clients. The server takes the available data provided ('Intended Direction', 'Direction', x location and y location) and then uses that to process the state of the game after one step. Clients/players can only make indirect actions to the Game Server, which would only be accounted for under special circumstances. The Clients only have access to their respective Pac-man's 'Intended Direction' variable. The 'Intended Direction' is the direction that you want the Pac-man character to go, but the server will only allow for the Pac-man character to go in this direction when and if it's available. 


