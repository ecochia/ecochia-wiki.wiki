# Как подключиться к Ecochia Pool, если вы из СНГ

Инструкция проверена на UNIX машинах: Ubuntu, CentOS, MacOS (Intel) и др. Все команды вбиваются в Terminal.

## Инструкция

1. Убедитесь, что все предыдущие chia daemons остановлены.
Вы можете сделать это с помощью команды:
``` sh
ps aux | grep chia
```

2. Загрузите новый исходный код Chia Node и установите его.
``` sh
git clone https://github.com/Chia-Network/chia-blockchain.git -b pools.testnet9 --recurse-submodules
cd chia-blockchain
sh install.sh
. ./activate
```

3. Переключитесь на Mainnet.
``` sh
export CHIA_ROOT=~/.chia/mainnet
chia init
chia configure --testnet false
```

4. Запустите ноду и дождитесь синхронизации. Если вы запускаете mainnet в первый раз, это может занять некоторое время.
``` sh
chia start farmer -r
```

5. Для подключения к пулу вам понадобятся монетки на кошельке (для создания смарт-контракта poolnft). 
- Узнайте свой адрес кошелька, он будет указан после _First wallet address_
``` sh
chia keys show
```

- Откройте в браузере https://faucet.chia.net
- Укажите свой кошелек (адрес получения), чтобы получить несколько монет Chia бесплатно.

6. После того, как у вас будет немного монет на кошельке - создайте plotnft с URL нашего пула. Если вы из СНГ, подключитесь к ближайшему серверу по адресу https://cis.ecochia.io. Если нет - выберете ближайший к вам регион на сайте https://ecochia.io по кнопке Connect.
``` sh
chia plotnft create -u https://cis.ecochia.io -s pool
```

7. Проверьте ваш `plotnft` и найдите `pool contract address`
``` sh
chia plotnft show
```

8. Создайте плоты, как и раньше, но теперь добавьте опцию -c
``` sh
chia plots create -c <pool_contract_address> .... < тут ваши параметры, как вы плотили через CLI >
```

9. Перейдите на https://ecochia.io для присоединения к сообществу 14 тысяч человек, консоли фермы и chia explorer'a
10. Скачайте Android приложение для получения уведомлений о доходах и курсе XCH - https://download.ecochia.io/app.

## Установить GUI

``` bash
# install GUI 
sh install-gui.sh

# run GUI 
cd chia-blockchain-gui
npm run electron &
``` 

---
_[ecochia.io](https://ecochia.io)_