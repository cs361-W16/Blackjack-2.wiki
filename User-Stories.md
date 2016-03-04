**Card:** As a user I want there to be two cards initially dealt to me and one hidden card and one visible card dealt to the dealer so that I can begin to play blackjack.

**Conversation:** Two cards with images will be dealt to the player, along with one card that only displays the card back and one card face-up will be displayed to the dealer. 

**Confirmation:** You should be able to see the cards when the game starts and we will make a test to make sure the users hand and dealers hand has two cards.

***

**Card:** As a player I want to be able to hit so that I can get another card to get closer to 21 so that I can win.

**Conversation:** Visually another card will be displayed on the board for the player and internally the players hand will have another card added to it.

**Confirmation:** You should see another card added to the board and internally the players hand should have another card.

***

**Card:** As a player, I want cards and a deck to be able to play the game.

**Conversation:** There are four suits with 13 possible face values, making 52 (unique) cards minus jokers. Suits are: hearts, spades, clubs, diamonds. Face values go from Ace (one) to 10, along with jack (11), queen (12), king (13).

**Confirmation:** Cards should have a suit and value. Each deck should have 52 cards

***

**Card:** As a player when I am dealt two cards with the same value I want to split them so that i can get two chances to get 21. 

**Conversation:** When split is hit at a valid time the cards will split and create two columns.

**Confirmation:** Visually the cards will move apart and internally the player will then have two hands.

***

**Card:** as a player when I am happy with my current hand I want to hit stay so that dont go over 21.

**Conversation:** When stay is hit the dealers remaining cards will be revealed and then the game will determine who wins

**Confirmation:** The user cannot make hit "hit" or fold or split or double down and the results are displayed. 

***

**Card:** As a player I want to fold when dealt a bad hand so that I dont lose too much money.

**Conversation:** when fold is hit a new hand will be dealt to the user and the dealer.

**Confirmation:** The cards will display the card back.

***

**Card:** As a player I want to double down my bet when I think i have a winning hand so that i can get more money.

**Conversation:** The current bet will be doubled.

**Confirmation:** The money decreases by the current bet. 

***

**Card:** As a user I want to know what move is not not allowed so that I dont keep doing that and waste time.

**Conversation:** A pop up will display saying error and what you did wrong.

**Confirmation:** The game will pause and display a pop up.

***

card: CREATE PLAYER, CREATE DEALER, CREATE HANDS, 