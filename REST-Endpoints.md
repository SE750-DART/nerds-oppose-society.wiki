## POST `/create-game`

Description: Creates a new game and assigns the User to that game as the host returning their User ID.

Params: `None`

Returns:
- `User Id`

## POST `/join-game`

Description: Joins an existing game and assigns the User as a player returning their User ID.

Params:
- `Game Code`

Returns:
- `User Id`