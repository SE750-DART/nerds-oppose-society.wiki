## POST `/create-game`

**Description:** Creates a new game and returns its `Game Code`.

**Params:** `None`

**Returns:**
- `201: Game Code` - Created
- `500` - Error

## GET `/validate-game`

**Description:** Validates the game code to ensure it exists and has not expired

**Params:**
- `Game Code`

**Returns:**
- `204` - Valid
- `404` - Invalid
- `500` - Error

## POST `/create-player`

Description: Creates a player for an existing `Game Code` and returns their `Player ID`.

**Params:**
- `Game Code`
- `Nickname`

**Returns:**
- `201: Player Id` - Created
- `500` - Error