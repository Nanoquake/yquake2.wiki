For the last 2 weeks we've been working on adding Nano to Quake2 - with a new version of the game client in place we are now keen to find some testers to help refine the installation process

## Why Quake2?

Couple of reasons - its free to download, you can play multiplayer just with the demo content files, its open source with an up to date client (yquake2) and also is quite well documented, it runs on Windows, Linux and OS X and doesn't require too much power.

## How Does Nano Fit In?

The server which hosts the game has its own Nano account and each player pays into this account (currently set to 0.1Nano buy in). For each kill you gain a reward of Nano and the winner takes the rest of the pot. The quake2 server therefore tracks this server account as well as does the payouts (it uses the dPoW system to provide the necessary PoW to make these payouts near instant). The quake2 client has its own python based light wallet, it generates a seed and an account which you top up with funds (say 0.5Nano), you can then use in game console commands to pay your buy in fee (pay_nano) and check your balance (nano_balance) - communication between the game and the wallet is via sockets (the wallet has a socket server). You don't need to pay to play in the games however you only get a payout if you've paid in.

## Why Nano?

Nano is easy to use as its feeless and fast, ideal for in game payouts, also its surprisingly easy to integrate into a system. Also its awesome seeing your payouts as the kills go through as well as being able to check your nano balance in game.

## How have you done it?

We've gone into the Quake2 source code and inserted variables and commands to manage the nano_address details as well as a socket client using the inbuilt socket library which can then communicate with an adjacent python script - this allows the nano hashing etc to be written in python. Its not particularly clean but it works well and gets the job done. An earlier version of the client integrated QR codes by hijacking the scoreboard but we've dropped this in favour of the light wallet.

## What still needs to be done?

While the client and server are in a working position we still need to improve the installation process, ideally compile some binaries and then test the system like crazy. I would then be keen to do a proper launch with multiple servers and an invitation for everyone to come and play.

## How can I help?

Just get involved, we need to test as much as we can, also if anyone is good at building windows binaries (with python integrated) then please get in touch on the Nano Center.
