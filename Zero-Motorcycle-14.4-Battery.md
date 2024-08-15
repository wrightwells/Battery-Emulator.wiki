
# Battery specifications

![](https://www.motorcyclistonline.com/resizer/42Kie9YYFoYYHeW9gflJZ3y14yI=/1200x1091/smart/cloudfront-us-east-1.images.arcpublishing.com/octane/JHB55F6GEG46DUWKKXFQZEYP6Q.jpg)

The Zero FX comes with a 7.2Kw battery, this has not been tested or configured
The S, SR, DSR <2023 come with a 14.4Kw battery 

Zero Motorcycles classify thier batteries by the total capacity and not the nominal cell value , therfore the 14.4Kw is more like 104 Amp Hours x 102 Volts (104*102)= 10608 or 10.6kw
which is accually why they give such low range for the advertised battery size.
but when it can be used as a house battery when not being ridden , whoop whoop

Rate of discharge 100AMP


ref https://zeromanual.com/wiki/Battery/Rate_of_Charging_and_Discharging


# Battery HV terminal

Gen2/Accessory Charging Port

ref https://zeromanual.com/wiki/Gen2/Accessory_Charging_Port

![](https://zeromanual.com/wiki/File:MY2016DSR_accessorychargingport_cutzipties.jpg)

# Battery ODB Port
Under the seat on the left side just behind the tank plastics, it should have a cap covering the port.

![](https://zeromanual.com/images/1/15/Obd-ii-2016.jpg)


* 12v not pin not connected 
* PIN 6 High
* PIN 14 Low

# Onboard Charge Port
This is needed to be tapped into, to keep the contactor open when the key is removed, it fools the main board into thinking the onboard cahrger is active.

PIN numbers unkown but it is the GREY and RED wiring that need to be switched. 

![](https://zeromanual.com/images/8/8d/Onboard-charger-rear-uncovered.jpg)

Not my picture as I spliced the cable further away from the plug

![](https://zeromanual.com/images/2/27/LW_ZeroChargerEnableAtHarness_2018-09-25.jpg)


# Zero serial setting for BMS Info
Not needed for CAN messages but allows cross refferencing of data


* Baud rate = 38400
* PIN 8 TX
* PIN 9 RX
* PIN 4 GND

* type help
* type stats
* type bms

* password = tpsreport for changes


# How to compile the software for this battery type
Make sure that the settings in the USER_SETTINGS.h file are correct. The line:

#define ZERO_14_$_BATTERY
Needs to be uncommented for the software to interface correctly with the battery.

change the 
#define BATTERY_WH_MAX 10600


Next step is then to select the inverter protocol that you intend to use. After setting this up, press compile and upload to the board!


***


# LINK to Pull Request with CAN Logs etc
???????