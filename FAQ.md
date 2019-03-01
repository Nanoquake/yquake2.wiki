## I didn't get a payout or didn't get paid the right amount

Are you sure you paid in or did you pay in late? Press 'p' at the start of the game to pay 0.1 Nano into the game account and ensure your player is named as registered on the console.

Your kill counts are tracked during the period you paid in for and are tracked separately from the main in game leaderboard i.e. you could be top of the leaderboard, but if you didn't pay in at the start of the game your kill counts wont all be tracked.

## How do I message in game?

By default hit 't' to broadcast a message

## I think I found a bug, can I check what Known Issues there are?

Worth checking the Trello board - https://trello.com/b/IwJme9Ob/nanoquake . Otherwise please open an Issue on the Nanoquake GitHub.

## Enemies are yellow boxes!

You've forgotten to copy over the players folder from the demo/full game, needs to go in `baseq2`
![](https://cdn.discordapp.com/attachments/493456527093399554/511184579957227521/unknown.png)

Ensure you have installed the players folder correctly in the installation guide.

## I have a missing map

Maps can be found online e.g. http://www.andrewbullock.net/quake2/q2files/tourney/maps/

Put maps into the below directory:
release/base2q/maps

## Framerate is not 60fps

See [https://github.com/yquake2/yquake2/issues/371](https://github.com/yquake2/yquake2/issues/371) how to change if needed. This issue is being looked into.

## What are the game rules?

* To 'buy in' to the game you need to pay in 0.1Nano (current default)
* Once you have paid in
  * Each kill will earn `(game_balance * 0.75) / (number_of_paid_in_players * frag_limit)` this is calculated to ensure that the fund will not run out
  * At the end of the round:
    * 3rd place gets 10% of the pot.
    * 2nd place gets 30% of the pot. 
    * 1st place gets the rest
    * (If there is no 3rd place then 2nd place still gets 30% and 1st place gets the rest).
  * Spectators can pay in additional funds to increase the payouts
* *New* There is a mini faucet built into the main servers now, each player receives 0.01 Nano if they have 3 or more frags.
* The rules of the game are likely to change in the future as the game evolves.

## Where is my seed?

Your seed was displayed in the startup script when you first entered your password. It is encrypted with your password in seedAES.txt file which is stored in `.nanoquake` on Linux/OSX and `AppData/Local/NanoQuake` on Windows.

## What about cheating?

As we build NanoQuake and people get to play the game there is a risk that there will be cheating, we plan to explore anti-cheat software - would be grateful for advice - jump on our discord.

## Can I earn Nano playing Quake?

Sort of, we have added a small faucet which pays out players 0.01 Nano per game if they participate, this is to encourage people to play. The faucet is funded by supporters of the NanoQuake project so may run out at some point. Currently it pays out per player if they score 3 or more frags however these rules may change to avoid people abusing the faucet.

## Where can I get help?

Try the Nano Centre Discord channel - https://discord.gg/cTFWcj3

## What are the game server details

To join the server
1. Go to Multiplayer
1. Join Network Server
1. Go to Address Book and input the IP for the server(s) below. Note: You can not copy and paste this IP, you must manually input.

### JayCoxx UK/Europe NanoQuake
Server IP: 138.68.170.107

### JayCoxx Singapore NanoQuake
Server IP: 206.189.159.103

### Mitch USA NanoQuake
Server IP: 159.65.228.200