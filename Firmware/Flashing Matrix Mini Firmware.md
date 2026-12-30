Flashing Matrix Mini Synth Firmware onto ESP32 with [ESPConnect](https://thelastoutpostworkshop.github.io/ESPConnect/)

Follow these steps to flash the Beat Machine firmware onto your ESP32 using the web-based ESPConnect.

Prerequisites
• Computer with Chromium web browser and internet access
• Matrix Mini device and USB cable
• Firmware file (latest xxx.ino.bin) from the [github repo](https://github.com/algomusic/Matrix-Mini

Steps
1. Download the desired Matrix-Mini...ino.bin file from the [repository](https://github.com/algomusic/Matrix-Mini/tree/main/Firmware) to your computer.
2. Open a Chromium browser on your computer and visit the ESPConnect site:
https://thelastoutpostworkshop.github.io/microcontroller_devkit/espconnect/
3. Connect the Matrix Mini to the computer via USB. USB C -> C seems to work best.
4. In ESPConnect tick the ‘Connect’ button and select the port for the Matrix Mini and click
‘connect’ in the popup dialog. ESPConnect should display info about the ESP32 chip.
5. On the left of the ESPConnect site, click ‘Flash Tools’. Scroll down to the ‘Flash Firmware’
section of the page.
7. Drag the Matrix Mini...ino.bin file from your computer onto the Firmware Binary
area of the ESPConnect site.
8. From the ‘Recommended OXsets’ menu select ‘app0 - 0x10000’
9. Click the ‘Flash Firmware’ button, confirm if required, then wait for the firmware to be
uploaded.
10. The Matrix Mini should restart. If not, then disconnect and reconnect the power.
11. If the buttons on the Matrix Mini are unresponsive then press the Reset button on the ESP32.
12. Close the Browser.
