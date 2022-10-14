# Useful tool: evtest


Check in#  system hid path example
(terminal) cd /sys/bus/hid/devices
(terminal) ls -l
You might be able to see : 
lrwxrwxrwx 1 root root 0 Feb 19 03:50 0003:2575:FFF2.0004 -> ../../../devices/platform/fe3c0000.usb/usb1/1-1/1-1.1/1-1.1:1.0/0003:2575:FFF2.0004
lrwxrwxrwx 1 root root 0 Feb 19 03:50 0018:2575:7400.0003 -> ../../../devices/platform/ff110000.i2c/i2c-1/1-002c/0018:2575:7400.0003
Note: the symbolic link format is Bus:Vid:Pid.SerialNumberInSystem, Bus Define in linux/input.h USB is 0x03 and I2C is 0x18
(terminal) cd 0018\:2575\:7400.0003
(terminal) cat uevent
You might be able to see :
DRIVER=hid-multitouch
HID_ID=0018:00002575:00007400
HID_NAME=hid 2575:7400
HID_PHYS=1-002c
HID_UNIQ=
MODALIAS=hid:b0018g0004v00002575p00007400
get HID_PHYS
(terminal) cd /sys/bus/i2c/devices/1-002c
(terminal) cat uevent
You might be able to see :
DRIVER=i2c_hid
OF_NAME=ts
OF_FULLNAME=/i2c@ff110000/ts@2c
OF_COMPATIBLE_0=wdt,hid
OF_COMPATIBLE_N=1
MODALIAS=i2c:hid



 