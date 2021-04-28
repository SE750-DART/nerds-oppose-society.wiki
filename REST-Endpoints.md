## POST `/create-game`

**Description:** Creates a new game and assigns the User to that game as the host returning their User ID.

**Params:** `None`

**Returns:**
- `201: Game Code` - Created
- `500` - Error

## GET `/validate-game`

**Description:** Validates the game code to ensure it exists and has not expired

**Params:**
- `Game Code`

**Returns:**
- `200` - Valid
- `404` - Invalid
- `500` - Error

## POST `/create-user`

Description: Joins an existing game and assigns the User as a player returning their User ID.

**Params:**
- `Nickname`

**Returns:**
- `201: User Id` - Created
- `500` - Error