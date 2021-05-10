# Group 16 Meeting Minutes


## **26/04/21**

**Agenda**



*   Review hi-fi figma prototypes designed by Di Kun
*   Design System Architecture

**Prototype Review**

Reviewed prototypes and went through Tait’s comments



    *   Nickname screen
        *   Could add a funny description
        *   Add condition for who goes first
        *   Add game code to top of screen
    *   Lobby screen
        *   Players list can dynamically change height as more players join
            *   Game settings shouldn’t be underneath list in this case, since you don’t want input fields to move around, and it could be completely hidden with enough players
    *   “Card Tzar” screen
        *   “Punchline” refers to a single ‘card’, so reword “3/4 punchlines chosen” since there can be setups with two punchlines
        *   Opening dropdown scoreboard covers the elements below
    *   Card Tzar equivalent:
        *   The Man
        *   Chess Captain
            *   Metaphor of chess pieces or computer icons
*   Punchline Screen
    *   Redesign the method of confirming punchlines
        *   Could overlay confirm and cancel buttons over punchline text, but then can’t reread text and could accidentally tap confirm when tapping text
        *   Could do confirmation popup that shows text and buttons, but then difficulties with selecting multiple punchlines
        *   Could do confirmation button fixed at bottom of screen, where user changes selection as many times as they want before tapping button. Works for multiple punchlines since can tap first and second punchlines then confirm
            *   Also has consistency with start game and can be used when Card Tzar picks the winning punchline
        *   Move icon for new card to top-left corner to differentiate it from icon to denote selection

**Architecture Ideas**

Tait discussed his ideas for architecture



    *   Frontend
        *   React
        *   socket.io - client
        *   Setup
            *   Could be done w/ Express & MongoDB

<table>
  <tr>
   <td>
<strong>Setup Flow</strong>
   </td>
   <td>Send to Server
   </td>
   <td>Server Action
   </td>
   <td>Return from Server
   </td>
   <td>Next Screen
   </td>
  </tr>
  <tr>
   <td>Create Game
   </td>
   <td>None
   </td>
   <td>Create game, make user, add user as host
   </td>
   <td>Game code, user id - store in localStorage
   </td>
   <td>Create User
   </td>
  </tr>
  <tr>
   <td>Join Game
   </td>
   <td>Game Code
   </td>
   <td>Validate game code is for active game, make user, add user as player
   </td>
   <td>User id - store in localStorage
   </td>
   <td>Create User
   </td>
  </tr>
  <tr>
   <td>Create User
   </td>
   <td>Nickname, user id, host token (opt.)
   </td>
   <td>Set nickname for user id
   </td>
   <td>204
   </td>
   <td>Socket.io Connect
   </td>
  </tr>
</table>




    *   Game Flow
        *   Connect to socket.io (send user id) → Go to lobby once connected
            *   Validate user id
            *   Pull game state from MongoDB, return state relevant to user (player gets further updates through socket.io connection)
        *   Make rooms based on game codes
        *   User makes actions → socket.io updates MongoDB so users can regain state if they crash → socket.io broadcasts through rooms (managed through Redis) to update other players about state change
*   Node Server
    *   Can make rooms in socket.io based on game codes
        *   Lets us broadcast to all the people in that room (all players in game), with option to exclude person who sent the message (to update all the other players)
        *   Update score in MongoDB at the end of each round
    *   Start timer when host starts game in lobby
        *   Can’t use setTimeout in socket.io since server could crash and cause infinite round
        *   Redis has keyspace notifications
            *   Redis has persistence - writes logs so it can get back to current state if it crashes
            *   Can subscribe to notifications, Redis will publish key changes
                *   One of the key changes can be expire
                *   BUT won’t work when we scale socket.io
                    *   Every 10s, samples random 20 keys that have expired - use case is likely for longer expiration times e.g. 24hrs
                    *   Could poll Redis every second or so to manually activate expiration - BUT would have to use something like setTimeout
        *   Actual solution v2 final final
            *   Queue
                *   distributed using Redis to communicate between different instances processing this queue (queue is kept in redis, then changes are pushed to server)
                *   Bull - lots of features we don’t need
                *   BeeQueue - succinct, delay which is what we need
                *   At start of round, round job is added to queue
                    *   job has 60s delay on it - worker won’t pick it up until delay is done
                    *   after 60s, worker picks it up eventually (not guaranteed to be immediate) and runs function to end round
                        *   Broadcast round end
                        *   Broadcast picked cards to everyone
                        *   Round transition (could be done at leaderboard timeout)
                *   Frontend timer won’t be exact
                    *   Server could send when it starts and when it ends, but there can be delay in messaging to clients
                    *   Or server could send timestamp of when it started or when it will finish, but could mess up if clients mess with their system time
                    *   Can hang at 0 for a little bit if the time doesn’t get picked up straight away
*   Data Store
    *   Game
        *   Users
            *   Cards
            *   Score
        *   Free Cards
        *   Round
            *   Judge
            *   Setup
            *   Punchlines
        *   Leaderboard (could be stored as score within each user)
        *   Shuffling
            *   Shuffle cards at the start of game
            *   At end of round, could shuffle submitted cards back into deck, but then could have a submitted card come back into play straight away
            *   Or could add those submitted cards to a separate discard pile, then shuffle that pile back in after reaching a certain size - more consistent with real life game and spreads out cards from the same round
    *   Redis stores data that would otherwise be stored in Socket.io instance
        *   allows us to spin up multiple socket.io instances and let players connect to any instance
        *   Redis has scalable pub/sub

**General Notes**



*   Can discuss adding settings in lobby for timer length
*   Tait helped Alex and Rawiri with setting up gpg commit signing
*   Di Kun continued developing the hifi figma prototypes
*   We started creating and assigning Github issues to track work

## **21/04/21**

Discussed lo-fi prototypes:

**Lobby**

Add tooltips to host’s game settings

Should have end game button during play

	- majority vote

	- tooltip for round limit should say that end game button is there

Add “No Limit” options to game settings

When game starts all players become equal - no more host

Have label next to host name in Player List “(Host)”

Could display settings to non-hosts but not let them change the settings

**Game**

If no round limit, can get rid of “of 69”

Rename Card Czar since completely removed card metaphor - e.g. to Judge

Swiping view where cards only get revealed one at a time, but stay revealed

	- can then show currently viewed card to other players - similar view but can’t scroll

	- Can have “Next” button as well - disappears when judge scrolled through everything

	- Have Setup pinned at top during scrolling

Would be nice to have drag and drop so players can rearrange their cards

Have some way to show which card is new (icon in corner etc) - gets added when next round starts i.e. when next setup is revealed

Have exit game button in scoreboard dropdown

Blank card is typed on the card itself, and confirm button pops up

Black blank card could be another screen between rounds where judge types question - players get told that judge is making card

**Podium**

Return to lobby button - top scorer or first person becomes host

**Connections**

Some way to connect player with new ClientSocketConnection halfway through game e.g. from refreshing page - if person rejoins during round then they keep playing

Could allow new players to join partway through session

Kill session if no activity for a certain number of hours

Considering using Redis and Socket.io

- Redis has pub/sub support, so players can just sub to session and get notified of every activity
