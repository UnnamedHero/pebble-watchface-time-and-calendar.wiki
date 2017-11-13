# Welcome to the **pebble-watchface-time-and-calendar** FAQ!

***
[[Читать на русском]](https://github.com/UnnamedHero/pebble-watchface-time-and-calendar/wiki/ru:Home)
***
## Table of contents
* [Inteface Settings](#interface-settings)
   * [Background color](#background-color)
   * [Font color](#font-color)
   * [Action on Pebble shake](#pebble-shake)
   * [Shake several times to perform action](#shake-twice)
* [Date and time settings](#date-and-time-settings)
   * [Clock format](#clock-format)
   * [Time Font](#time-font)
   * [Seconds are shown for, in seconds](#seconds-show-for)
   * [Week starts on...](#week-starts-on)
   * [Date format](#date-format)
   * [Date separator](#date-separator)
   * [Enable 'Quiet Time'](#enable-qt)
   * [start at:](#qt-start)
   * [end at:](#qt-end)
* [Calendar settings]
   * [Mark current day of a week with]
   * [Mark current day with]
   * [Reduce font size for other days]
* [Weather configuration]
   * [Weather provider]
   * [API Key]
   * [Get weather location by:]
   * [city ID]
   * [Update period]
   * [Weather units]
   * [Forecast type]
   * [Show forecast window, in seconds] 
* [Vibration settings]
   * [Vibe during Quiet Time]
   * [Vibe during Pebble charging]
   * [Vibe on phone connect]
   * [Vibe on phone disconnect]
   * [Periodic Vibration]



## <a id="interface-settings"></a>Interface settings

* <a id="background-color"></a>**Background color**

Backgroud color setting allow to set background color.<br>_Default is black_.
* <a id="font-color"></a>**Font color**

Font color settings allow to set color to every drawn element - fonts, signes, lines. Gurus of meditation can choose same color for Background and Font.<br>_Default is white_.

* <a id="pebble-shake"></a>**Action on Pebble shake**

Accelerometer is the only way to register actions from users for watchfaces. You can shake your watch and see weather forecast (if enabled in settings below), or show seconds, or choose no reaction at all. Shake your watch again to return to a previous state.<br>_Default is 'do nothong'_.

* <a id="shake-twice"></a>**Shake several times to perform action**

Accelerometer is quite sensitive, and this may cause accidental action triggering. Enable this option, and you must shake your watch two or three times to perform action. I'm usually shake my watch once, wait one second and shake again. Shake your watch again once to return to a previous state.<br>_Default is disables_.

## Date and time settings<a id="date-and-time-settings"></a>
* <a id="clock-format"></a>**Clock format**

Choose time between 12h format(_AM/PM format_) and 24h format, or use your Pebble watch settings.<br>
_Default is 'Use watch settings'_

* <a id="time-font"></a>**Time Font** 

Choose time font. Options are 'Normal font' and 'Digital font'.<br>
_Default is 'Normal font'_

* <a id="seconds-show-for"></a>**Seconds are shown for, in seconds**

Choose autohide timeout for seconds. Or you can choose to switch back to previous state by shaking your watch one time.<br>
_You can't change this option if [_Action on Pebble shake_](#pebble-shake) is not set to 'Show seconds'_<br>
_Default is '15 seconds'_

* <a id="week-starts-on"></a>**Week starts on...**
Choose your first day of a week between Sunday and Monday.<br>
_Default is Monday_

* <a id="date-format"></a>**Date format**
Choose Date field format. Alailable options are 
   * '2017.12.31'
   * '31.12.2017'
   * 'december 31, 2017'
<br>_Default is '2017.12.31'_

* <a id="date-separator"></a>**Date separator**
Choose date separator symbol in a date field if one of the first two options is selected in a prevoius option. Available options are
   * '.' e.g. 2017.12.31
   * ',' e.g. 2017,12,31
   * '-' e.g. 2017-12-31
   * '/' e.g. 2017/12/31
<br>_Default is '.'_

* <a id="enable-qt"></a>**Enable 'Quiet Time'**
_This option is available only on Pebble Classic and Pebble Steel Classic, or Aplite platform._ Main goal of this option is to disable all notification during Quet Time. In general, Pebble has support for Quiet time in all watches, but there is a bug on Aplite platform - Quiet time is always off on it. So, if you want to disable any vibration during Quiet time caused by this watchface and you see this option - enable it and set preferred time period. Vibration settings are placed below.<br>
_Default is 'enabled'_

* <a id="qt-start"></a>**start at:**
* <a id="qt-end"></a>**end at:**

_This option is available only on Pebble Classic and Pebble Steel Classic, or Aplite platform._<br>
_You can't edit this option is Enable 'Quiet Time' is disabled._<br>
Start and End time for Quiet Time period.<br>
_Default is from 23:00 till 6:30_

## Calendar settings
* **Mark current day of a week with**
* **Mark current day with**
* **Reduce font size for other days**
## Weather configuration
* **Weather provider**
* **API Key**
* **Get weather location by:**
* **city ID**
* **Update period**
* **Weather units**
* **Forecast type**
* **Show forecast window, in seconds**
## Vibration settings
* **Vibe during Quiet Time**
* **Vibe during Pebble charging**
* **Vibe on phone connect**
* **Vibe on phone disconnect**
* **Periodic Vibration**

***

* [How to get city id from Openweathermap.org?](https://github.com/UnnamedHero/pebble-watchface-time-and-calendar/wiki/openweathermap_city_id_en)
