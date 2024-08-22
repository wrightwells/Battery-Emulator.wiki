In order to store sample CAN messages to the onboard SD card slot, without the use of a laptop connected to the Lilygo and a serial connection.


Set the /* Select battery used */ to

enable the line: 

//**#define TEST_FAKE_BATTERY**

in /* Other options */

enable the line: 

//**#define LogToSD** //Enable this line to have the TEST_FAKE_BATTERY battery used option above to write the CAN mesages to the onboard SD card.

And if you want a SavvyCAN file format also add the line:

**//define LogSavvySAN**

With an SD card inserted in the Lilygo and powered, either via the ODB port 12v or via a battery bank using the USB C port, the CAN messages will be stored in the root directory in a file called TEST_FAKE_BATTERY.txt

each boot will increment the filename if necessary.


***

This can also be used in new battery testing 

by adding the follwing
In the **setup_battery** function

```
void setup_battery(void) { 
#ifdef LogToSD
  setupLogToSD("/NAME_OF_BATTERY.txt");
#endif
}
```


And in the **receive_can_battery** function
use msgString for the data you requre to log

```
void receive_can_battery(CAN_frame rx_frame) {
    #ifdef LogToSD
    logData += String(msgString) + " ";
    #endif
}
```