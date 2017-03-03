# raspggen

I'm trying to publish here all resources needed to build a Gnome on Raspberry Pi3 with systemd enabled using Gentoo.

You're welcome.

Warning :
For now, with opengl flag enabled, the system is unstable : many crash and freeze !

(faut croire que c'est une spécialité française la ggen qui passe pas...)

==> I'm still working on a stable configuration with vc4 enabled (means to use gles2 use flag).

## Hardware
<pre>
gentoo ~ # lshw -short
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
gentoo ~ # /opt/vc/bin/vcgencmd measure_temp
temp=49.4'C
</pre>
<pre>
gentoo ~ # /opt/vc/bin/vcgencmd get_config int
arm_freq=900
audio_pwm_mode=1
config_hdmi_boost=5
core_freq=400
desired_osc_freq=0x36ee80
disable_commandline_tags=2
disable_l2cache=1
force_eeprom_read=1
force_pwm_open=1
framebuffer_height=900
framebuffer_ignore_alpha=1
framebuffer_swap=1
framebuffer_width=1440
gpu_freq=300
hdmi_drive=2
hdmi_force_cec_address=65535
hdmi_force_hotplug=1
init_uart_clock=0x2dc6c00
lcd_framerate=60
mask_gpu_interrupt0=1024
mask_gpu_interrupt1=26370
over_voltage_avs=0x16e36
over_voltage_avs_boost=0x16e36
pause_burst_frames=1
program_serial_random=1
sdram_freq=450
temp_limit=85
</pre>
<pre>
gentoo ~ # lsusb
Bus 001 Device 003: ID 0424:ec00 Standard Microsystems Corp. SMSC9512/9514 Fast Ethernet Adapter
Bus 001 Device 002: ID 0424:9514 Standard Microsystems Corp. SMC9514 Hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
</pre>
<pre>
gentoo ~ # free -h
              total        used        free      shared  buff/cache   available
Mem:           734M        496M         20M        2.6M        217M        221M
Swap:          2.0G        151M        1.9G
</pre>
## Kernel
<pre>
gentoo ~ # uname -a
Linux gentoo 4.4.50-v7+ #18 SMP PREEMPT Thu Feb 23 22:31:38 CET 2017 armv7l ARMv7 Processor rev 4 (v7l) BCM2709 GNU/Linux
</pre>

### Install kernel sources
<pre>
cd /usr/src
git clone --depth 1 git://github.com/raspberrypi/linux github-raspberrypi-linux
ln -snf github-raspberrypi-linux linux
cd linux
make bcm2835_defconfig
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
make -j4 zImage modules dtbs
make modules_install dtbs_install
cp arch/arm/boot/dts/*.dtb /boot/
cp arch/arm/boot/dts/overlays/*.dtb* /boot/overlays/
cp arch/arm/boot/dts/overlays/README /boot/overlays/
scripts/mkknlimg arch/arm/boot/zImage /boot/kernel7.img
</pre>

### Running kernel
<pre>
gentoo ~ # lsmod
Module                  Size  Used by
cmac                    2811  2
ecb                     2127  1
rfcomm                 33593  0
joydev                  8731  0
hidp                   13358  0
bnep                   10340  2
hci_uart               17943  1
evdev                  11104  1
hid_logitech_hidpp     10318  0
hid_logitech_dj         9952  0
brcmfmac              185901  0
brcmutil                5725  1 brcmfmac
snd_soc_bcm2835_i2s     6252  0
snd_soc_core          126583  1 snd_soc_bcm2835_i2s
i2c_bcm2708             4834  0
bcm2835_gpiomem         2972  0
snd_pcm_dmaengine       3391  1 snd_soc_core
spi_bcm2835             6678  0
bcm2835_wdt             3225  0
uio_pdrv_genirq         3164  0
uio                     8256  1 uio_pdrv_genirq
sch_fq_codel            8589  2
i2c_dev                 5923  0
vc4                   110648  9
drm_mipi_dsi            8702  1 vc4
drm_kms_helper        100929  2 vc4
cfbfillrect             3443  1 drm_kms_helper
cfbimgblt               3285  1 drm_kms_helper
cfbcopyarea             3009  1 drm_kms_helper
drm                   263326  5 vc4,drm_kms_helper
syscopyarea             2945  1 drm_kms_helper
sysfillrect             3443  1 drm_kms_helper
sysimgblt               2069  1 drm_kms_helper
fb_sys_fops             1309  1 drm_kms_helper
snd_bcm2835            20319  2
snd_pcm                75454  4 snd_bcm2835,snd_soc_core,snd_pcm_dmaengine
snd_timer              18708  1 snd_pcm
snd                    51728  7 snd_bcm2835,snd_soc_core,snd_timer,snd_pcm
mac80211              550969  0
cfg80211              448360  2 brcmfmac,mac80211
btbcm                   5891  1 hci_uart
bluetooth             325899  28 bnep,hidp,btbcm,hci_uart,rfcomm
rfkill                 15930  4 cfg80211,bluetooth
ipv6                  346832  36
</pre>
## Systemd
<pre>
gentoo ~ # systemctl list-units -a | grep '[.]service '
  accounts-daemon.service                                                                                                 loaded    active   running   Accounts Service                                                                         
  alsa-restore.service                                                                                                    loaded    active   exited    Save/Restore Sound Card State                                                            
  alsa-state.service                                                                                                      loaded    inactive dead      Manage Sound Card State (restore and store)                                              
● auditd.service                                                                                                          not-found inactive dead      auditd.service                                                                           
  bluetooth.service                                                                                                       loaded    active   running   Bluetooth service                                                                        
  colord.service                                                                                                          loaded    active   running   Manage, Install and Generate Color Profiles                                              
  dbus.service                                                                                                            loaded    active   running   D-Bus System Message Bus                                                                 
  dhcpcd.service                                                                                                          loaded    active   running   Lightweight DHCP client daemon                                                           
  emergency.service                                                                                                       loaded    inactive dead      Emergency Shell                                                                          
  gentoo-local-raspberry-pi3.service                                                                                      loaded    active   exited    Service for local.d/raspberry-pi3.*                                                      
  getty@tty1.service                                                                                                      loaded    active   running   Getty on tty1                                                                            
  kmod-static-nodes.service                                                                                               loaded    active   exited    Create list of required static device nodes for the current kernel                       
  ldconfig.service                                                                                                        loaded    inactive dead      Rebuild Dynamic Linker Cache                                                             
  lightdm.service                                                                                                         loaded    active   running   Light Display Manager                                                                    
  NetworkManager-wait-online.service                                                                                      loaded    inactive dead      Network Manager Wait Online                                                              
  NetworkManager.service                                                                                                  loaded    active   running   Network Manager                                                                          
  ntpd.service                                                                                                            loaded    active   running   Network Time Service                                                                     
  ntpdate.service                                                                                                         loaded    inactive dead      Set time via NTP using ntpdate                                                           
● plymouth-quit-wait.service                                                                                              not-found inactive dead      plymouth-quit-wait.service                                                               
● plymouth-start.service                                                                                                  not-found inactive dead      plymouth-start.service                                                                   
  polkit.service                                                                                                          loaded    active   running   Authorization Manager                                                                    
  rescue.service                                                                                                          loaded    inactive dead      Rescue Shell                                                                             
  sntp.service                                                                                                            loaded    inactive dead      Set time via SNTP                                                                        
  sshd.service                                                                                                            loaded    active   running   OpenSSH server daemon                                                                    
● syslog.service                                                                                                          not-found inactive dead      syslog.service                                                                           
  systemd-ask-password-console.service                                                                                    loaded    inactive dead      Dispatch Password Requests to Console                                                    
  systemd-ask-password-wall.service                                                                                       loaded    inactive dead      Forward Password Requests to Wall                                                        
  systemd-binfmt.service                                                                                                  loaded    inactive dead      Set Up Additional Binary Formats                                                         
  systemd-firstboot.service                                                                                               loaded    inactive dead      First Boot Wizard                                                                        
  systemd-fsck-root.service                                                                                               loaded    active   exited    File System Check on Root Device                                                         
  systemd-hostnamed.service                                                                                               loaded    inactive dead      Hostname Service                                                                         
  systemd-hwdb-update.service                                                                                             loaded    inactive dead      Rebuild Hardware Database                                                                
  systemd-initctl.service                                                                                                 loaded    inactive dead      /dev/initctl Compatibility Daemon                                                        
  systemd-journal-catalog-update.service                                                                                  loaded    inactive dead      Rebuild Journal Catalog                                                                  
  systemd-journal-flush.service                                                                                           loaded    active   exited    Flush Journal to Persistent Storage                                                      
  systemd-journald.service                                                                                                loaded    active   running   Journal Service                                                                          
  systemd-localed.service                                                                                                 loaded    inactive dead      Locale Service                                                                           
  systemd-logind.service                                                                                                  loaded    active   running   Login Service                                                                            
  systemd-machine-id-commit.service                                                                                       loaded    inactive dead      Commit a transient machine-id on disk                                                    
  systemd-machined.service                                                                                                loaded    inactive dead      Virtual Machine and Container Registration Service                                       
  systemd-modules-load.service                                                                                            loaded    active   exited    Load Kernel Modules                                                                      
  systemd-networkd.service                                                                                                loaded    active   running   Network Service                                                                          
  systemd-random-seed.service                                                                                             loaded    active   exited    Load/Save Random Seed                                                                    
  systemd-remount-fs.service                                                                                              loaded    active   exited    Remount Root and Kernel File Systems                                                     
  systemd-resolved.service                                                                                                loaded    active   running   Network Name Resolution                                                                  
  systemd-rfkill.service                                                                                                  loaded    inactive dead      Load/Save RF Kill Switch Status                                                          
  systemd-sysctl.service                                                                                                  loaded    active   exited    Apply Kernel Variables                                                                   
  systemd-sysusers.service                                                                                                loaded    inactive dead      Create System Users                                                                      
  systemd-timedated.service                                                                                               loaded    inactive dead      Time & Date Service                                                                      
  systemd-timesyncd.service                                                                                               loaded    inactive dead      Network Time Synchronization                                                             
  systemd-tmpfiles-clean.service                                                                                          loaded    inactive dead      Cleanup of Temporary Directories                                                         
  systemd-tmpfiles-setup-dev.service                                                                                      loaded    active   exited    Create Static Device Nodes in /dev                                                       
  systemd-tmpfiles-setup.service                                                                                          loaded    active   exited    Create Volatile Files and Directories                                                    
  systemd-udev-trigger.service                                                                                            loaded    active   exited    udev Coldplug all Devices                                                                
  systemd-udevd.service                                                                                                   loaded    active   running   udev Kernel Device Manager                                                               
  systemd-update-done.service                                                                                             loaded    inactive dead      Update is Completed                                                                      
  systemd-update-utmp.service                                                                                             loaded    active   exited    Update UTMP about System Boot/Shutdown                                                   
  systemd-user-sessions.service                                                                                           loaded    active   exited    Permit User Sessions                                                                     
  systemd-vconsole-setup.service                                                                                          loaded    inactive dead      Setup Virtual Console                                                                    
  udisks2.service                                                                                                         loaded    active   running   Disk Manager                                                                             
  upower.service                                                                                                          loaded    active   running   Daemon for power management                                                              
  user@0.service                                                                                                          loaded    active   running   User Manager for UID 0                                                                   
  user@1000.service                                                                                                       loaded    active   running   User Manager for UID 1000                                                                
  wpa_supplicant.service                                                                                                  loaded    active   running   WPA supplicant                                                                           
</pre>

## Links
* https://github.com/anholt/mesa/wiki/VC4-OpenGL-support (for now we need to USE=-opengl)
* http://www.airspayce.com/mikem/bcm2835/index.html

