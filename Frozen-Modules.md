Importing modules from `/lib` is slow and needs a large block of RAM. To improve importing speed and save RAM, Modules can be compiled into a CircuitPython firmware. The frozen modules in the firmware of the M60 keyboard are:

+ [adafruit_ble](https://github.com/adafruit/Adafruit_CircuitPython_BLE)
+ `PYKB`, renamed from [keyboard](https://github.com/makerdiary/python-keyboard/tree/main/keyboard)

If a frozen module and a module in `/lib` have the same name , the frozen module will be used.
