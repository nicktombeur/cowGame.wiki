# Cow patty user interactions

###User Epic 1: The player plays a game

######Story 1: Player receives invitation to play
The player receives an invitation to play containing a url and a unique participation code (Qr)

######Story 2: Player chooses a grid section
The player navigates his browser on any device to the cow patty game. A grid is shown to the player. The player is able to click a section of the grid of his choice.

######Story 3:Player participates
The player clicks a section of the grid.

He is presented with a form.

Player has to provide: firstName,Lastname,email,participation code,education,job interest,How he knows CGI

Player clicks submit

The system stores the information.

Player is presented with an updated grid visualizing his choice (as well as the choices of other players)

###User Epic 2: The admin controls the game 
######Story 1: Admin creates participation codes
The admin navigates to the admin page and generates a new set of participation codes for an upcoming game. 

The codes are linked to a game id. The system creates a game.

The admin is presented with an overview of the game/codes he created.

The admin can print/save the codes.

######Story 2: Admin starts a game
The admin navigates to the admin page and starts the game with the Id of his choice.

The system enables the game so that it can be played

######Story 3: Admin determines the winner
The admin navigates to the admin page and selects the game he wants to end. He clicks the choose winner button.
The system randomly chooses a grid section (only chooses between selected grid sections) and stores the winning information inside the game.
The admin is presented with the information of winning player.
The system disables the game so no more grids sections can be chosen.

######Story 4: Consult participating players
The admin navigates to the admin page and is able to see all players that have participated.
Filters can be applied: Game, Date played, firstname, lastname, interest etc... 
