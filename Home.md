####Arch

![](http://canbus.pl/stuff/dm-relay.png)

####How to build

NOTE: Be sure to have kernel headers installed !

Clone project:
git clone git://gitorious.org/dm_relay/dm_relay.git dm_relay
cd dm_relay

Build:
cd kernel
make
Setup

Simple setup script has been created ->setup.sh

It shows how to deal with this driver (showing only important lines).
for beep command:
modprobe pcspkr
copy udev rules:
cp etc/udev/rules.d/10-local.rules /etc/udev/rules.d/10-local.rules
reload rules:
udevadm control --reload-rules
load the module:
insmod ./kernel/dm-relay.ko
create an "relaydisk" that will go to sleep after 10s of inactivity and will be woken up after 6s after any drive access:
echo "0 blockdev --getsize $1 relay $1 10000 6000" | dmsetup create relaydisk

mount the newly created disk on your favourite place and have fun :)
mount /dev/mapper/relaydisk /mnt

####Usage:
./setup /dev/disk/by-uuid/12345678
NOTE: It's important to setup the disk with UUID name.
Test

For x86 PC host, a "beep" sound can be heard when the device is(should be) put to sleep/woken up.

For the embedded system please put proper command in udev rules file before coping it to the system /etc
Eg Scripts that control gpio pin.
disk_on.sh -> [echo 1 > /sys/class/gpio/gpio100/value - to turn on the device]
disk_off.sh -> [echo 0 > /sys/class/gpio/gpio100/value - to turn off the device]

