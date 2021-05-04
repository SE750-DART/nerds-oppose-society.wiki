# Lifecycle

## Client emitted:

### `connected`:
Player has connected to Socket.IO. Behaviour depends on game state:
- Informs other players that this player has joined

### `disconnecting`:
Server has begun the process of disconnecting a player. This is used by the server to allocate a new host before the previous host has left.

### `disconnect`:
Player has disconnected from Socket.IO. Behaviour depends on game state:
- In lobby, the player will be deleted from the game, triggering `players:remove` for existing players. If they are the host, a new host will be nominated at `host:new`
- In game, the player will persist in the game allowing them to resume at a later point (however will have missed out on some rounds). If the player is The Man the round will be invalidated 

## Server emitted:

### `host:new`:
A new player has been designated as the host. Contains the following arg:
- `nickname: string`

### `navigate`:
Direct the client to a route. Contains the following arg:
- `state: string`

- `host: string`
- `settings: {maxPlayers: number, roundLimit: number}`

### `players:set`:
Inform the client to set all existing players. Contains the following arg:
- `players: {nickname: string, score: int}`

### `players:add`:
Inform the client of a new player with score of 0. Contains the following arg:
- `nickname: string`

### `players:remove`:
Inform the client that a player has left the lobby. Contains the following arg:
- `player: string`

# Lobby

## Server emitted:

## Client-emitted

### `setting:max-players`:
Inform the server of a new max player setting. Can only be performed by the host. Contains the following arg:
- `maxPlayers: number`

### `setting:round-limit`:
Inform the server of a new round limit setting. Can only be performed by the host. Contains the following arg:
- `roundLimit: number`