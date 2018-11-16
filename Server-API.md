GET /api/game
[[Retrieve game information|Retrieve game information]]

# Retrieve only the state of the game
GET /api/game/state

Response:
```json
{
  "board": "0,0,0,0,0,0,0,0,0",
  "gameState": 1,
  "nextPlayer": "bd811fb15d944761bc25680de5bd9cbf"
}
```

# Register a new user
POST /api/game/register

Request:
```json
{
	"Name": "alez"
}
```

Response:
```json
"bd811fb1-5d94-4761-bc25-680de5bd9cbf"
```

# Perform a move
POST /api/game/move

Request:
```json
{
	"PlayerId": "bd811fb1-5d94-4761-bc25-680de5bd9cbf",
	"X": 1,
	"Y": 2
}
```

Response:
```
{
  "board": "0,0,0,0,0,1,0,0,0",
  "gameState": 1,
  "nextPlayer": "bd811fb15d944761bc25680de5bd9cbf"
}
```