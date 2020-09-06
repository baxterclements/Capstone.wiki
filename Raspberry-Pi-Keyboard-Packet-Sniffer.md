## Overview
The second idea that Baxter and I would want to do as a capstone would be an integrated keyboard sniffer. This would target specific keyboards such as the Logitech K120 (Commonly used in Champlain college). The sniffer itself would be a raspberry pi 0. 

The idea for this project came to me after noticing how small and easy to conceal the raspberry pi 0 is. It would be a great tool for logging and later sharing keystrokes done on a keyboard. 
## Topic Description
Figuring out a way to implant a raspberry pi 0 into a K120. Using it as a passthrough to log all keystrokes while also outputting them to the USB lead to maintain the guise of nothing going on. Then at a designated time, the pi will broadcast its findings via Bluetooth allowing the attacker to simply be nearby to acquire all the keystrokes from the target. Once downloaded the pi will wipe itself and begin the process again. 

# Topic Decomposition
* [Raspberry Pi Keyboard Packet Sniffer Decomposition](https://github.com/baxterclements/Capstone/wiki/Raspberry-Pi-Keyboard-Packet-Sniffer-Decomposition)