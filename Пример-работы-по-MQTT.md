# Брокер mosquitto с авторизацией 

Адрес ПК где будет брокер: 192.168.1.5

Создаем файл с разрешенными логинами и паролями
`mosquitto_passwd -b <полный путь>/pass.txt user password`

в конфигурации mosquitto.conf:
```
allow_anonymous false
password_file <полный путь>/pass.txt
```

в конфигурации mosquitto.conf:
`bind_address 192.168.1.5`

Запускаем брокер с файлом конфигурации:
`mosquitto -c mosquitto.conf`


## Настройка Ватериуса

```
mqtt хост: 192.168.1.5
mqtt порт: 1883
mqtt топик: waterius/6901727/
mqtt логин: test
mqtt пароль: test 
```

## Слушаем данные

Подписываемся на топики:
`mosquitto_sub -h 192.168.1.5 -t "waterius/6901727/#" -u "test" -P "test" -v`

# Настройка для broker.hivemq.com

! Данные в MQTT открыты, использование публичного брокера рекомендуется только в тестовых целях.

## Настройка Ватериуса

```
mqtt хост: broker.hivemq.com
mqtt порт: 1883
mqtt топик: waterius/12380568/
```

## Слушаем данные

`mosquitto_sub -h broker.hivemq.com -t "waterius/12380568/#" -v`

Можно слушать все данные ветки "waterius/" при помощи служебного символа #:

`mosquitto_sub -h broker.hivemq.com -t "waterius/#" -v`

# Данные

```
waterius/12380568/good 1
waterius/12380568/imp0 18
waterius/12380568/setuptime 57780
waterius/12380568/version_esp 0.10.0
waterius/12380568/f 10
waterius/12380568/resets 7
waterius/12380568/imp1 13
waterius/12380568/voltage_diff 0.000
waterius/12380568/voltage_low 0
waterius/12380568/ch0 0.000
waterius/12380568/version 13
waterius/12380568/ch1 0.000
waterius/12380568/rssi -69
waterius/12380568/adc0 144
waterius/12380568/adc1 144
waterius/12380568/boot 1
waterius/12380568/model 0
waterius/12380568/waketime 5800
waterius/12380568/voltage 3.027
waterius/12380568/delta1 0
waterius/12380568/delta0 0
```

# Настройка по MQTT

с версии 0.11.0 доступно менять следующие параметры:
обязательно включить "retained"

period_min
```
топик для записи: <топик из настроек>/period_min/set
данные: целое число
```

пример: 
```
топик: waterius/124121251/period_min/set
данные: 60
```