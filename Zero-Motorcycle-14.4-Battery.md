> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

***

# Battery specifications

![](https://www.motorcyclistonline.com/resizer/42Kie9YYFoYYHeW9gflJZ3y14yI=/1200x1091/smart/cloudfront-us-east-1.images.arcpublishing.com/octane/JHB55F6GEG46DUWKKXFQZEYP6Q.jpg)

The Zero FX comes with a 7.2Kw battery, this has not been tested or configured
The S, SR, DSR <2023 come with a 14.4Kw battery 

Zero Motorcycles classify thier batteries by the total capacity and not the nominal cell value , therfore the 14.4Kw is more like 104 Amp Hours x 102 Volts (104*102)= 10608 or 10.6kw
which is accually why they give such low range for the advertised battery size.
but when it can be used as a house battery when not being ridden , whoop whoop

Rate of discharge 100AMP


ref https://zeromanual.com/wiki/Battery/Rate_of_Charging_and_Discharging


see [Zero Wiki](https://zeromanual.com/wiki/Battery/Monolith) for more information on the battery.


The different packs available 
|----------------------------|
|2.8kWh short brick = 22Ah |
|3.3kWh short brick = 26Ah|
|3.6kWh short brick = 28.5Ah|
|5.7kWh FX (2x short) = 44Ah|
|6.5kWh long brick = 52Ah|
|7.2kWh long brick = 57Ah|
|9.8kWh monolith = 78Ah (comprised of 3x 3.3kWh short bricks)|
|11.2kWh monolith = 88Ah|
|13kWh monolith = 104Ah|
|14.4kWh monolith = 114Ah|
***

# Battery HV terminal

Gen2/Accessory Charging Port

ref https://zeromanual.com/wiki/Gen2/Accessory_Charging_Port

Anderson connector
![](https://zeromanual.com/wiki/File:MY2016DSR_accessorychargingport_cutzipties.jpg)


***

# Battery ODB Port
Under the seat on the left side just behind the tank plastics, it should have a cap covering the port.

![](https://zeromanual.com/images/1/15/Obd-ii-2016.jpg)


* 12v pin not connected 
* PIN 6 High
* PIN 14 Low


***

# Onboard Charge Port
This is needed to be tapped into, to keep the contactor open when the key is removed, it fools the main board into thinking the onboard charger is active.

PIN numbers unkown but it is the GREY and RED wiring that need to be switched. 

![](https://zeromanual.com/images/8/8d/Onboard-charger-rear-uncovered.jpg)

Not my picture as I spliced the cable further away from the plug.

![](https://zeromanual.com/images/2/27/LW_ZeroChargerEnableAtHarness_2018-09-25.jpg)


***

# Zero serial setting for BMS Info
Not needed for CAN messages but allows cross refferencing of data


* Baud rate = 38400
* PIN 8 TX
* PIN 9 RX
* PIN 4 GND



* type help
* type stats
* type bms



 password = tpsreport for changes


***

# How to compile the software for this battery type
Make sure that the settings in the USER_SETTINGS.h file are correct.

* **#define ZERO_14_4_BATTERY**

This needs to be uncommented for the software to interface correctly with this battery type.

* add **#define DEBUG_CAN** if you want to see all the CAN messages to the serial output

change in USER_SETTINGS.h 
* #define BATTERY_WH_MAX **10600**
* #define BATTERY_MAX_DISCHARGE_AMP **100**
* #define DUMMY_EVENT_ENABLED **true**  //Change to true which **disables** line to have a dummy event that gets logged to test the interface

Make sure that the settings in the USER_SETTINGS.cpp file are correct.

change in USER_SETTINGS.cpp
* volatile float CHARGER_MAX_HV = **116**;      // Max permissible output (VDC) of charger
* volatile float CHARGER_MIN_HV = **95**;      // Min permissible output (VDC) of charger

Next step is then to select the inverter protocol that you intend to use. After setting this up, press compile and upload to the board!


***

# Data
| Value                   | Type        | Source(s)                                     | Comment                                                                                                                  |
| ----------------------- | ----------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| SOC                     | Mandatory   | Battery                                       | **0x240** byte 6 is State Of Charge on dash in %  State of charge.                             |
| DC voltage              | Mandatory   | Battery                                       | **0x0388** byte 3, 4, 5 and 6 are Vbatt in units of mV (divide by 1000 to get Volts) Total HV battery DC voltage                                                                                              |
| DC current              | Mandatory   | Battery                                       | **0x0288** byte 5 and 6 is AH. HV battery DC current                                                                                                    |
| Pack max temperature    | Mandatory   | Battery                                       | **0x0408** byte 1 is battery temp in celcius HV battery max measured temperature                                                                                      |
| Pack min temperature    | Mandatory   | Battery                                       | **0x0408** byte 2 . HV battery min measured temperature                                                                                      |
| Maximum pack DC voltage | Mandatory   | Battery<br>Manual configuration               | 116V. The maximum allowed HV battery pack voltage                                                                              |
| Minimum pack DC voltage | Mandatory   | Battery<br>Manual configuration               | 95V. The minimum allowed HV battery pack voltage                                                                              |
| Pack capacity           | Mandatory   | Battery<br>Manual configuration               | 10600. Total HV battery pack capacity in kWh or similar                                                                         |
| Remaining pack capacity | Mandatory   | Battery<br>Manual configuration               | (MISSING). Remaining HV battery pack capacity in kWh or similar                                                                     |
| Allowed charge power    | Recommended | Battery<br>Estimation                         | (MISSING). The maximum allowed charge power of the HV battery. Preferably taken from battery communication, but can be estimated    |
| Allowed discharge power | Recommended | Battery<br>Estimation                         | (MISSING). The minimum allowed charge power of the HV battery. Preferably taken from battery communication, but can be estimated    |
| SOH                     | Optional    | Battery<br>Estimation<br>Manual configuration | (MISSING). State of health. Preferably taken from battery communication, but can be estimated                                       |
| Cell voltages           | Optional    | Battery                                       | (MISSING). Voltages of individual cells in the pack. Good for extra layers of safety and for judging the overall health of the pack |
| Number of cells         | Optional    | Battery<br>Manual configuration               | 112. (28s4p) The total number of cells in the pack. Used for tracking min/max, displaying values in the web UI properly, etc          |
| Pack chemistry type     | Optional    | Battery<br>Manual configuration               | (MISSING) The chemistry leads to different values for min/max voltages (both pack and cell), etc      


***


# LINK to Issue 412 with CAN Logs etc
[Zero Motorcycle GEN2 #412](https://github.com/dalathegreat/Battery-Emulator/issues/412)