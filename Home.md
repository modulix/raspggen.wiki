# raspggen

I'm trying to publish here all resources needed to build a Gnome on Raspberry Pi3 with systemd enabled using Gentoo.
The last version use ~arm64 architecture (CHOST="aarch64-unknown-linux-gnu") with VC4 enabled.
You're welcome.

## Hardware
<pre>
raspggen ~ # lscpu 
Architecture:          aarch64
Byte Order:            Little Endian
CPU(s):                4
On-line CPU(s) list:   0-3
Thread(s) per core:    1
Core(s) per socket:    4
Socket(s):             1
Model:                 4
CPU max MHz:           900.0000
CPU min MHz:           600.0000
BogoMIPS:              38.40
Flags:                 fp asimd evtstrm crc32
</pre>

<pre>
raspggen ~ # lshw -short
H/W path  Device  Class      Description
========================================
                  system     Raspberry Pi 3 Model B Rev 1.2
/0                bus        Motherboard
/0/0              processor  cpu
/0/1              processor  cpu
/0/2              processor  cpu
/0/3              processor  cpu
/0/4              memory     734MiB System memory
/1        usb1    bus        DWC OTG Controller
/1/1              bus        SMC9514 Hub
/1/1/1            generic    SMSC9512/9514 Fast Ethernet Adapter
/1/1/5            input      USB Receiver
/2        wlan0   network    Wireless interface
/3        eth0    network    Ethernet interface
</pre>



<pre>
raspggen ~ # lsusb
Bus 001 Device 003: ID 0424:ec00 Standard Microsystems Corp. SMSC9512/9514 Fast Ethernet Adapter
Bus 001 Device 002: ID 0424:9514 Standard Microsystems Corp. SMC9514 Hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
</pre>

<pre>
raspggen ~ # free -h
              total        used        free      shared  buff/cache   available
Mem:           915M        822M         11M         40K         81M         76M
Swap:          2.0G        478M        1.5G
</pre>

## Kernel

<pre>
raspggen ~ # uname -a
Linux raspggen 4.10.5-v8+ #2 SMP PREEMPT Fri Mar 24 07:46:15 GMT 2017 aarch64 GNU/Linux
</pre>

### Install kernel sources

<pre>
cd /usr/src
git clone --depth 1 git://github.com/raspberrypi/linux -b rpi-4.10.y github-raspberrypi-linux
ln -snf github-raspberrypi-linux linux
cd linux
make bcmrpi3_defconfig
</pre>

### Configure kernel

<pre>
cd /usr/src/linux
# git pull
make menuconfig
</pre>
To start, you can use this kernel config : [.config](https://github.com/modulix/raspggen/blob/master/kernel.conf)

or get your current one, if available :
<pre>
zcat /proc/config.gz > /usr/src/linux/.config
</pre>
### Compile kernel
<pre>
mount /boot
mkdir /boot/overlays
cd /usr/src/linux
make -j4 Image modules
make modules_install firmware_install
cp arch/arm/boot/Image /boot/kernel8.img
</pre>

### Running kernel
<pre>
raspggen ~ # lsmod
Module                  Size  Used by
brcmfmac              262144  0
brcmutil               20480  1 brcmfmac
vc4                   167936  0
cfg80211              659456  1 brcmfmac
drm_kms_helper        188416  2 vc4
snd_bcm2835            36864  0
drm                   421888  3 vc4,drm_kms_helper
snd_pcm               126976  1 snd_bcm2835
rfkill                 32768  3 cfg80211
snd_timer              36864  1 snd_pcm
syscopyarea            16384  1 drm_kms_helper
sysfillrect            16384  1 drm_kms_helper
sysimgblt              16384  1 drm_kms_helper
fb_sys_fops            16384  1 drm_kms_helper
snd                    98304  3 snd_timer,snd_bcm2835,snd_pcm
uio_pdrv_genirq        16384  0
uio                    24576  1 uio_pdrv_genirq
dm_mod                135168  0
sch_fq_codel           20480  3
ipv6                  458752  30
</pre>
## Systemd
<pre>
raspggen ~ # systemctl list-units -a | grep '[.]service '
... (in progress) ...
</pre>

## Links
* https://github.com/anholt/mesa/wiki/VC4-OpenGL-support (for now we need to USE=-opengl)
* http://www.airspayce.com/mikem/bcm2835/index.html
* https://github.com/sakaki-/gentoo-on-rpi3-64bit
