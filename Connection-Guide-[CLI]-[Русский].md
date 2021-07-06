# Как подключиться к Ecochia Pool через CLI, если вы из СНГ

Инструкция проверена на UNIX машинах: Ubuntu, CentOS, MacOS (Intel) и др. Все команды вбиваются в Terminal.

## 1. Если вы запускали раньше Chia, убедитесь, что все предыдущие Chia daemons остановлены.
Вы можете сделать это с помощью команды:
``` sh
ps aux | grep chia
```

## 2. Загрузите новый исходный код Chia Node и установите его.
``` sh
git clone https://github.com/Chia-Network/chia-blockchain.git -b pools.testnet9 --recurse-submodules
cd chia-blockchain
sh install.sh
. ./activate
```

### Переключитесь на Mainnet
``` bash
export CHIA_ROOT=~/.chia/mainnet
chia init
chia configure --testnet false
```

## 3. Запустите ноду и дождитесь синхронизации. Если вы запускаете mainnet в первый раз, это может занять некоторое время.
``` sh
chia start farmer -r
```

# Теперь у вас запущен Chia-blockchain

На этом этапе мы советуем вам продолжить работу через GUI (графический интерфейс), а не чрез CLI, потому что это сильно уменьшит вероятность ошибки. [Перейти в GUI инструкцию](https://github.com/ecochia/ecochia-wiki/wiki/How-to-create-portable-Plots-and-Connect-to-Pool-%5BGUI%5D-%5B%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9%5D).

## Установить и запустить GUI
``` bash
# install GUI 
sh install-gui.sh

# run GUI 
cd chia-blockchain-gui
npm run electron &
``` 

# Создать Portable Plots, Plotnft и подключиться к пулу [CLI]

## 4. Plotnft

Чтобы подключаться к пулу, нужно создать контракт, который называется **plotnft**. Для этого, необходимо иметь немного монеток Chia на балансе. Бесплатно получить монетки можно на вебсайте https://faucet.chia.net. Узнать свой wallet address через CLI можно командой `chia keys show` и через GUI в разделе Wallet.

## 5. Создать plotnft
После того, как у вас будет немного монет на кошельке - создайте plotnft с URL нашего пула. Если вы из СНГ, подключитесь к ближайшему серверу по адресу https://cis.ecochia.io. Если нет - выберете ближайший к вам регион на сайте https://ecochia.io по кнопке Connect.
``` sh
chia plotnft create -u https://cis.ecochia.io -s pool
```

## 6. Проверьте ваш `plotnft` и найдите `pool contract address`
``` sh
chia plotnft show
```

## 7. Создайте плоты, как и раньше, но теперь добавьте опцию -c
``` sh
chia plots create -c <pool_contract_address> .... < тут ваши параметры, как вы плотили через CLI >
```

## 8. Перейдите на https://ecochia.io 
- Присоединитесь к к сообществу из 14 тысяч человек
- Подключитесь к консоли пула и chia explorer 
- Скачайте Android приложение для получения уведомлений о доходах и курсе XCH - https://download.ecochia.io/app.

