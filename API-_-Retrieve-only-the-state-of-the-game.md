# Syntax
GET /api/game/state

# Response:
```json
{
  "board": "0,0,0,0,0,0,0,0,0",
  "gameState": 1,
  "nextPlayer": "bd811fb15d944761bc25680de5bd9cbf"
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