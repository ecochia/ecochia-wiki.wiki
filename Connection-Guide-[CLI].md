In this guide you will find instructions on how to install Chia blockchain from scratch, how to create plotnft and how to create portable plots to join Ecochia pool. This Guide is for advanced users who are not afraid of Terminal. It was tested on UNIX systems like Ubuntu, CentOS, MacOS (Intel), etc. 

# Installation

1. If you already run Chia node before, make sure that all previous Chia daemons are stopped.

You can check this with a command:
``` kill
ps aux | grep chia
```

If there is any chia service (node, wallet, daemon or farmer), you can kill the process using `kill` terminal command.

2. Download the new Chia Node source code and install it
``` sh
git clone https://github.com/Chia-Network/chia-blockchain.git -b pools.testnet9 --recurse-submodules
cd chia-blockchain
sh install.sh
```

If you want to update your Chia node, you need to reinstall it again. Simply run `git pull` to fetch the latest changes and then `sh install.sh` to reinstall the node.


# Launching local Node, Wallet and Farmer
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

# Connect to Ecochia pool

## Plotnft
In order to participate in the pool, you need to create a unique & personalized contract called **plotnft**. You need some coins on your wallet to perform the "contract creating transaction". After you create plotnft, you can attach your plots to it and as a result participate in pool.

To get some coins for contract creation for free, open https://faucet.chia.net website and enter your wallet address. In a couple of minutes, you'd receive some coins. 


You can find your wallet address in GUI in Wallet section or in CLI by typing `chia keys show` in Terminal. Your wallet addres will be the string after _"First wallet address:"_.


# Plot new plots for pool

At this point, we suggest to install and run GUI because it will minimize errors and simply more useful. It would be much easier to create plots without any issue using GUI rather than using CLI.

## How to create plots using GUI

### Install & run GUI
``` bash
# install GUI 
sh install-gui.sh

# run GUI 
cd chia-blockchain-gui
npm run electron &
```

How to create portable plots and connect to pool: [GUI Step-by-step guide](https://github.com/ecochia/ecochia-wiki/wiki/How-to-create-portable-Plots-and-Connect-to-Pool-%5BGUI%5D).

## How to create plots using CLI
 
``` sh
# After you have some coins on your wallet - create plotnft with our pool
# Choose your region: 
# https://northamerica.ecochia.io
# https://latam.ecochia.io
# https://europe.ecochia.io
# https://asia.ecochia.io
# https://cis.ecochia.io
chia plotnft create -u https://europe.ecochia.io -s pool

# check your created plotnft: 
chia plotnft show 
# and look for the (pool contract address for plotting) address
# create plots as usual but now with extra option -c
chia plots create -c <pool_contract_address> ...... <YOUR CLI PLOTING ARGS HERE>

# Go to https://ecochia.io for community links, console and explorer
```