# Improving the Reliability of RaspberryPi for Server Systems

Release 1.0

generally a RaspberryPi is not very reliable to be used for running 24/7 server systems.
the prime reason why a RaspberryPi unexpectedly crashes is most likely a corrupted sdcard.
this article suggests a solution to improve the reliability of a RaspberryPi and make it feasible to run high availability 24/7 systems like internet-webserver, monitoring-server, firewall-server, dns-server, honeypot-server and so on.



## Description

low power consumption and the low prices make RaspberryPi's a reasonable choice for letting run tiny 24/7 systems in home networks.

each time data is written to sdcard, the health of the filesystem is continuously degrading.
at some point the sdcard is prone to kill the filesystem, so the entire RaspberryPi-OS crashes and precious data is gone.

however, to have a RaspberryPi which runs stable and reliable for a long time period, any writing to sdcard must be blocked, or at least reduced to an absolute minimum.

to setup a robust and reliable system using a RaspberryPi, system redundancy, regular data backup procedures and system hardening should be considered as well.


## Getting Started

the following commands apply to RaspberryPi-OS and aim to reduce any writings to sdcard.

before continuing, it is recommended to save your precious data on your RaspberryPi to another media.
follow these instructions carefully at your own risk.


## Dependencies

the following RaspberryPi-OS version has been used:
```
> uname -a
Linux hostname 6.1.21-v8+ #1642 SMP PREEMPT Mon Apr  3 17:24:16 BST 2023 aarch64 GNU/Linux
```

in this article only standard linux commands are used, so there is a good chance that this solution may work for other versions of RaspberryPi-OS as well.



## Installing

no additional software or packages need to be installed.
all linux commands used in this article are part of the standard installation of RaspberryPi-OS.


### check the current status of the filesystem
```
> su
> df -h
Filesystem      Size  Used Avail Use% Mounted on
udev             50M     0   50M   0% /dev
tmpfs            35M  2.2M   33M   7% /run
/dev/mmcblk0p2   29G  1.5G   26G   6% /
tmpfs            88M     0   88M   0% /dev/shm
tmpfs           5.0M  8.0K  5.0M   1% /run/lock
/dev/mmcblk0p1  510M  100M  411M  20% /boot/firmware
tmpfs            18M     0   18M   0% /run/user/1000
```

the mount point '/' refers to sdcard memory and needs to be checked closely for write-protection considerations.
all mount points with filesystem 'tmpfs' refer to volatile memory and can be ignored for write-protection considerations.
the mount point '/boot/firmware' resides in a separate write-protected partition. its system files cannot be used.



### search for modified files on sdcard
search for files which have been recently changed on sdcard.

the following commands searches for files which have been modified since the timestamp of file 'timestampfile'.
some directories in volatile memory have been excluded:
```
> su
> touch -d '2026-12-01 10:15:00' timestampfile
> find / -maxdepth 5 ! -path '*/media/*' ! -path '*/sys/*' ! -path '*/proc/*' ! -path '*/run/*' -type f -newer timestampfile -print
/etc/fake-hwclock.data
/var/log/vsftpd.log
/var/log/lastlog
/var/log/wtmp
/var/lib/systemd/timesync/clock
...
```

use the result to identify files to be relocated from sdcard.

for example, the files in "/var/log/" and "/var/tmp/" are going to be relocated to volatile memory.



### relocate write-intensive directories to volatile memory

relocate the directory "/var/log" and "/var/tmp" from sdcard-memory to volatile memory:
```
> su
> vi /etc/fstab
...
tmpfs /var/log tmpfs defaults,noatime,nosuid,size=16m 0 0
tmpfs /var/tmp tmpfs nodev,nosuid,size=60M 0 0
...
> reboot
```

### check the filesystem.
```
> su
> df -h
Filesystem      Size  Used Avail Use% Mounted on
udev             50M     0   50M   0% /dev
tmpfs            35M  2.2M   33M   7% /run
/dev/mmcblk0p2   29G  1.5G   26G   6% /
tmpfs            88M     0   88M   0% /dev/shm
tmpfs           5.0M  8.0K  5.0M   1% /run/lock
tmpfs            16M  1.5M   15M   9% /var/log
tmpfs            60M     0   60M   0% /var/tmp
/dev/mmcblk0p1  510M  100M  411M  20% /boot/firmware
tmpfs            18M     0   18M   0% /run/user/1000
```

note:
after reboot, all data in directory "/var/log" and "/var/tmp" is gone.




### eliminate all sdcard killers on RaspberryPi

to eliminate potential sdcard killers on the RaspberryPi:
* identify applications writing to sdcard and elaborate individual solutions to prevent it.
* make sure the size of program memory fits during runtime under system load, to prevent any usage of swap space.
* remove swap space from the filesystem.
* relocate write-intensive log-files to volatile memory.
* relocate data-files to external memory (e. g. to a mounted USB drive).
* identify and remove obsolete running processes and applications (system hardening).


### remove the swap space from the filesystem

to avoid writings to sdcard the swap space of the filesystem needs to be removed.
the swap space is used, if a running application exceeds the usage of available program memory.
the swap space is therefore a slow "emergency memory" which prevents the system from crashing if the program memory is insufficient.
the use of swap space indicates something goes wrong and as a result the performance of the entire system goes down.
a stable, healthy running system never uses swap space.
before removing the swap space, a healthy running system is mandatory.

