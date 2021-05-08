# Lifecycle

## Client emitted

#### `connected`:
Player has connected to Socket.IO. Behaviour depends on game state:
- Informs other players that this player has joined

> Note: In order to connect, the client must provide `auth` to Socket.IO. This is detailed in the [Socket.IO docs](https://socket.io/docs/v4/client-initialization/#auth). The the following keys are required:
- `gameCode`
- `playerId`
- `token`

#### `disconnecting`:
Server has begun the process of disconnecting a player. This is used by the server to allocate a new host before the previous host has left.

#### `disconnect`:
Player has disconnected from Socket.IO. Behaviour depends on game state:
- In lobby, the player will be deleted from the game, triggering `players:remove` for existing players. If they are the host, a new host will be nominated at `host:new`
- In game, the player will persist in the game allowing them to resume at a later point (however will have missed out on some rounds). If the player is The Man the round will be invalidated 

## Server emitted

#### `navigate`:
Direct the client to a route. Contains the following arg:
- `state: State (LOBBY, ROUND, etc.)`

#### `host`:
Informs the client a new host has been nominated. Contains the following arg:
- `nickname: string`

#### `players:initial`:
Inform the client to intialise all existing players. Contains the following arg:
- `players: {nickname: string, score: int}`

#### `players:add`:
Inform the client of a new player with score of 0. Contains the following arg:
- `nickname: string`

#### `players:remove`:
Inform the client that a player has left the lobby. Contains the following arg:
- `player: string`

#### `punchlines:add`:
Inform the client of what punchlines to add for a client. Contains the following arg:
- `punchlines: string[]`

# Lobby

## Client emitted

#### `start`:
Starts the game with the host being *The Man* for the first round. No args.

#### `settings:update`:
Inform the server of a new setting. Can only be performed by the host. Contains the following arg:
- `setting: SettingType (MAX_PLAYER, ROUND_LIMIT)`
- `value: number`

## Server emitted

#### `settings:intitial`:
Inform the client to initialise all existing settings. Contains the following arg:
- `settings: {maxPlayers: number, roundLimit: number}`

#### `settings:update`:
Inform the client to update an existing setting. Contains the following args:
- `setting: SettingType (MAX_PLAYER, ROUND_LIMIT)`
- `value: number`

# Round

## Client emitted

#### `round:host-begin`:
Inform the server that the host has begun the round. Contains no args.

#### `round:player-choose`:
Inform the server of the punchlines the player has chosen. Contains the following arg:
- `punchline: string[]`

#### `round:host-view`:
Inform the server of the players punchlines the host is currently viewing. Contains the following arg:
- `index: number`

#### `round:host-choose`:
Inform the server of the players punchlines the host has chosen as the winner. Contains the following arg:
- `punchlines: string[]`

#### `round:host-next`:
Inform the server that the host is ready to proceed to the next round. Contains no args.

## Server emitted

#### `round:number`
Inform the client of the current round number. Contains the following arg:
- `roundNumber: number`

#### `round:setup`
Inform the client fo the current setup. Contains the following arg:
- `setup: { setup: string, type: PICK_ONE | PICK_TWO | DRAW_TWO_PICK_THREE }`

#### `round:increment-players-chosen`
Inform the client that another player has chosen their punchline(s) for the current round. Contains no args.

#### `round:chosen-punchlines`
Inform the client of punchlines chosen by all players in the current round. Contains the following arg:
- `punchlines: string[][]`

#### `round:host-view`
Inform the client of the index of all players punchline the host is currently viewing. Contains the following arg:
- `index: number`

#### `round:winner`
Inform all clients of the winner of the current round. Contains the following args:
- `winningPlayerId: string`
- `winningPunchlines: []`