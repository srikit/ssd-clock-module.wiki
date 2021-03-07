### Top side

![PCB Top view](images/top-pcb-ids.jpg)

1. _MODE_ button: In edit-mode, use this button to switch between each time component. In the normal clock-mode, use this button to mute or for temporary deactivation of the alarm.

2. _UP_ button: In the normal clock-mode, press this button to toggle between time display modes. At the same clock-mode, long press this button to enter into the time edit-mode. In edit-mode, press this button to increment the value of the active time component. 

3. _DOWN_ button: In the normal clock-mode, press this button to activate or deactivate the alarm. At the same clock-mode, long press this button to enter into the alarm edit-mode. In edit-mode, press this button to decrement the value of the active time component. 

4. Alarm status indicator. This indicator is on when the alarm is in the active state. This indicator is always flashing on alarm edit-mode regardless of the alarm status.

5. Alarm output terminal.

6. SIP socket to attach the seven-segment display module.

7. SIP socket to attach the seven-segment display module.

8. 3V battery connector.

### Bottom side

![PCB Bottom view](images/bottom-pcb-ids.jpg)

9. In-circuit programming port to attach the ST-LINK/V2 USB debugger/programmer. (Refer [Firmware](Firmware) section of this documentation for more details.)

10. Connector to provide 5V DC input.

11. Power source selector: Shunt this jumper between _1 - 2_ to use the 5V DC input provided through the _J101_ (Refer element **10**). To use the 3V battery (Refer element **8**), change this jumper to position _2 - 3_.

12. CR1220 lithium button cell to backup the system time and alarm configuration.