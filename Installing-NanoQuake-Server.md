# Installing NanoQuake Server

**This is a work in progress - should be completed in the next 24hrs**
1. Install a Nano node onto your server - I follow [this guide](https://github.com/nanocurrency/raiblocks/wiki/Build-rai_node-samples#ubuntu-1604-lts-server-ubuntu-1610-debian-8-jessie-debian-9-stretch)
2. Make sure you checkout the latest version rather than master (`git checkout V16.2` for example)
3. Turn on RPC in `RaiBlocks/config.json`
4. Get nanoquake-server [GitHub](https://github.com/jamescoxon/yquake-server) using `git clone https://github.com/jamescoxon/yquake-server`
5. `cd yquake-server`
6. `sudo apt-get install libsdl2-dev libopenal-dev`
7. `make`
8. Copy pak0.pak, pak1.pak and pak2.pak into `release/baseq2/` - these come from original Quake2 game as well as the lastest patch
9. Rename `example-server.cfg` to `server.cfg and copy it to the `baseq2` folder
10. 