## POST `/game/create`

**Description:** Creates a new game and returns its `Game Code`.

**Params:** `None`

**Returns:**
- `201: Game Code` - Created
- `500` - Server Error

## GET `/game/validate`

**Description:** Validates the game code to ensure it exists and has not expired

**Params:**
- `gameCode`

**Syntax:** `GET /game/validate?gameCode=<game code>`

**Returns:**
- `204` - Valid
- `404` - Invalid
- `500` - Server Error

## POST `/player/create`

Description: Creates a player for an existing `Game Code` and returns their `Player ID`.

**Params:**
- `gameCode`
- `nickname`

**Syntax:** `POST /player/create?gameCode=<game code>&nickname=<player nickname>`

**Returns:**
- `201: Player Id` - Created
- `400` - User Error - Invalid Game Code or Nickname
- `500` - Server Error