check if the swap space has been used within the filesystem:
```
> su
> free -k
              total        used        free      shared  buff/cache   available
Mem:          751568      252108      283068        4768      216392      437224
Swap:              0           0           0
```

a stable, healthy running systems never uses swap space.
ensure no swap has been used.

in case the systen has used swap space:
* elaborate if memory allocation for some applications can be reduced somehow.
* reduce the number of running applications on RaspberryPi.
* reduce the number of running processes on RaspberryPi.
* extend the program memory (not applicable for regular RaspberryPi's).



### remove the swap space from the filesystem on RaspberryPi-OS older than “trixie”
```
> su
> dphys-swapfile swapoff
> dphys-swapfile uninstall
> update-rc.d dphys-swapfile remove
> apt purge dphys-swapfile --yes
> apt autoremove –yes
> reboot
```

### remove the swap space from a filesystem on RaspberryPi-OS “trixie” or newer
```
> su
> vi /etc/rpi/swap.conf
…
[File]
FixedSizeMiB=0
…
[Zram]
FixedSizeMiB=0
…

restart RaspberryPi:
> reboot

check the file system settings (example):
> free -k
              total        used        free      shared  buff/cache   available
Mem:          751568      252108      283068        4768      216392      437224
Swap:              0           0           0
```




### mount external memory to the filesystem for dynamic data repository

example how to setup auto-mount an external usb-drive to the filesystem:
```
> su
> blkid
...
/dev/sda: UUID="6BD8-CF68" BLOCK_SIZE="512" TYPE="exfat"
...
> vi /etc/fstab
...
UUID=6BD8-CF68 /media/usb1 vfat rw,user,exec,umask=000 0 0
...
> reboot
```

check the filesystem
```
> su
> df -h
Filesystem      Size  Used Avail Use% Mounted on
udev             50M     0   50M   0% /dev
tmpfs            35M  2.2M   33M   7% /run
/dev/mmcblk0p2   29G  1.5G   26G   6% /
tmpfs            88M     0   88M   0% /dev/shm
tmpfs           5.0M  8.0K  5.0M   1% /run/lock
tmpfs            16M  1.5M   15M   9% /var/log
tmpfs            60M     0   60M   0% /var/tmp
/dev/mmcblk0p1  510M  100M  411M  20% /boot/firmware
/dev/sda1        30G  1.1G   29G   4% /media/usb1
tmpfs            18M     0   18M   0% /run/user/1000
```

result:
the mount point '/media/usb1' refers to an external memory and can be ignored for further write-protection considerations.



### the command 'chattr'

in Linux the user 'root' always has write access to files and directories.
however, the command 'chattr' enables or disables the write-access to directories and files during runtime for all users without changing any file attributes!


### advantages of using "chattr" to restrict write-access to files and directories
* the write-access applies to all users, including 'root'.
* the write-access can be enabled and disabled during runtime by user 'root.
* the write-access is used to individual files and directories.
* the attributes of directories and files stay untouched. 


### cleanup the filesystem
consider to cleanup the filesystem before setting up the write-protection on sdcard.
* remove all trash files from the filesystem.
* remove applications from the filesystem which are obsolete.



### enable write-protection for directories and files on sdcard
write-protect directories and files on sdcard using the command "chattr".
the argument "-not -type l" excludes symlinks during the search.

commands to set the write-protection of directories and files on sdcard:
```
> su
> find /opt -not -type l -exec chattr +i {} \;
> find /etc -not -type l -exec chattr +i {} \;
> find /root -not -type l -exec chattr +i {} \;
> find /home -not -type l -exec chattr +i {} \;
> find /usr -not -type l -exec chattr +i {} \;
> find /srv -not -type l -exec chattr +i {} \;
> find /mnt -not -type l -exec chattr +i {} \;
> find /bigbuffer -not -type l -exec chattr +i {} \;
```

some system files and symlinks cannot be set with "chattr".
if error messages popping up, analyse the source of trouble using the following commands:
```
> ls -l /path/to/file
...
> df -T /path/to/file
...
```

verify the write-protection (example):
```
> su
> touch /opt/dummyfile
touch: setting times of '/opt/dummyfile': No such file or directory
...
```


### disable the write-protection (fallback)
the user 'root' can suspend the writing protection of directories and files on the filesystem any time.

the following commands suspend the write-protection of directories and files:
```
> su
> find /opt -not -type l -exec chattr -i {} \;
> find /etc -not -type l -exec chattr -i {} \;
> find /root -not -type l -exec chattr -i {} \;
> find /home -not -type l -exec chattr -i {} \;
> find /usr -not -type l -exec chattr -i {} \;
> find /srv -not -type l -exec chattr -i {} \;
> find /mnt -not -type l -exec chattr -i {} \;
> find /bigbuffer -not -type l -exec chattr -i {} \;
```

## restart RaspberryPi:
```
> reboot
...
```

check if the write-protection of the sdcard is active
and all applications are running properly.
```
> su
> free -k
> df -h
> ls -l /var/log
> ps -ef
...
```


## final result after activating the write protection

* writing to sdcard is restricted for all directories and files used by 'chattr'.
* all log files reside in volatile memory. 
* all dynamic repositories reside in external memory.
* the system should now run reliable over a long time period and fits for 24/7 applications.
* some applications on RaspberryPi may noticeably running faster.
* the filesystem is well protected against harmful attacs.
* the system shows an improved resistance against power loss.


## Author

G. Schmitt


## Version History

* 1.0
    * initial release


## Acknowledgments

My Inspiration:
* the linux command "chattr".


