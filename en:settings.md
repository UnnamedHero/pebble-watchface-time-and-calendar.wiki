# Settings.
Here you can get info about watchface settings.

***
[ [[Читать на русском|ru:settings]] ]
***
## Table of contents
* [Inteface Settings](#interface-settings)
   * [Background color](#background-color)
   * [Font color](#font-color)
   * [Use different colors on specified time](#shift-color)
      * [start at](#shift-color-start-at)
      * [end at](#shift-color-end-at)
      * [shift background color](#shift-color-background)
      * [shift font color](#shift-color-font)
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
* [Calendar settings](#calendar-settings)
   * [Weeks view](#weeks-view)
   * [Mark current day of a week with](#curr-week-day-mark)
   * [Mark current day with](#curr-day-mark)
   * [Reduce font size for other days](#reduce-font)
* [Health configuration](#health-configuration)
   * [Show health activity instead of current date
](#health-show)
   * [Left bar item](#bar-item)
   * [Right bar item](#bar-item)
* [Weather configuration](#weather-configuration)
   * [Weather provider](#weather-provider)
   * [API Key](#api-key)
   * [Get weather location by:](#location-type)
   * [city ID](#city-id)
   * [Update period](#weather-update-period)
   * [Weather units](#weather-units)
   * [Forecast type](#forecast-type)
   * [Show forecast window, in seconds](#switch-back-forecast)
* [Vibration settings](#vibration-settings)
   * [Vibe during Quiet Time](#vibe-qt)
   * [Vibe during Pebble charging](#vibe-charging)
   * [Vibe on phone connect](#vibe-connect)
   * [Vibe on phone disconnect](#vibe-disconnect)
   * [Periodic Vibration](#vibe-periodic)

## <a id="interface-settings"></a>Interface settings

* <a id="background-color"></a>**Background color**<br>
Backgroud color setting allow to set background color.<br>_Default is black_.

* <a id="font-color"></a>**Font color**<br>
Font color settings allow to set color to every drawn element - fonts, signes, lines. Gurus of meditation can choose same color for Background and Font.<br>_Default is white_.

* <a id="shift-color"></a>**Use different colors on specified time**<br>
Enable this options to change font and background color during specified period.<br>_Default is disabled_.

   * <a id="shift-color-start-at"></a>**start at**<br>
   Start color shift period at.

   * <a id="shift-color-end-at"></a>**end at**<br>
   Finish color shift period at.

   * <a id="shift-color-background"></a>**shift background color**<br>
   Specify background color.

   * <a id="shift-color-font"></a>**shift font color**<br>
   Specify font color.

* <a id="pebble-shake"></a>**Action on Pebble shake**<br>
Accelerometer is the only way to register actions from users for watchfaces. You can shake your watch and see weather forecast (if enabled in settings below), or show seconds, or choose no reaction at all. Shake your watch again to return to a previous state.<br>_Default is 'do nothong'_.

* <a id="shake-twice"></a>**Shake several times to perform action**<br>
Accelerometer is quite sensitive, and this may cause accidental action triggering. Enable this option, and you must shake your watch two or three times to perform action. I'm usually shake my watch once, wait one second and shake again. Shake your watch again once to return to a previous state.<br>_Default is disables_.

## Date and time settings<a id="date-and-time-settings"></a>
* <a id="clock-format"></a>**Clock format**<br>
Choose time between 12h format(_AM/PM format_) and 24h format, or use your Pebble watch settings.<br>
_Default is 'Use watch settings'_

* <a id="time-font"></a>**Time Font**<br>
Choose time font. Options are 'Normal font' and 'Digital font'.<br>
_Default is 'Normal font'_

* <a id="seconds-show-for"></a>**Seconds are shown for, in seconds**<br>
Choose autohide timeout for seconds. Or you can choose to switch back to previous state by shaking your watch one time.<br>
_You can't change this option if [_Action on Pebble shake_](#pebble-shake) is not set to 'Show seconds'_<br>
_Default is '15 seconds'_

* <a id="week-starts-on"></a>**Week starts on...**<br>
Choose your first day of a week between Sunday and Monday.<br>
_Default is Monday_

* <a id="date-format"></a>**Date format**<br>
Choose Date field format. Available options are 
   * '2017.12.31'
   * '31.12.2017'
   * 'december 31, 2017'
<br>_Default is '2017.12.31'_

* <a id="date-separator"></a>**Date separator**<br>
Choose date separator symbol in a date field if one of the first two options is selected in a prevoius option. Available options are
   * '.' e.g. 2017.12.31
   * ',' e.g. 2017,12,31
   * '-' e.g. 2017-12-31
   * '/' e.g. 2017/12/31
<br>_Default is '.'_

* <a id="enable-qt"></a>**Enable 'Quiet Time'**<br>
_This option is available only on Pebble Classic and Pebble Steel Classic, or Aplite platform._ Main goal of this option is to disable all notification during Quet Time. In general, Pebble has support for Quiet time in all watches, but there is a bug on Aplite platform - Quiet time is always off on it. So, if you want to disable any vibration during Quiet time caused by this watchface and you see this option - enable it and set preferred time period. Vibration settings are placed below.<br>
_Default is 'enabled'_

* <a id="qt-start"></a>**start at:**
* <a id="qt-end"></a>**end at:**<br>
_These options are available only on Pebble Classic and Pebble Steel Classic, or Aplite platform._<br>
_You can't edit these options if "Enable 'Quiet Time'" is disabled._<br>
Start and End time for Quiet Time period.<br>
_Default is from 23:00 till 6:30_

## <a id="calendar-settings"></a>Calendar settings
* <a id="weeks-view"></id>**Weeks view**<br>
Choose what weeks are displayed in a calendar grid. Available options are:
   * 2 previous weeks, current
   * prevoius, current, next
   * current, next 2 weeks<br>
_Default is 'prevoius, current, next'_

* <a id="curr-week-day-mark">**Mark current day of a week with**<br>
You can mark current week of a day with 'bold font' and display it with inverted colors - text will draw with current backgroud color, and background will have current font color.<br>
_Default are 'bold' is set, 'inverted' is not set_

* <a id="curr-day-mark">**Mark current day with**<br>
You can mark current day with 'bold font' and display it with inverted colors - text will draw with current backgroud color, and background will have current font color.<br>
_Default are 'bold' is not set, 'inverted' is set_

* <a id="reduce-font">**Reduce font size for other days**<br>
If enabled, other days except current day will be displayed with smaller font.
_Default is disabled_

## <a id="health-configuration"></a>Health configuration
* <a id="health-show"></a>**Show health activity instead of current date**<br>
Show health metrics provided by your smartwatch. _Not available on Pebble classic._<br>
_Default is disabled_
   * <a id="bar-item"></a>**Left/Right bar options**<br>
   Available options are:
      * steps - show steps count
      * distance, meters - distance in meters
      * distance, feet - distance in feet
      * calories - number of calories burned while active

## <a id="weather-configuration"></a>Weather configuration
* <a id="weather-provider"></a>**Weather provider**<br>
Choose weather provider. Available options are:
   * disabled - no weather at all
   * Openweathermap - weather will be fetched from this openweathermap.org<br>
_You must have internet access on your phone to get weather_.
_Default is 'disabled'_

* <a id="api-key"></a>**API Key**<br>
_This option is visible if 'Weather provider' is not 'disabled'._<br>
Put your API key from Openweathermap.org site. Get your own API key at <a href='http://home.openweathermap.org/users/sign_up'>OpenWeatherMap site</a> for free.<br>
_Default is emtpy._

* <a id="location-type"></a>**Get weather location by:**<br>
Get location for weather request from your smartphone's GPS, or by city ID code.<br>
**pros**:<br>
   * With GPS you will always receive actual weather for your current location.<br>
**cons**:<br>
   * Getting your location by GPS drain little more battery power from your smartphone.
   * Getting location by GPS may take lot of time on some smartphones.<br>
GPS is recommended option in general case. If you have troubles with getting your location by GPS, try 'city ID' option.
_Default is 'GPS'_

* <a id="city-id"></a>**city ID**<br>
_This option is visible if 'Weather provider' is not 'disabled' and 'Location type' is set to 'City ID'._<br>
Steps to get your city's ID:
1. Go to the Openweathermap [search page](http://openweathermap.org/find)
2. Type in the search field name of your city, e.g. Washington, and press Search button;
3. Search result may contains several items. Find proper one and click on its name.
4. A new page will be opened. Look at URL in the address bar. It looks like http://openweathermap.org/city/XXXXXXXX, where XXXXXXXX - is the city id, that you are looking for.<br>
_Default is empty._

* <a id="weather-update-period"></a>**Update period**<br>
How often weather update requests are made. Available options are avery 15 mins or 30 mins or 1 hour or 3 hours.<br>
_Default is '15 mins'_

* <a id="weather-units"></a>**Weather units**
Choose your favourite weather units. Available options are:
   * Fahrenheit
   * Celsius
   * Kelvin<br>
_Default is 'Celsius'_

* <a id="forecast-type"></a>**Forecast type**
You can choose forecast type or disable forecast at all. Available options are:
   * disable - no forecast
   * 3 hours forecast - four forecasts with 3 hours periods.
   * 6 hours forecast - four forecasts with 6 hours periods.<br>
For example: Now is 16.25, or 4.25PM. 3-hours foreacast will show weather for 18.00(6.00PM), 21:00(9.00PM), 00:00(0:00AM) and 03:00. 6-hours forecast will show for 18.00, 0:00, 6:00, 12:00.<br>
_Default is '3 hours'_   

* <a id="switch-back-forecast"></a>**Show forecast window, in seconds**<br>
_You can't edit this option if forecast is disabled'_<br>
If you choose your shake action to 'view forecast', a forecast window will show. Here you can specify how long if will be show before automatically switched back to time and calendar view. Or you can set to switch back only by watch shake.
Avalable options are: 'manual switch', 15, 20, 25, 30, 45 seconds.<br>
_Default is '15 seconds'_

## <a id="vibration-settings"></a>Vibration settings
* <a id="vibe-qt"></a>**Vibe during Quiet Time**<br>
Vibrate even during quiet time.<br>
_Default is disabled_
* <a id="vibe-charging"></a>**Vibe during Pebble charging**<br>
Vibrate while Pebble attached to charging cable.<br>
_Default is disabled_
* <a id="vibe-connect"></a>**Vibe on phone connect**<br>
Vibrate when Pebble connects to your smartphone via bluetooth<br>
_Default is enabled_
* <a id="vibe-disconnect"></a>**Vibe on phone disconnect**
Vibrate when Pebble disconnects from your smartphone via bluetooth<br>
_Default is disabled_
* <a id="vibe-periodic"></a>**Periodic Vibration**<br>
Enable periodic vibration. Available periods are:
   * every 15 min - every hour at beginning, 15, 30 and 45 min of a hour
   * every 30 min - at the beginning of a hour and at 30 min of a hour.
   * every hour
   * every 3 hour - 00.00, 03.00, 06.00, 09.00 and etc.<br>
_Default is on, every hour_
