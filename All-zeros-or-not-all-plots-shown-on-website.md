If you see zeros on our [website](https://ecochia.io) or the number of plots is lower than you have, you can try the solution below.

> ☢️ **Important**: if you just connected to the pool - wait for 1-2 hours before doing anything. Give the pool some time to detect everything. 

# Instruction

The main idea is that you change the pool address and then change it back. You can choose any of our pool addresses and then switch back to your region.

| Region  | Pool URL |
| ------------- | ------------- |
| CIS  | https://cis.ecochia.io  |
| North America  | https://northamerica.ecochia.io  |
| Latin America  | https://latam.ecochia.io  |
| Europe  | https://europe.ecochia.io  |
| Asia  | https://asia.ecochia.io  |

## Windows
1. Close GUI if it was opened
2. Open Powershell and `cd` into
```
C:\Users\YOUR_USER\AppData\Local\chia-blockchain\app-1.2.0\resources\app.asar.unpacked\daemon
```
If you updated your Chia client, the `app-1.2.0` folder may change to `app-1.2.1` or similar.

3. Run commands in console:
``` bash
./chia stop -d all
./chia start farmer
./chia wallet show
```

4. Note the Wallet ID number that is of type POOLING_WALLET, this is typically going to be 2
5. Run

``` bash
./chia plotnft join -u <URL> -i <WALLET ID>
```

Where <URL> should be a different region from what you joined originally. For example, if you were on https://europe.ecochia.io then switch to https://asia.ecochia.io and vice versa. <WALLET ID> is the ID you found in the previous step.

6. This will instruct your PlotNFT to join Ecochia Pool via another endpoint — don’t worry you will still end up in the same pool with everyone else.

Periodically run `./chia plotnft show`, it should say that you are in the process of leaving/switching and this process can take up to 30 minutes.
Once you have switched, you should see your account page within 15 minutes. If you don’t then… you ran into an issue we have not net encountered before. Feel free to ping a [Ecochia Pool team member](https://ecochia.io) but response times may vary.
If you do see your account page, you are all set — feel free to switch back to the endpoint you came from but unless latency is an issue for you, any endpoint should be fine.


## Linux / Ubuntu / macOS
1. Close GUI if it was opened
2. In the console, `cd` into wherever you cloned `chia-blockchain` into
3. Run commands in console:

``` bash
chia stop -d all
chia start farmer
chia wallet show
```

4. Note the Wallet ID number that is of type POOLING_WALLET, this is typically going to be 2
5. Run

``` bash
chia plotnft join -u <URL> -i <WALLET ID>
```
Where <URL> should be a different region from what you joined originally. For example, if you were on https://europe.ecochia.io then switch to https://asia.ecochia.io and vice versa. <WALLET ID> is the ID you found in the previous step.


6. This will instruct your PlotNFT to join Ecochia Pool via another endpoint — don’t worry you will still end up in the same pool with everyone else.

Periodically run `chia plotnft show`, it should say that you are in the process of leaving/switching and this process can take up to 30 minutes.
Once you have switched, you should see your account page within 15 minutes. If you don’t then… you ran into an issue we have not net encountered before. Feel free to ping a [Ecochia Pool team member](https://ecochia.io) but response times may vary.
If you do see your account page, you are all set — feel free to switch back to the endpoint you came from but unless latency is an issue for you, any endpoint should be fine.
