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


example of well used battery 22,000 miles
|---------------------------------------------------------------------------------------------------------------------------------------------------|
|10:37:39.319 bms                                                                    |       
|10:37:39.351 ****************************************                               |
|10:37:39.351 *               BMS Data               *                               |
10:37:39.366 ****************************************
10:37:39.382 
10:37:39.382 *************  BMS #0  ***************
10:37:39.382   - BMS Board Rev             :  02
10:37:39.461   - BMS Firmware Rev          :  39 (538 banka)
10:37:39.509   - BMS Serial Number         : *************
10:37:39.557   - Battery Serial Number     : *************
10:37:39.557   - CAN Rx in last second     :  146 
10:37:39.573 
10:37:39.573   - Pack SOC                  :  87%
10:37:39.588   - Fuel Gauge                :  87%
10:37:39.588   - Age of SOC Data           :  141 ms
10:37:39.604 
10:37:39.604   - Model Year                : 2018
10:37:39.604   - Pack Capacity             : 114 AH
10:37:39.620   - Pack Capacity Remaining   :  71 AH
10:37:39.635   - Total Energy Used         : 707 KWH
10:37:39.635   - Number Of Bricks          :   4
10:37:39.651 
10:37:39.651   - Pack Discharge Current    :   0 A
10:37:39.666   - Pack Sum Voltage          :  111.175 V
10:37:39.666   - Sag-Adj Pack Sum Voltage  :  111.193 V
10:37:39.682   - Bank Voltages             :     1    2    3    4    5    6    7    8    9   10   11   12   13   14   15   16   17   18   19   20   21   22   23   24   25   26   27   28 
10:37:39.729                               :  3970 3969 3970 3970 3970 3970 3971 3972 3969 3969 3970 3972 3969 3971 3971 3971 3970 3971 3970 3971 3972 3972 3971 3972 3972 3971 3971 3973 
10:37:39.775   - Lowest Cell Voltage       :  3969 mV ( Cell 2 )
10:37:39.791   - Highest Cell Voltage      :  3973 mV ( Cell 28 )
10:37:39.807   - Pack Balance              :  6 mV
10:37:39.807   - Lowest Cell mV            :  3968 mV
10:37:39.823   - Age of Bank Voltage Data  :  373 ms
10:37:39.839 
10:37:39.839   - Isolation Resistance      :  2051 KOhms (0x0803) 
10:37:39.854   - Least Isolated Cell       :  15 
10:37:39.886   - Instant Iso Resistance    :  -27 KOhms (0xFFFFFFE5)
10:37:39.934   - Instant Least Iso Cell    :  15
10:37:39.950 
10:37:39.950                               :      0     1     2     3     4     5     6     7 
10:37:39.966   - Pack Temps                :    15C   15C   15C   16C   16C   15C   15C   16C 
10:37:39.982   - Lowest Present Pack Temp  :  15 C
10:37:39.997   - Max Pack Temp This Ride   :  16 C
10:37:40.013   - Min Pack Temp This Ride   :  15 C
10:37:40.013   - Age of BMS Temp Data      :  104 ms
10:37:40.028 
10:37:40.028   - Min Discharge Temp        :  -25 C
10:37:40.044   - Max Charge Temp           :  50 C
10:37:40.044   - Min Charge Temp           :  0 C
10:37:40.060   - Max Charge C-Rate         :  1.0
10:37:40.060   - Min Discharge C-Rate      :  7.5
10:37:40.075   - Discharge Scale Value     :   255/255
10:37:40.091 
10:37:40.091   - Num Charge Cycles         :  172
10:37:40.091 
10:37:40.091   - BMS Total Bike Run Time   :  00:03:56
10:37:40.106   - BMS Clock                 :  08/21/2024 00:32:12 ( 1724225532, 0x66C597FC )
10:37:40.121   - Age of BMS Time Data      :  217 ms
10:37:40.137 
10:37:40.137   - Age of BMS Status Data    :  228 ms
10:37:40.153   - Discrete Throttle En      :  Enabled
10:37:40.153 
10:37:40.153   CAN Status
10:37:40.168   - Charger Attached          :   No
10:37:40.168   - Batt Unbalanced           :   No
10:37:40.184   - Batt Low                  :   No
10:37:40.184   - Batt Full                 :   No
10:37:40.200   - Batt Critically Low       :   No
10:37:40.215   - Batt Temp High            :   No
10:37:40.215   - Batt Temp Critically High :   No
10:37:40.232   - Batt Temp Low             :   No
10:37:40.247   - Contactor Closed          :  Yes
10:37:40.247   - Isolation Fault           :   No
10:37:40.263   - BMS Internal Fault        :   No
10:37:40.263   - Cell Too High For Charge  :   No
10:37:40.278   - Cell Too Low For Charge   :   No
10:37:40.293   - Charge Halt               :   No
10:37:40.293   - BMS Internal Disable      :   No
10:37:40.312   - Long term Storage active :   No
10:37:40.312 
10:37:40.324   CAN Commands
10:37:40.324   - Close Contactor           :   No
10:37:40.324   - Connect Module            :  Yes
10:37:40.340   - Key On                    :  Yes
10:37:40.356   - Charger Connected         :   No
10:37:40.356   - Expected Charger Current  :  N/A
10:37:40.371   - Time Since Cmds Last Sent : 1045 ms
10:37:40.387 
10:37:40.387 
10:37:40.387 ZERO MBB> 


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
| DC voltage              | Mandatory   | Battery                                       | **0x0388** byte 6, 5, 4 sales 0.256 are Vbatt in units of mV (divide by 1000 to get Volts) Total HV battery DC voltage                                                                                              |
| DC current              | Mandatory   | Battery                                       | **0x0288** byte 5 and 6 is AH. HV battery DC current                                                                                                    |
| Pack max temperature    | Mandatory   | Battery                                       | **0x0408** byte 1 is battery temp in celcius HV battery max measured temperature                                                                                      |
| Pack min temperature    | Mandatory   | Battery                                       | **0x0408** byte 2 . HV battery min measured temperature                                                                                      |
| Maximum pack DC voltage | Mandatory   | Battery<br>Manual configuration               | **116V**. The maximum allowed HV battery pack voltage                                                                              |
| Minimum pack DC voltage | Mandatory   | Battery<br>Manual configuration               | **95V**. The minimum allowed HV battery pack voltage                                                                              |
| Pack capacity           | Mandatory   | Battery<br>Manual configuration               | **10600**. Total HV battery pack capacity in kWh or similar                                                                         |
| Remaining pack capacity | Mandatory   | Battery<br>Manual configuration               | (MISSING). Remaining HV battery pack capacity in kWh or similar                                                                     |
| Allowed charge power    | Recommended | Battery<br>Estimation                         | (MISSING). The maximum allowed charge power of the HV battery. Preferably taken from battery communication, but can be estimated    |
| Allowed discharge power | Recommended | Battery<br>Estimation                         | (MISSING). The minimum allowed charge power of the HV battery. Preferably taken from battery communication, but can be estimated    |
| SOH                     | Optional    | Battery<br>Estimation<br>Manual configuration | (MISSING). State of health. Preferably taken from battery communication, but can be estimated                                       |
| Cell voltages           | Optional    | Battery                                       | (MISSING). Voltages of individual cells in the pack. Good for extra layers of safety and for judging the overall health of the pack |
| Number of cells         | Optional    | Battery<br>Manual configuration               | **28**  The total number of cells in the pack. Used for tracking min/max, displaying values in the web UI properly, etc          |
| Pack chemistry type     | Optional    | Battery<br>Manual configuration               | (MISSING) The chemistry leads to different values for min/max voltages (both pack and cell), etc      


***


# LINK to Issue 412 with CAN Logs etc
[Zero Motorcycle GEN2 #412](https://github.com/dalathegreat/Battery-Emulator/issues/412)