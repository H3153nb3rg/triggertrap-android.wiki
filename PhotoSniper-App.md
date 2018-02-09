## PhotoSniper App

Photosniper is an Android based app that provides several ways to control your camera remotly.

![App screenshot](https://lh3.googleusercontent.com/HQ-G_31lf2BEdBdHiubv-L3bvV64Woa5FXhVqibn3mWQX08WySd9TMjd3Gpzd8sFhg=h310-rw)
![Screen 2](https://lh3.googleusercontent.com/dutbm0ufE5cIIOQs4LWIQpFtGCBDz-SBLm4Eeii-NkbUBoqlTN-LsPkoWugPN8Kog3I=h310-rw)
![Screen 3](https://lh3.googleusercontent.com/x2hEtmtxx888ACGlS4ggB1MPbdeI3fErMHa1G6Gc67ISCYy2oFhvwIGrNsR3u_pzWQ=h310-rw)
# Shooting modes 

## Simple shutter
 > simply press the shutter in the app to trigger the shutter remotely. _Interactive_
## Release shutter
 > simply release the shutter in the app to trigger the shutter remotely. _Interactive_
## Touch and Go shutter
 > press the shutter in the app to trigger the shutter remotely and release the button to remotely release the shutter. _Interactive_
## Start/Stop shutter
 > press the shutter in the app once to close the shutter remotely,
 > press the shutter in the app a second time to release the shutter remotely. _Interactive_
## Timed shutter
> enter shutter time and press the shutter to trigger the shutter remotely. _SniperBox is in batchmode!_
## Countdown shutter
> enter time after which the shutter should be released remotly. _SniperBox is in batchmode!_
## Timelapse shutter
> enter exposure time and number of pictures then press button to trigger the shutter remotely. In SniperBox mode the commands are send at the beginning! _From that point on the SniperBox is in batchmode without further communication needed!_
## Ramped Timelapse shutter
> enter number of pictures and overall time, then define the ramping, finally press button to trigger the shutter remotely. _SniperBox is in batchmode!_ 
## GPS based shutter
> This is distance-based shutter mode so you have to enter the travel distance that has to be made. remote triggering is done automatically. _Interactive_ 
## Sound triggered shutter
> define the sensitivity of the build-in microphone, then after pressing the button sound will trigger the remote shutter


### Communication 
There are 2 distinct possiblilities to use the app
either the common way using the SniperBox Hardware or the more
specific one using WiFi for SONY cameras 

#### Bluetooth communication to [SniperBox](https://github.com/H3153nb3rg/triggertrap-android/wiki/The-SniperBox)

BLE communication is hardwired on UUID level to HC-10 UUIDs !

```java
public static String CLIENT_CHARACTERISTIC_CONFIG_DESC = "00002902-0000-1000-8000-00805f9b34fb";
public static String HM_10_CUSTOM_SERVICE = "0000ffe0-0000-1000-8000-00805f9b34fb";
public static String HM_RX_TX_CUSTOM_CHARACTERISTIC = "0000ffe1-0000-1000-8000-00805f9b34fb";
```


If working with a [SniperBox](https://github.com/H3153nb3rg/triggertrap-android/wiki/The-SniperBox) it is possible to control 2 cameras at once, one connected with a remote shutter cable ( camera specific ) and one over IR wireless remote control! 
It is even possible to control several IR based cameras sequentially by using the appropriate cmd/IR code sequence 


#### Direct WiFi Communication to SONY camera

### Shutter trigger

1. Trigger via Sniper Box
1. Trigger over WiFi directly (SONY only)