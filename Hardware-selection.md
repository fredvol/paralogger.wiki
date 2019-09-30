# Hardware selection:

## Specs:
The idea is to select something:
* Small 
* log fast enough
* precise enough
* compute already euler angle or quaternion
* with baro sensor

## Shoping
Following  recommendations ( Thanks Peter )Ii move toward, the Pixracer platform :
[https://docs.px4.io/v1.9.0/en/flight_controller/pixracer.html](https://docs.px4.io/v1.9.0/en/flight_controller/pixracer.html)

Here the list of material I started with:

| Description  | Price          |           Link|
| ------------- | ------------- | ------------- |
| Pixracer r15  | 99 USD ( 90€) | [https://store.mrobotics.io/mRo-PixRacer-R15-Official-p/auav-pxrcr-r15-mr.htm](https://store.mrobotics.io/mRo-PixRacer-R15-Official-p/auav-pxrcr-r15-mr.htm)|
| ACSP5  | 40 USD (36.5€) | [https://store.mrobotics.io/product-p/auav-acsp4-mr.htm](https://store.mrobotics.io/product-p/auav-acsp4-mr.htm)|
| GPS u-Blox Neo-M8N Dual Compass LIS3MDL+ IST8310  | 65 USD (60€) | [https://store.mrobotics.io/mRo-GPS-u-Blox-Neo-M8N-HMC5983-Compass-p/mro-gps003-mr.htm](https://store.mrobotics.io/mRo-GPS-u-Blox-Neo-M8N-HMC5983-Compass-p/mro-gps003-mr.htm)|
|Accus LiPo 2S 7,4V 2000mah | 24.5€ | [https://www.droneshop.com/accus-lipo-2s-74v-2000mah-t2m](https://www.droneshop.com/accus-lipo-2s-74v-2000mah-t2m)
|SkyRC Chargeur E3 2S-3S Lipo | 12€ | [https://www.droneshop.com/skyrc-chargeur-e3-2s-3s-lipo](https://www.droneshop.com/skyrc-chargeur-e3-2s-3s-lipo)|

Total : 223€ of material + 65€ of import taxe = 288€

### Note:
The pix racer is coming with :
> 1 x Genuine SanDisk SD Card (8GB) + Adapter.

> 1 x Module ESP-01 802.11bgn (Flashed with MavESP8266)

> 9 differents cables

## Modifs
Battery connector is  the the good one for the ACPS5( which need XT60 connector), I cut one and solder it  on the battery cable.
I keep the  one on the capacitor side , to reduce peak during plug/unplug.7
![Soldering XT60](https://user-images.githubusercontent.com/8666550/64132026-d4e04200-cdcc-11e9-8cfe-b349d559dd26.jpg)

## Note:
* Battery is way too big
* connection and battery cable are to big , as we have no engine power to deal with  it can be smaller.
* Maybe interesting to look at this one: mRo Control Zero F7 , [https://store.mrobotics.io/mRo-Control-Zero-F7-p/mro-ctrl-zero-f7.htm](https://store.mrobotics.io/mRo-Control-Zero-F7-p/mro-ctrl-zero-f7.htm)

## Todo:
* Quick 3d printing case
* Find smaller battery and add a stich 


