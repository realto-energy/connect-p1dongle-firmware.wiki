**Previous:** [Dongle configuration](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-dongle-configuration)  

By default, the dongle only extracts the most useful data from the digital meter. Here you can select additional data points and change the way the data is requested from the digital meter (see also: [using the digital meter with multiple dongles](https://github.com/plan-d-io/P1-dongle/wiki/Advanced:-multiple-dongles).

## Data points
Select the digital meter data points to extract. Please note that some data points might not be available (e.g. if your home has a single-phase connection or no gas meter).

![](images/meterconfig.PNG)

The digital meter tracks energy consumption and injection by tariff period (e.g. peak hours and silent hours). If multiple tariff periods are used, the dongle will automatically sum these into one total energy consumption resp. injection sensor.

>`Text message` is a feature currently unused by the DSO which allows them to send short information messages through the digital meter.

## Triggering
The digital meter only transmits data to the dongle when requested (triggered) to do so by the dongle. This setting allows you to change the default behaviour (continuous triggering, resulting in new data every second). Please see [using the digital meter with multiple dongles](https://github.com/plan-d-io/P1-dongle/wiki/Advanced:-multiple-dongles) for more information.

**Next:** [External IO configuration](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-external-io-configuration)