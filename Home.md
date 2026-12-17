# Zigbee освежитель воздуха CC2530 V1.0

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER.jpg"/>
<br><br>
</div>

Автоматический диспенсер для освежителя воздуха — штука полезная, но в стоковом варианте от производителя жутко не экономная, ее настройки сработки раз в 7.5/15/30 минут ну никак не отражают реальную необходимость такой частоты распыления.(если только освежитель не установлен в общественном туалете). Просится реальное ручное управление, а так же через автоматизации из систем умного дома типа Home Assistant. На родной плате установлена микросхема контроллера работы по внутреннему таймеру и дорабатывать ее для внешнего управления я не счел разумным. Внутри дозатора всё просто: плата-таймер с индикацией и переключателями времени и режима «день/ночь, мотор с редуктором, который раз в заданное время нажимает активатором на клапан баллона.

[![Aliexpress](https://img.shields.io/badge/Aliexpress-FF0000?logo=aliexpress&logoColor=FF0000&labelColor=white&color=FF0000)](https://aliexpress.ru/item/1005007125931343.html) <sup>**- Автоматический освежитель воздуха для ванной комнаты**</sup>

[![Aliexpress](https://img.shields.io/badge/Aliexpress-FF0000?logo=aliexpress&logoColor=FF0000&labelColor=white&color=FF0000)](https://item.taobao.com/item.htm?abbucket=9&id=657127226861&skuId=4736666840314) <sup>**- machine spray air freshener toilet**</sup>

[![Aliexpress](https://img.shields.io/badge/Aliexpress-FF0000?logo=aliexpress&logoColor=FF0000&labelColor=white&color=FF0000)](https://www.ozon.ru/product/avtomaticheskiy-dispenser-dlya-osvezhitelya-vozduha-belyy-3492801590/) <sup>**- Автоматический диспенсер для освежителя воздуха**</sup>

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER2.jpg"/>
<br>
вот так устроен диспенсер в разборе: редуктор с мотором, отсек питания и родная плата
<br><br>
</div>

Я сделал свою плату на модуле с чипом CC2530 — чтобы дозатор стал полноценным Zigbee-устройством: распыление активируется из систем умного дома, а питание осталось штатным от 2хАА батареек в батарейном отсеке диспенсера.

## А что же у нас внутри?

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER_PCB.jpg"/>
<br><br>
</div>

Плата получилась максимально простой, всё поместилось на двух сторонах:

* модуль **EBYTE E18-MS1-PCB** на чипе CC2530
* ключ на полевом транзисторе **Q1 (AO3400A)** — включает мотор диспенсера
* светодиод индикации (подключение и ошибки)
* конденсатор **C2 220 мкФ** по питанию — сглаживает импульс при работе мотора

## Питание и потребление

Питание штатное — от 2хАА батарейного отсека диспенсера. Основной потребитель энергии в диспенсере это эл.мотор с пиками до 0.8А, то расчеты сроков жизни комплекта батареек очень приблизительные. Замеры сняты в EnergyTrace (Code Composer Studio, профиль 2×AA):

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER_POWER.jpg"/>
<br><br>
</div>

* минимальный ток (сон) — **1.4мкА**
* максимальный ток — **до 0.8А** (импульс при работе мотора)
* оценка срока службы батарей — ожидание **до 2 лет**
* оценка срока службы батарей — при сработке раз в час **до 6 мес.**  

## Подключение

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER_WIRE.jpg"/>
<br>
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER_WIRE2.jpg"/>
<br>
будьте внимательны куда и какой провод подключаете, проверьте лишний раз!
<br><br>
</div>

для штатного подключения питания, мотора и кнопки, я выпаял разъёмы из родной платы-таймера и впаял их в новую плату. Будьте внимательны +3V и + от мотора красный и желтый провод(на фото выше), серый GND и белый - от мотора. (мотор управляется минусом с ключа). На родной плате видна маркировка контактов на разъёме B−/B+ (питание) и M−/M+ (мотор). Но она на разных релизах диспенсера бывает отзеркалена, то есть соответственно B- и M- а также B+ и M+ поменяны местами.!!!

## PREMIUM Прошивка для диспенсера, как собрать ее и прошить

Прошивка для данного датчика собрана в конфигураторе [***PTVO***](https://ptvo.info/zigbee-configurable-firmware-features/), а актуальный релиз программы PTVO тут [***Latest download***](https://ptvo.info/download/ptvo-firmware-latest.zip)

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/CC2530_FRESHENER/tree/main/files) <sup>**- здесь можно скачать пример готовой прошивки — `PTVO_CC2530_FRESHENER_example.hex`**</sup>

> [!WARNING]
> Внимание: так как прошивка Premium версия, прошивать именно этот файл в устройство бесполезно - РАБОТАТЬ НЕ БУДЕТ!

<div align="center">
<img src="https://github.com/DIYZi/CC2530_FRESHENER/blob/main/images/CC2530_FRESHENER_PTVO.jpg"/>
<br>
пример конфигурации прошивки для диспенсера 
<br><br>
</div>

## Подключение к системам умного дома

**Перед спариванием устройства:**
1. расположите диспенсер как можно ближе к координатору
2. включите режим сопряжение (join) на координаторе (z2m/homed/sls/zha)
3. вставьте батарейки и не вставляя баллон - закройте лицевую крышку с кнопкой

**Для инициализации режима спаривания устройства требуется сделать следующее:**
* после подачи питания если устройство само сразу не начало интервью, то зажмите кнопку на 10+ секунд, как только интервью закончится перестанет моргать индикатор на zigbee плате.

***Если устройство не передает информацию или в last seen Вы видите что оно долго не откликается, произведите повторное спаривание.***

**Устройство полностью поддерживается в:**

* [***ZIGBEE2MQTT***](https://www.zigbee2mqtt.io/devices/ptvo.switch.html)(стандартный конвертер PTVO)
* [***ZHA***](https://www.home-assistant.io/integrations/zha/)(стандартные кластеры)
* [***HOMEd***](https://wiki.homed.dev/)
* [***SLS HUB***](https://slsys.io/ru/action/supported_devices?device=228) (228 конвертер PTVO)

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

## вся техническая документация

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/CC2530_FRESHENER/tree/main/files) <sup>**- Gerber/BOM/Schematic/Firmware для всех кто желает самостоятельно изготовить это устройство**</sup>

[![EasyEDA](https://img.shields.io/badge/EasyEDA-white?logo=EasyEDA&logoColor=white&labelColor=1765F6)](https://oshwlab.com/novgorod73/rfs_cc2652_co2) <sup>**- полный открытый проект на EasyEDA**</sup>

## Где можно обсудить и купить Zigbee DIY устройства

[![DIY&Zi](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/Novgorod_DIYZi) <sup>**- Купить сделанные мной DIY Zigbee устройства**</sup>

[![ZigБазар](https://img.shields.io/badge/Zigбазар-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/zigbazar) <sup>**- Купить другие DIY Zigbee устройства**</sup>

[![ZigБазарим](https://img.shields.io/badge/Болталка-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/ZigBazarim) <sup>**- Обсудить любые DIY Zigbee устройства**</sup>

[**Вернуться в начало**](https://github.com/DIYZi/CC2530_FRESHENER/wiki)

> [!NOTE]
> Большая просьба, если Вы увидели ошибку или неточность в этом описании, сообщите [***мне***](https://t.me/Novgorod_DIYZi) о ней!
