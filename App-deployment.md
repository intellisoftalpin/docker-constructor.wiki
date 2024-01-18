## App deployment from the source code

Run the script "run.sh" to build and deploy the the app in docker. The script is in the root folder.

## Build from docker registry

Для сборки всего решения необходимо скачать файл [docker-compose.yml](https://github.com/intellisoftalpin/docker-constructor/blob/main/sell-token/docker-compose.yml) и запустить следующие команды

    docker compose --env-file ./.env.local pull

    docker compose --env-file ./.env.local down

    docker compose --env-file ./.env.local up -d

## Файлы .env.local и config.json
Для запуска приложений нужны файлы .env.local и config.json. Примеры этих файлов есть в каждом проекте.

## Файл .env.local
Необходимые параметры: 

    # Переменные для cardano-wallet-backend
    # Сеть cardano-node (mainnet, testnet, preprod)
    NETWORK="mainnet"
    # путь к сокету ноды
    PATH_TO_SOCKET="/opt/cardano/cnode/sockets"
    # имя сокета
    SOCKET_FILE="node0.socket"
    # порт на котором будет запущен cardano-wallet-backend
    SERVER_PORT=5401
    
    # Переменные для transactions-proxy-backend
    # имя пользователя для подключения к базе данных postgres
    POSTGRES_DB_USER="postgres"
    # пароль для подключения к базе данных postgres
    POSTGRES_DB_PASS="postgres-password"
    # путь к базе данных postgres
    PATH_TO_DATABASE="/home/relaydb/projects/intellisoftalpin/docker-constructor/pgdata"
    
    # Переменные для web3-front
    # URL для подключения к transactions-proxy-backend
    BACKEND_URL_KEY='https://token.blackrocket.space'
    # Сеть cardano-node (mainnet, testnet, preprod)
    WALLET_NETWORK_KEY='mainnet'
    # Порт на котором будет запущен web3-front
    PORT=1338
    # Описание
    DESCRIPTION='Black Rocket is a set of initiatives led by a group of blockchain enthusiasts. We know that blockchain is a future of our society and we think that Cardano blockchain is designed and developed in the most thoughtful way.'
    # Название
    TITLE='Black Rocket'
    # Ссылка на сайт
    LINK='https://blackrocket.space/'
    # Маска для ссылки
    LINK_TEXT='More information'
    # Список пулов для делегации. Разделитель ";"
    POOLS="pool1;pool2"
    # Функционал приложения. Разделитель ";" (buy, delegate)
    ACTIONS='buy'

## Файл config.json
Структура файла: 

    {
        "wallets": {
            "1": {                                          -- порядковый номер кошелька 
                "mnemonic_sentence": "mnemonic sentence",   -- mnemonic фраза
                "assets": [                                 -- список токенов доступных для покупки 
                    {
                        "policy_id": "",
                        "asset_id": "",
                        "asset_name": "",
                        "asset_unit": "",
                        "lovelace_quantity": 1500000, -- цена за asset_quantity токенов 
                        "asset_quantity": 7500,       -- количество токенов для продажи за один раз
                        "asset_decimals": 0,
                        "fee": 180000,                  -- примерна комиссия сети
                        "deposit": 1500000,             -- возвращаемый депозит. Минимальное значение 1000000 lovelace (1 ADA)
                        "processing_fee": 1000000,      -- комиссия продавца
                        "buffer": 0,                    -- буферное колличество токенов для продажи. Если указан 0, то буфер будет равен asset_quantity * 10
                        "reward_address": "addr...."    -- адрес для получения processing_fee комиссии
                    }
                ]
            }
        }
    }


## Сборка docker image

### web3-front

    docker buildx build --platform linux/amd64 -t web3-front .

    docker tag web3-front hub.oxisoft.io/web3-front:latest
    docker tag web3-front hub.oxisoft.io/web3-front:2023.06.10

    docker push hub.oxisoft.io/web3-front:latest
    docker push hub.oxisoft.io/web3-front:2023.06.10

### transactions-proxy-backend

    docker buildx build --platform linux/amd64 -t transactions-proxy-backend .

    docker tag transactions-proxy-backend hub.oxisoft.io/transactions-proxy-backend:latest
    docker tag transactions-proxy-backend hub.oxisoft.io/transactions-proxy-backend:2023.05.10

    docker push hub.oxisoft.io/transactions-proxy-backend:latest
    docker push hub.oxisoft.io/transactions-proxy-backend:2023.05.10

### cardano-wallet-backend

    docker buildx build --platform linux/amd64 -t cardano-wallet-backend .

    docker tag cardano-wallet-backend hub.oxisoft.io/cardano-wallet-backend:latest
    docker tag cardano-wallet-backend hub.oxisoft.io/cardano-wallet-backend:2023.23.8

    docker push hub.oxisoft.io/cardano-wallet-backend:latest
    docker push hub.oxisoft.io/cardano-wallet-backend:2023.23.8
