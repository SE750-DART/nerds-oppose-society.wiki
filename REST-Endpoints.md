## POST `/create-game`

**Description:** Creates a new game and assigns the User to that game as the host returning their User ID.

**Params:** `None`

**Returns:**
- `**201:** User Id`

## POST `/join-game`

Description: Joins an existing game and assigns the User as a player returning their User ID.

**Params:**
- `Game Code`

**Returns:**
- `**201:** User Id`

## POST `/init-user`

**Description:** Initialises the Users nickname and attribute that determines if they're **The Man™**

**Params:**
- `User Id`
- `Nickname`
- `**The Man™** attribute`

**Returns:**
- `**200**`