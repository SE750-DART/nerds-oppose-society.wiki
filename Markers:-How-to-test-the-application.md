In the main README.md we have given instructions on how to start the system.

However, this will not necessarily be the most useful if you cannot test that it works with multiple players.

After starting both the frontend and the backend, you will need to access localhost:3000 from three separate browser instances (so e.g. Chrome, Chrome incognito, and another browser) in order to satisfy the minimum player count requirement to actually start the game.

This requirement is because we are using local storage, which for Chrome, means that there will be one set of local storage for the entire normal session, and another for the entire incognito session. Having three seperate Chrome incognito tabs/windows is not sufficient as they share local storage.

We think that Safari doesn't have the same session data sharing but are not entirely sure.