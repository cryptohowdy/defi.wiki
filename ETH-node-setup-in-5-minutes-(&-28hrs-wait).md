## Introduction

What follows is a TLDR for setting up an ETH node. It assumes you have a basic knowledge of Linux, and is debian/ubuntu-biased with commands.

An ETH node is comprised of geth and lighthouse. So, we install, configure, and start both.


## Build Server

You need a node with at least 2TB data. The disk needs to be NVMe, as standard HDD/SDD is too slow to keep up with geth process' disk usage.

[Latitude.sh](https://www.latitude.sh/r/F2731D3E) has proven to be an excellent choice, and the s2.small.x86 is the cheapest option @ ~$173/month.

Use https://www.latitude.sh/r/F2731D3E to get $200 in free credits - Enough to run a node for one month.

## Login To Server And Prep
* Connect as you would via ssh
* `sudo apt-get update && sudo apt-get dist-upgrade`


## Geth And Lighthouse Quick Setup

```
# Install geth
sudo add-apt-repository -y ppa:ethereum/ethereum
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install -y ethereum

# Create systemd config file for geth
echo "[Unit]

Description=Geth Full Node
After=network-online.target
Wants=network-online.target

[Service]

WorkingDirectory=/home/ubuntu
User=ubuntu
ExecStart=/usr/bin/geth --http --http.addr "0.0.0.0" --http.port "8545" --http.corsdomain "*" --http.api personal,eth,net,web3,debug,txpool,admin --authrpc.jwtsecret /tmp/jwtsecret --ws --ws.port 8546 --ws.api eth,net,web3,txpool,debug --ws.origins="*" --metrics --maxpeer
s 150
Restart=always
RestartSec=5s

[Install]
WantedBy=multi-user.target" | sudo tee /lib/systemd/system/geth.service

# Start geth
sudo systemctl enable geth
sudo systemctl start geth

# Install lighthouse
# Check https://github.com/sigp/lighthouse/tags to find the most recent release (e.g. v5.1.3)
VER=5.1.3
wget https://github.com/sigp/lighthouse/releases/download/v$VER/lighthouse-v$VER-x86_64-unknown-linux-gnu.tar.gz
tar zxvf lighthouse-v$VER-x86_64-unknown-linux-gnu.tar.gz
sudo mv lighthouse /usr/local/bin/

# Create systemd config file for lighthouse
echo "[Unit]

Description=Lighthouse consensus client
After=network-online.target
Wants=network-online.target

[Service]

WorkingDirectory=/home/ubuntu
User=ubuntu
ExecStart=/usr/local/bin/lighthouse bn --network mainnet --execution-endpoint http://localhost:8551 --execution-jwt /tmp/jwtsecret --checkpoint-sync-url https://mainnet.checkpoint.sigp.io --disable-deposit-contract-sync
Restart=always
RestartSec=5s

[Install]
WantedBy=multi-user.target" | sudo tee /lib/systemd/system/lighthouse.service

# Start lighthouse
sudo systemctl enable lighthouse
sudo systemctl start lighthouse
```

## Wait & Watch Initial Sync
Syncing a complete eth node (geth and lighthouse) will take upwards of 28hrs. You can watch the progress of the sync with the commands below.

```
sudo journalctl -f -u geth -u lighthouse.service
sudo journalctl -f -u geth -u lighthouse.service --grep 'Syncing|Downloading|est_time'
```

### Lighthouse
_More info @ https://lighthouse-book.sigmaprime.io/checkpoint-sync.html_
In the lighthouse logs you will see:
* Syncing (17m) - Lighthouse forward sync, typically only takes a few minutes
* Downloading historical blocks (19h) - Lighthouse backfill sync. A node works without this, but is slow to pull older block information. You can add `--disable-backfill-rate-limiting` to `/lib/systemd/system/lighthouse.service` if you need to speed this up. Otherwise, come back in a day.

### Geth
In the geth logs you will see:
* Syncing beacon headers (~5m)
* Syncing: chain download in progress (35m)
* Syncing: state download in progress (4h)

## Validate Chain Is Synced
_More info @ https://github.com/chimera-defi/eth2-quickstart_

The following commands will indicate if the node is in sync.
```
curl -X POST http://localhost:8545 -H 'Content-Type: application/json' --data '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":67}'
curl -X POST http://localhost:8545 -H 'Content-Type: application/json' --data '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["latest", false],"id":67}'
```