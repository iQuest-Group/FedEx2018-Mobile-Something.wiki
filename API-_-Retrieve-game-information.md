# Description
Provide full information about the game.

# Syntax
GET /api/game

# Response:
```json
{
  "board": "0,0,0,0,0,0,0,0,0",
  "gameState": 1,
  "player1": {
    "id": "0ab739f4-fdbf-4f87-b110-eeddfff0f36f",
    "name": "alez"
  },
  "player2": {
    "id": "aa2549ab-a8a3-4c3f-b15c-7146d1a90288",
    "name": "bogdan"
  },
  "nextPlayer": "0ab739f4-fdbf-4f87-b110-eeddfff0f36f",
  "winner": null
}
```

## board
A list of 9 values representing the state of the cells.
Each item can have one of the following values:
- 0 = empty
- 1 = X
- 2 = O

## gameState
A list of values for gameState can be found here: [[GameState|API _ GameState]]