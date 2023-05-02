## Библиотека для работы с LCD 1602 дисплеем с I2C переходником
Для работы с дисплеем используется WiringPi - библиотека для работы с GPIO пинами из языка C++. В частности понадобится WiringPiI2C, так как дополнительно к дисплею подключен I2С переходник. Подробно об этом уже рассказывалось в статье ["Методы работы GPIO на Raspberry Pi"](https://github.com/Andrey529/LetiPrint/wiki/%D0%9C%D0%B5%D1%82%D0%BE%D0%B4%D1%8B-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D1%8B-GPIO-%D0%BD%D0%B0-Raspberry-Pi).

![image](https://user-images.githubusercontent.com/74698624/235730901-eb2ef754-3308-4cb4-a671-db9c6684572e.png)

## Методы работы с устройствами I2C из Linux
1. Если используется устройство контейнеризации Docker, то для работы с i2c нужно установить специальные утилиты i2c-tools.

Для установки на Raspberry Pi:

```sudo apt-get install i2c-tools```

2. Далее нужно "замапить" I2C шину, чтобы в Docker контейнере иметь доступ к ней. Для этого нужно в Docker - compose файле добавить следующую строчку:

```- /dev/i2c-1:/dev/i2c-1```

3. Далее нужно соединить I2C устройство и GPIO пины Raspberry Pi (на RPi версии 3B+ это 3 и 5 пин) SDA и SCL линии. 

![image](https://user-images.githubusercontent.com/74698624/235730658-f2e07af2-1c80-4ef9-a2d3-3fb199480819.png)

5v (VCC) нужно подключить к соответствующему GPIO пину на плате Raspberry Pi маркированным 5V. GND I2C переходника к GND на Raspberry Pi.

4. Теперь можно найти все устройства на шине 1:

```i2cdetect -y 1```

## Написание кода
В интернете всего один гайд по подключению LCD дисплея к Raspberry Pi:

[Ссылка на гит](https://github.com/Szpillmann/LCD1602A).

[Ссылка на гайд](https://www.bristolwatch.com/rpi/i2clcd.htm).






