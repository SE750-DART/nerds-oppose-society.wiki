# Lifecycle

### `connected`:
Player has connected to Socket.IO. Behaviour depends on game state:
- In lobby, the player will join the game, nominated host if they are first to join.
- In game, the player will join the game

### `disconnect`:
Player has disconnected from Socket.IO. Behaviour depends on game state:
- In lobby, the player will be deleted from the game, triggering `lobby:remove-player` for existing players. If they are the host, the next most historic player will be nominated host.
- In game, the player will persist in the game allowing them to resume at a later point (however will have missed out on some rounds). If the player is The Man the round will be invalidated 

# Lobby

## Server emitted:

### `navigate:lobby`:
Direct the client to route to the lobby. Contains the following args:
- `players: string[]`
- `host: string`
- `settings: {scoreToWin: number, roundLimit: number, blankCards: boolean}`

### `lobby:new-player`:
Inform the client of a new player. Contains the following arg:
- `player: string`

### `lobby:remove-player`:
Inform the client that a player has left the game. If the player was the host a new host is specified. Contains the following arg:
- `player: string`
- `new-host?: string`

## Client-emitted

### `lobby: