// API routes go here

# Submitting a review
* POST /reviews -- Adding a new review to the game.
* PUT /reviews/:id -- Updating a current review to the game.
* DELETE /reviews/:id -- Deletes an existing review.

# Submitting a GameShelf Collection
* POST /gameshelves -- Creating a GameShelf.
* POST /gameshelves/:id/create -- Adding a game to your GameShelf. 
* PUT /gameshelves/:id/edit -- Updating your collection of games in your GameShelf.
* DELETE /gameshelves/:id/delete -- Deleting games in your GameShelf.
* DELETE /gameshelves/:id -- Deleting your GameShelf collection.