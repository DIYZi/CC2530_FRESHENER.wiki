# Zigbee освежитель воздуха CC2530 V1.0

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER.jpg"/>
<br><br>
</div>

Автоматический аэрозольный дозатор — штука удобная, но совершенно автономная: родная плата работает по своему таймеру, а управлять распылением из умного дома нельзя. Внутри дозатора всё просто: мотор с редуктором, который раз в заданное время нажимает на клапан баллона, отсек питания и плата-таймер с переключателями времени и режима «день/ночь».

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER2.jpg"/>
<br>
дозатор в разборе: редуктор с мотором, отсек питания и родная плата
<br><br>
</div>

Я заменил родную плату-таймер на свою плату на CC2530 — и дозатор стал полноценным Zigbee-устройством: распыление включается из системы умного дома, а питание осталось штатным, от батарейного отсека дозатора.

## А что же у нас внутри?

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER_PCB.jpg"/>
<br><br>
</div>

Плата получилась максимально простой, всё поместилось на двух сторонах:

* модуль **EBYTE E18-MS1-PCB** на CC2530
* ключ на полевом транзисторе **Q1 (AO3400A)** — включает мотор дозатора
* светодиод индикации
* конденсатор **C2 220 мкФ** по питанию — сглаживает импульс при работе мотора

## Питание и потребление

Питание штатное — от батарейного отсека дозатора. Замеры сняты в EnergyTrace (Code Composer Studio, профиль 2×AA):

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER_POWER.jpg"/>
<br><br>
</div>

* средний ток — **0.94 мА**
* минимальный ток (сон) — **1.4 мкА**
* максимальный ток — **36 мА** (импульс при работе мотора)
* оценка срока службы батарей — **5 лет 4 месяца**

## Подключение

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER_WIRE.jpg"/>
<br>
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER_WIRE2.jpg"/>
<br>
подключение платы к площадкам B−/B+ (питание) и M−/M+ (мотор) дозатора
<br><br>
</div>

<!-- TODO: порядок сопряжения — что делать, чтобы устройство вошло в сеть -->

***Если устройство не передает информацию или в last seen Вы видите, что оно долго не откликается, произведите повторное спаривание.***

## Прошивка PTVO и настройка

Устройство работает на прошивке **PTVO** — в системе выглядит как `ptvo.switch` с одним каналом (l1), который и включает мотор дозатора. Дополнительно отдаются напряжение питания, uptime и уровень батареи.

В папке [files](https://github.com/DIYZi/CC2530_FRESHENER/tree/main/files) лежит пример готовой прошивки — `PTVO_CC2530_FRESHENER_example.hex`.

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER_PTVO.jpg"/>
<br>
настройка в PTO Firmware Configuration: входы/выходы, Setup и запись IEEE-адреса через Programmer
<br><br>
</div>

## Подключение к системам умного дома

**Устройство полностью поддерживается в:**

* [***ZIGBEE2MQTT***](https://www.zigbee2mqtt.io/devices/ptvo.switch.html) (встроенный конвертер `ptvo.switch`)
* [***ZHA***](https://www.home-assistant.io/integrations/zha/)
* [***HOMEd***](https://wiki.homed.dev/page/HOMEd)
* [***SLS HUB***](https://slsys.io/ru/action/supported_devices)

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER_Z2M.jpg"/>
<br>
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER_ZHA.jpg"/>
<br>
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER_HOMED.jpg"/>
<br>
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER_SLS.jpg"/>
<br><br>
</div>

## Вопросы, ответы, советы

<!-- TODO: дополнить своими наблюдениями -->

* Распыление — это включение канала l1. Расписание и длительность импульса задавайте автоматизацией в системе умного дома, так баллон расходуется экономно.
* Если устройство пропало из сети — проверьте last seen и при необходимости произведите повторное спаривание.

## Видео гайд про это устройство, а также вся техническая документация

<!-- TODO: ссылка на видео YouTube -->

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/CC2530_FRESHENER/tree/main/files) <sup>**- Gerber/BOM/Schematic/Firmware для всех кто желает самостоятельно изготовить это устройство**</sup>

<!-- TODO: ссылка EasyEDA (oshwlab) -->

## Где можно обсудить и купить Zigbee DIY устройства

[![DIY&Zi](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/Novgorod_DIYZi) <sup>**- Купить сделанные мной DIY Zigbee устройства**</sup>

[![ZigБазар](https://img.shields.io/badge/Zigбазар-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/zigbazar) <sup>**- Купить другие DIY Zigbee устройства**</sup>

[![ZigБазарим](https://img.shields.io/badge/Болталка-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/ZigBazarim) <sup>**- Обсудить любые DIY Zigbee устройства**</sup>

[**Вернуться в начало**](https://github.com/DIYZi/CC2530_FRESHENER/wiki)

> [!NOTE]
> Большая просьба, если Вы увидели ошибку или неточность в этом описании, сообщите [***мне***](https://t.me/Novgorod_DIYZi) о ней!
