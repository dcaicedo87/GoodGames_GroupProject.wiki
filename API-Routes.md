// API routes go here

# Submitting a review
* POST /games/:id/review -- Adding a new review to the game.
* PUT /games/:id/review -- Updating a current review to the game.
* DELETE /games/:id/review -- Deletes an existing review.

# Submitting a collection for GameShelf
* POST /users/:userId/gameShelf/ -- Adding a collection of games to GameShelf.
* PUT /users/:userId/gameShelf/:GameShelfId -- Updating your collection of games to GameShelf.
* DELETE /users/:userId/gameShelf/:gameShelfId -- Deleting your collecion of games in Gameshelf.