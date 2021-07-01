# Connection Guide

This Guide is for advanced users who are not afraid of Terminal. It was tested on UNIX systems like Ubuntu, CentOS, MacOS (Intel), etc. 

## Installation

``` sh
# Make sure that all previous chia daemons are stopped
# You can do this with a command:
# ps aux | grep chia

# Download the new Chia Node source code and install it
git clone https://github.com/Chia-Network/chia-blockchain.git -b pools.testnet9 --recurse-submodules
cd chia-blockchain
sh install.sh
```

## Launching local Node, Wallet and Farmer
``` sh
. ./activate

# Switch to Mainnet 
export CHIA_ROOT=~/.chia/mainnet
chia init
chia configure --testnet false

# Run node and wait for sync
# If you run mainnet for the first time it might take a while
chia start farmer -r
```

## Plot new plots for pool
``` sh
# To connect to plot you need to have some coins on your wallet
# Open in browser https://faucet.chia.net 
# Enter your wallet to get some Chia coins for free - you will need them

# After you have some coins on your wallet - create plotnft with our pool
# Choose your region: 
# https://northamerica.ecochia.io
# https://latam.ecochia.io
# https://europe.ecochia.io
# https://asia.ecochia.io
# https://cis.ecochia.io
chia plotnft create -u https://europe.ecochia.io -s pool

# Wait for 2 minutes and now you can create new plots 
# And attach them to the pool (using `-c` arg to specify our Pool Contract Address) 
chia plots create -c xch1ryuvwft4zwpjevksmlp264l9dv65hee5jrqh2arg8n43quhxspws22yhxm ...... <YOUR CLI PLOTING ARGS HERE>

# Go to https://ecochia.io for community links, console and explorer
```


## Install & Run GUI
``` bash
# install GUI 
sh install-gui.sh

# run GUI 
cd chia-blockchain-gui
npm run electron &
```
---
[ecochia.io](https://ecochia.io)