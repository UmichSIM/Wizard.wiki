# Racing Wheel on Linux

## Connecting to G920 model
### Identifying
```shell
$ lsusb
Bus 001 Device 011: ID 046d:c262 Logitech, Inc. G920 Driving Force Racing Wheel
```
If no such device, check for connection issue.

### Checking for input devices
+ Remember the Handlers for later use
+ If no such device, make sure to install the `usb-modeswitch` package.
```shell
$ cat /proc/bus/input/devices
I: Bus=0003 Vendor=046d Product=c262 Version=0111
N: Name="Logitech G920 Driving Force Racing Wheel"
P: Phys=usb-0000:00:14.0-1/input0
S: Sysfs=/devices/pci0000:00/0000:00:14.0/usb1/1-1/1-1:1.0/0003:046D:C262.000A/input/input28
U: Uniq=000092d9de1523b9
H: Handlers=event7 js0
B: PROP=0
B: EV=20001b
B: KEY=3 0 0 0 0 0 0 ffff00000000 0 0 0 0
B: ABS=30027
B: MSC=10
B: FF=31f2f0000 0
```

### Testing
+ Use the event number shown in the previous secion
```shell
$ ffcfstress -d /dev/input/event15

        position                   center                     force
<-----------|***********+ <-----------|***********> <----------+|----------->
```
+ GUI tool oversteer available

## References
* https://wiki.archlinux.org/title/Logitech_Racing_Wheel - ArchWiki on Racing wheel
* https://github.com/carla-simulator/carla/issues/88 - Discussion on using steering wheel in carla

## EvDev
* https://python-evdev.readthedocs.io/en/latest/ - Introduction to EvDev
* https://github.com/damascenodiego/scenario_runner-
v095/blob/scenario_ui_merged/manual_control_steeringwheel.py - enable force feedback
* https://www.kernel.org/doc/html/latest/input/ff.html - Intro to FF devices using Linux.
* It would likely be good to read more of the Linux kernel documentation for information about 
both force feedback and joystick inputs generally.

## [new-lg4ff](https://github.com/berarma/new-lg4ff)
+ works with G27 model (test with G29)
## [oversteer](https://github.com/berarma/oversteer)
+ a gui configuration tool

# Automatic Control Transfer
## CARLA Sensors
* Collision Sensor - hit another object
* Lane Invasion Sensor - crossed a lane line
* GNSS Sensor - Lat and long
* IMU Sensor - acceleration values