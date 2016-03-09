**Card:** As a user I want there to be two cards initially dealt to me and one hidden card and one visible card dealt to the dealer so that I can begin to play blackjack.

**Conversation:** Two cards with images will be dealt to the player, along with one card that only displays the card back and one card face-up will be displayed to the dealer. 

**Confirmation:** You should be able to visually confirm two cards for each player, two face up for the player and one face down, one face up for the dealer.

cam (remove this later)
***

**Card:** As a player I want to be able to hit so that I can get another card to get closer to 21 so that I can win.

**Conversation:** Visually another card will be displayed on the board for the player and internally the player's hand receives the new card.

**Confirmation:** You should be able to visually confirm a new card added to the previous cards, and the player's displayed total should increase correctly.

brandon (remove this later)
***

**Card:** As a player, I want cards and a deck to be able to play the game.

**Conversation:** There are four suits with 13 possible face values, making 52 (unique) cards minus jokers. Suits are: hearts, spades, clubs, diamonds. Face values go from Ace (one) to 10, along with jack (11), queen (12), king (13). These are not the actual values as they are played, but these ones are how we tell the cards apart.

**Confirmation:** Cards should have a suit and value. Each deck should have 52 cards at the start.

jonathan (remove this later)
***

**Card:** As a gambler when I am dealt two cards with the same value I want to be able to split them so that I can potentially gain more money.

**Conversation:** When split is selected at a valid time the cards will split and create two new "hands". The game will continue for each hand separately.

**Confirmation:** Visually the cards will move apart and internally the player will then have two hands.

***

**Card:** As a player when I am happy with my current hand I want to hit stay so that don't go over 21.

**Conversation:** When stay is hit the dealers remaining cards will be revealed and then the game will determine who wins

**Confirmation:** The user cannot make hit "hit" or fold or split or double down and the results are displayed. 

***

**Card:** As a gambling addict I want to double down my bet when I think I have a good hand so that i can get more money.

**Conversation:** The current bet of the hand will be doubled. This will take the bet from the $2 anti to $4 only, since we are not implementing hand-by-hand betting.

**Confirmation:** The player's money decreases by $2, and the pot increases by $2.

***

**Card:** As a user I want to know what move is not not allowed so that I don't keep doing that and waste time.

**Conversation:** A pop up will display the error and what you did wrong.

**Confirmation:** The game will pause and display a pop up on attempting to split cards that cannot be split.

***

**Card:** As a non-blind person, I want to be able to view all of this on the page so I can interact with the game correctly.

**Conversation:** Essentially, the front end. Also including the routes and the design.

**Confirmation:** The game should have a nice looking appearance that is similar to the paper prototypes that also allows one to interact with the backend correctly.