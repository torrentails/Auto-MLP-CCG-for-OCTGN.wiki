# Framework:Actions.py

Actions.py is a file containing the linked python actions and some events from definition.xml and are separated into categories based on the calling group.

## Table actions

### `cancelPlayingCard(group, x = 0, y = 0)`

This action is called when the user presses the Esc key on their keyboard and is used to cancel playing a card.

### `activate(card, x = 0, y = 0)`

The primary action of the game, called by pressing the Space bar. The function will first check if a card being played is awaiting selection and, if so, will play the card to home; else function checks for priority and checks for and activates the card's effect.

### `onClickCard(card, x = 0, y = 0)`

Called when a card is clicked once. It will check if an action or a card being played is awaiting selection and, if so, will select the card/play the card being played to the clicked card's location. If not, then event.preClickCard and event.clickCard are fired.

### `onDoubleClick(card, x = 0, y = 0)`

Called when a card is clicked once. It will check if an action or a card being played is awaiting selection and, if so, will select the card/play the card being played to the clicked card's location. If not, then event.preClickCard and event.clickCard are fired. Finally, if it is not cancelled by event.preClickCard, the function will make a call to `activate`.

### `onMoveCard(player, card, fromGroup, toGroup, oldZ, z, oldX, oldY, x, y, manualMove, highlight, markers=None)`

Not called by a user input but by the OnMoveCard event when a user manually moves a card. The function will warn all players if the movement was between groups. Assuming the movement was on the table, it check to see if it was moved to a different zone; if not, then the zone it is in is rearranged, otherwise it performes validation to see if the movement is allowed and removes the appropriate AT while notifying all players of the move.

### `declareResponse(group, x = 0, y = 0)`

Called by pressing CTRL+SPACE, this will eventually freeze the game state to allow the calling player to take action; for now it only notifies all players.

### `surrender(group, x=0, y=0)`

Called by pressing CTRL+SHIFT+S; it will put up a dialogue box, confirming that the player wishes to surrender. If the press 'yes' it will end the game in  their opponents victory and clean up the board.

## Hand Actions

### `tryPlayCard(card, x = 0, y = 0)`

Called by pressing space on or double clicking a card in hand; this will run through various validations before finally enabling the player to play the card.  
**NOTE:** Eventually double clicking a card will prioritize activating the effect of a card in hand before trying to play it, such as if a card can discard itself to activate an effect or something similar. Players should be encouraged to press Space bar to play cards.

### `playCard(loc=location.home)`

Called to actually play the card; for events this means straight away, for other card types, it is called when the selection of location has been made.

### `playCardCleanup(card=None, cost=None, loc=location.home, played=True, message='')`

Called when a card is finished playing. This can be delayed by card scripting if necessary, as is often the case with events that need to target another card.

## Deck Actions

### `payToDraw(group, x=0, y=0)`

Called by pressing CTRL+D or by double clicking the deck. This will check for and deduct an action token to draw a card.