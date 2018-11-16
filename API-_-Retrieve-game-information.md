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
    "id": "bd811fb1-5d94-4761-bc25-680de5bd9cbf",
    "name": "alez"
  },
  "player2": {
    "id": "477db83f-b43a-4281-8d31-10741e53d887",
    "name": "bogdan"
  },
  "nextPlayer": "bd811fb15d944761bc25680de5bd9cbf"
}
```

A list of values for gameState can be found here: [[GameState|API _ GameState]]