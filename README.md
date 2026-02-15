# ValutaTrade Hub

Валютный кошелек для управления портфелем фиатных и криптовалют.

## Описание

Это консольное приложение, имитирующее работу валютного кошелька. Позволяет пользователям регистрироваться, управлять своим виртуальным портфелем, совершать сделки по покупке/продаже валют, а также отслеживать актуальные курсы.

## Установка

```bash
make install
```

## Запуск

```bash
poetry run python main.py
```

Или используйте прямые точки входа для каждой команды:

```bash
poetry run register --username alice --password 1234
poetry run login --username alice --password 1234
poetry run show-portfolio
poetry run buy --currency BTC --amount 0.05
poetry run sell --currency BTC --amount 0.01
poetry run get-rate --from USD --to BTC
poetry run update-rates
poetry run show-rates --top 5
poetry run start-scheduler --interval 30
```


## Команды

- `register` - регистрация нового пользователя
- `login` - вход в систему
- `show-portfolio` - показать портфель
- `buy` - купить валюту
- `sell` - продать валюту
- `get-rate` - получить курс валюты
- `update-rates` - обновить курсы валют
- `show-rates` - показать список актуальных курсов
- `start-scheduler` - запустить планировщик обновлений

## Сервис парсинга

Сервис парсинга отвечает за сбор и обновление актуальных курсов валют из внешних источников:
- CoinGecko (для криптовалют)
- ExchangeRate-API (для фиатных валют)

Сервис сохраняет данные в двух файлах:
- `data/rates.json` - кэш актуальных курсов для основного приложения
- `data/exchange_rates.json` - журнал всех полученных курсов

Для работы с ExchangeRate-API требуется API ключ, который можно получить на https://www.exchangerate-api.com/

## Asciinema

https://asciinema.org/a/hoscAs4qhF2jPwu7