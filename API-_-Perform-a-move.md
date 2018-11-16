# Syntax
POST /api/game/move

# Request:
```json
{
	"PlayerId": "bd811fb1-5d94-4761-bc25-680de5bd9cbf",
	"X": 1,
	"Y": 2
}
```

# Response:
```
{
  "board": "0,0,0,0,0,1,0,0,0",
  "gameState": 1,
  "nextPlayer": "bd811fb15d944761bc25680de5bd9cbf",
  "winner": null
}
```