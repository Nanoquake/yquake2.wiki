# Installing NanoQuake Server

**This is a work in progress - should be completed in the next 24hrs**
1. Install a Nano node onto your server - I follow [this guide](https://github.com/nanocurrency/raiblocks/wiki/Build-rai_node-samples#ubuntu-1604-lts-server-ubuntu-1610-debian-8-jessie-debian-9-stretch)
2. Make sure you checkout the latest version rather than master (`git checkout V16.2` for example)
3. Turn on RPC in `RaiBlocks/config.json`
4. Get nanoquake-server [GitHub](https://github.com/jamescoxon/yquake-server) using `git clone https://github.com/jamescoxon/yquake-server`
5. `cd yquake-server`
6. `sudo apt-get install libsdl2-dev libopenal-dev redis-server`
7. `make`
8. Copy pak0.pak, pak1.pak and pak2.pak into `release/baseq2/` - these come from original Quake2 game as well as the lastest patch
9. Rename `example-server.cfg` to `server.cfg and copy it to the `baseq2` folder
10. Create a new wallet in the rai_node: `./rai_node --wallet_create`
11. Create a new account: `curl -d '{ "action" : "account_create", "wallet" : "<Your Wallet ID" }' 127.0.0.1:7076`
12. Create a file `settings.py` with these settings, for example:
```
source_account = 'xrb_1mpidkwt5o9qr8g1putg7ipzcax117d1g5k19o6ddrxz1k9udcmmo6kh66mb'
wallet = 'EE0323E4E7B19EFF419469CD56D0713A241BF1A5060C51A34D4EEA78E03A0035'
rai_node_address = 'http://%s:%s' % ("127.0.0.1", "7076")

```
13. Update `release/baseq2/server.cfg` with your new account
14. `pip3 install tornado redis rq`
14. I use 3 screens:
  * `screen -S worker` and in the yquake-server directory run `rq worker`
  * `screen -S socket` run `python3 socket_tornado.py --dpow <Your dPoW key>`
  * `screen -S quake run `sh run.sh` 


Setting up redis https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-redis-on-ubuntu-18-04

https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-18-04