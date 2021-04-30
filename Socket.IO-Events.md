# Lifecycle

### `connected`:

### `disconnect`:
Player has disconnected from Socket.IO. Behaviour depends on game state:
- In lobby, player should be deleted from the game, triggering `lobby:remove-player` for existing players. If they are the host, the next most recent player should be nominated host, triggering .
- In game, player will persist in the game allowing them to resume at a later point (however will have missed out on some rounds). 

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
Inform the client that a player has left the game. Contains the following arg:
- `player: string`

### `lobby:new-host`:
Inform the client that a new host has been elected. Contains the following arg:
- `host: string`

## Client-emitted

### `lobby: