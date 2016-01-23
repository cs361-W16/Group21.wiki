**Card 1:** As a user, I would like a shuffled deck, so each game is different that I play.

Conversation: The deck should be shuffled every time the deck is initialized.  

Confirmation:

**Card 2:** As a user, I would like 4 cards to be to dealt, so I can make decision that will help me win the game.

Conversation: The deal button would take the first four cards off the deck and place them into the respective columns.

Confirmation:

**Card 3:** As a user, I would like a reset button, so I can start a new game.

Conversation: The reset button should remove all cards form the columns and deck, the re initialize a shuffled deck.

Confirmation: **(Connor Sedwick)** I created a test that checks the top card of an initialized deck and compares it to see if it's values match the string "AD". I then shuffled the deck and dealt a card out to a variable to compare with the top card of the unshuffled deck. 

**Card 4:** As a user, I would like the value of cards to be show in columns, so I can make decision while playing the game.

Conversation: Cards should hold the suit and value of the card to help determine that cards value. 

Confirmation: **(Nathan Healea)** I created a Card Class that holds the suit and value for a given card. This also has a function that allows a user to get suit and value concatenated as a string.

**Card 5:** As a user, I would like to be able to move cards form one column to another, so I can make moves that will help me win the game. 

Conversation: The move button should have to and from location, then the button card of each of those columns should switch.

Confirmation:

**Card 6:** As a user, I would like to be able to remove cards from a given column, so I can eliminate cards towards 
winning the game. 

Conservation: The remove button should be tied to each column, and when pressed it should remove the last (bottom) card form the column.

Confirmation:

**Card 7:** As a user, I would if the screen did not flicker/ or reload when I presses a button, so I don’t have interruptions when I’m playing. 

Conservation: Information should be passed to and from the controller to view using ajax to eliminate the screen flicker and page reload.

Confirmation: **(Nathan Healea)** I have created Jquery Ajax call that talk to various controller method and sends the game state back and fourth. 


**Card 9:**  As a user, I would like to have a deck so I can have 52 cards to play with.

Conversation: A deck need to be constructed every time a new game is started. This deck should contain 52 cards with the values of {A, 2, 3, 4, 5, 6, 7, 8, 9, T, J, Q, K} and suits of {S, C, D, H}

Confirmation: **(Nathan Healea)** I Created an array of of card objects. Then for each suit I add a vale you to it and place that into a card. Once a card has a suit and value it is added into the deck.
