# Microsoft (r) Windows Subsystem for Linux 2 (WSL2)
Running Linux and windows side by side through high level virtualization.

## Installing WSL2 - Windows 10
Make sure you've upgraded to the latest version.
Start a command prompt as Administrator
type the following command to install WSL

```
C:\> wsl --install
```
Restart your computer.
You now have WSL installed. 

## Installing with a specific distro
Start a command prompt as Administrator
you can list all available distro's using the following command:
```
C:\> wsl --list --online
The following is a list of valid distributions that can be installed.
Install using 'wsl --install -d <Distro>'.

NAME            FRIENDLY NAME
Ubuntu          Ubuntu
Debian          Debian GNU/Linux
kali-linux      Kali Linux Rolling
openSUSE-42     openSUSE Leap 42
SLES-12         SUSE Linux Enterprise Server v12
Ubuntu-16.04    Ubuntu 16.04 LTS
Ubuntu-18.04    Ubuntu 18.04 LTS
Ubuntu-20.04    Ubuntu 20.04 LTS

```
Install using:
```
C:\> wsl --install -d <Distro>
```
Follow the steps for setting up a username and password.
You've now installed your distro.

## Checking your version
You can check your version.
Start a command prompt as Administrator
```
C:\> wsl --status
Default Distribution: Ubuntu-20.04
Default Version: 2

```

## Updating WSL manually 
Start a command prompt as Administrator
```
C:\> wsl --update
```

## Updating The linux distro (ubuntu)
Start WSL by typeing 'wsl' after pressing the windows button. 
make sure you selected the wsl application (Tux logo).

First you need to update the package repository using the following command
```
$ sudo apt-get update
[sudo] password for matijs:
Hit:1 http://archive.ubuntu.com/ubuntu focal InRelease
Get:2 http://security.ubuntu.com/ubuntu focal-security InRelease [114 kB]
Get:3 http://archive.ubuntu.com/ubuntu focal-updates InRelease [114 kB]
Get:4 http://archive.ubuntu.com/ubuntu focal-backports InRelease [108 kB]
Get:5 http://security.ubuntu.com/ubuntu focal-security/main amd64 Packages [1785 kB]
Get:6 http://archive.ubuntu.com/ubuntu focal-updates/main amd64 Packages [2158 kB]
Get:7 http://security.ubuntu.com/ubuntu focal-security/restricted amd64 Packages [1241 kB]
Get:8 http://security.ubuntu.com/ubuntu focal-security/universe amd64 Packages [740 kB]
Get:9 http://security.ubuntu.com/ubuntu focal-security/universe Translation-en [136 kB]
Fetched 6396 kB in 2s (3167 kB/s)
Reading package lists... Done
$
```

Now you can upgrade if needed.
using the apt-get upgrade -y command. 
the option -y tells apt to automatically say yes if more machages need to be installed. 

```
$ sudo apt-get upgrade -y
Reading package lists... Done
Building dependency tree
Reading state information... Done
Calculating upgrade... Done
The following package was automatically installed and is no longer required:
  libfwupdplugin1
Use 'sudo apt autoremove' to remove it.
The following packages will be upgraded:
  zlib1g
1 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
1 standard LTS security update
Need to get 54.2 kB of archives.
After this operation, 1024 B of additional disk space will be used.
Get:1 http://archive.ubuntu.com/ubuntu focal-updates/main amd64 zlib1g amd64 1:1.2.11.dfsg-2ubuntu1.5 [54.2 kB]
Fetched 54.2 kB in 0s (384 kB/s)
(Reading database ... 33346 files and directories currently installed.)
Preparing to unpack .../zlib1g_1%3a1.2.11.dfsg-2ubuntu1.5_amd64.deb ...
Unpacking zlib1g:amd64 (1:1.2.11.dfsg-2ubuntu1.5) over (1:1.2.11.dfsg-2ubuntu1.4) ...
Setting up zlib1g:amd64 (1:1.2.11.dfsg-2ubuntu1.5) ...
Processing triggers for libc-bin (2.31-0ubuntu9.9) ...
$
```

## Attaching external USB devices to WSL2
To be able to attach an external USB device to WSL2 a program is needed.
The tool is free and opensource and made by 'Frans van Dorsselaer' called usbipd-win [github.com/dorssel](https://github.com/dorssel/usbipd-win)

### Installing usbipd-win
Installing it is quite simple using the Windows Package Manager eg. the 'winget' command. 
start a Powershell as Administrator. 

```
PS C:\> winget install usbipd
Found usbipd-win [dorssel.usbipd-win] Version 2.4.1
This application is licensed to you by its owner.
Microsoft is not responsible for, nor does it grant any licenses to, third-party packages.
Downloading https://github.com/dorssel/usbipd-win/releases/download/v2.4.1/usbipd-win_2.4.1.msi
  ██████████████████████████████  9.99 MB / 9.99 MB
Successfully verified installer hash
Starting package install...
Successfully installed
PS C:\>
```

Now your distro needs to updated to the latest version. (see above to do this)
By default WSL2 doesn't support usbipd the full story on how to install it can be found on [Dorsselaer's github](https://github.com/dorssel/usbipd-win/wiki/WSL-support)

The short version is as follows:
open a WSL Window

```
$ sudo apt install linux-tools-virtual hwdata
$ sudo update-alternatives --install /usr/local/bin/usbip usbip `ls /usr/lib/linux-tools/*/usbip | tail -n1` 20
```

After installing / upgrading packages you might have to run `sudo update-alternatives` again to re-enable the usbip command. 

### Attaching a device
This is now quite easy. 
Simply open a Powershell as administrator and list the devices using the following command:

```
PS C:\> usbipd wsl list
BUSID  VID:PID    DEVICE                                                        STATE
1-1    0c45:6340  Trust Webcam                                                  Not attached
1-2    0bda:2838  RTL2838UHIDIR                                                 Not attached
1-4    4c4a:4155  USB Mass Storage Device, MICUSB1, USB Input Device            Not attached
1-5    2357:0604  TP-Link Bluetooth 5.0 USB Adapter                             Not attached
1-7    1a86:7523  USB-SERIAL CH340 (COM9)                                       Not attached
1-11   046d:c01b  USB Input Device                                              Not attached
1-12   045e:00dd  USB Input Device                                              Not attached
1-18   0bda:0321  Realtek USB 3.0 Card Reader                                   Not attached

PS C:\>
```

Say for example we want to connect a Wemos D1 (which is the USB-SERIAL CH340 (COM9) device) to the WSL for development. 
You can simply 'attach' it with the following command. 

```
PS C:\> usbipd wsl attach --busid 1-7
PS C:\>
```

You will hear the windows USB disconnect sound after it is attached to your WSL session.
use the list command to check:

```
PS C:\> usbipd wsl list
BUSID  VID:PID    DEVICE                                                        STATE
1-1    0c45:6340  Trust Webcam                                                  Not attached
1-2    0bda:2838  RTL2838UHIDIR                                                 Not attached
1-4    4c4a:4155  USB Mass Storage Device, MICUSB1, USB Input Device            Not attached
1-5    2357:0604  TP-Link Bluetooth 5.0 USB Adapter                             Not attached
1-7    1a86:7523  USB-SERIAL CH340 (COM9)                                       Attached - Ubuntu-20.04
1-11   046d:c01b  USB Input Device                                              Not attached
1-12   045e:00dd  USB Input Device                                              Not attached
1-18   0bda:0321  Realtek USB 3.0 Card Reader                                   Not attached

PS C:\>
```

To see the device in your Linux distro use the dmesg command:

```
$ dmesg
[13.784281] usb 1-1: new full-speed USB device number 13 using vhci_hcd
[13.864373] vhci_hcd: vhci_device speed not set
[13.934368] usb 1-1: SetAddress Request (13) to port 0
[13.968257] usb 1-1: New USB device found, idVendor=1a86, idProduct=7523, bcdDevice= 2.54
[13.968259] usb 1-1: New USB device strings: Mfr=0, Product=2, SerialNumber=0
[13.968261] usb 1-1: Product: USB2.0-Ser!
[13.971430] ch341 1-1:1.0: ch341-uart converter detected
[13.975613] ch341-uart ttyUSB0: break control not supported, using simulated break
[13.975740] usb 1-1: ch341-uart converter now attached to ttyUSB0
$
```

The ch341-uart is now attached to ttyUSB0
When you want to use it, superuser rights are needed. When using for example platformio this is quite the hassle. 

If you need the device to have user rights a single time, a simple command can be used:
```
$ sudo chmod a+rw /dev/ttyUSB0
```
This sets read and write rights for all on the device. 



This can be fixed. see: *Setting up udev*

### Setting up udev
To change the rights to the attached USB device we need to make some changes to the udev settings. 
First we need to create a new file `/etc/udev/rules.d/50-udev.rules` 

```
$ sudo apt install udev -y
$ sudo vim /etc/udev/rules.d/50-udev.rules
```

Add the following line: (start insert mode first by pressing `i`)
```
KERNEL=="ttyUSB[0-9]*",SYMLINK+="USB%n",GROUP="dialout",MODE="0660"
```
And press `[ESC] :wq` to write the file and quit vim. 

Now we need the add a wsl.conf file

```
$ sudo vim /etc/wsl.conf
# Set the user when launching a distribution with WSL.
[user]
default = matijs

# Set a command to run when a new WSL instance launches. This example starts the Docker container service.
[boot]
command = "service udev start"
```
And press `[ESC] :wq` to write the file and quit vim. 


The next step is a bit more complex. we need to start udev at boot of the WSL.
when using Windows 11 this is quite simple the \[boot] command in the wsl.conf will be automatically executed. 

Windows 10 doesn't support this option. So we need to do this manually with the following command:

```
PS C:\> wsl ~ -u root -d Ubuntu-20.04 -e sh -c "service udev restart"
```

For now I don't know of a nicer way of doing this than creating a shortcut to the command above. 
You can also add a `basic task` with the _task schedular_ to start the command when windows starts.

Now it is time to start wsl in with the correct settings. 
You can shutdown all your wsl instances using the following command:

```
PS C:\> wsl --shutdown
```
Wait a couple of seconds for the WSL to shutdown.

Start WSL using the shurtcut you've created.
> Note that the shortcut will 'open' and 'close' this is becouse it only
> runs: service udev restart in order to start the udev service

Now the WSL is started in the background.

You can now attach your device [How to attach](How-to-WSL2#attaching-a-device)

To open a terminal you can just press the windows key and type `wsl.exe` and press enter 
the terminal will open and you are ready to go! 

Now when a ttyUSB* device is connected a SYMLINK is made to USB* and the rights to the device will be rw for root and rw for all users in the dialout group. By default the user created during the distro install off Ubuntu has dialout rights. 

## Advanched config
Microsoft has an article about configuring the wsl. 
More indepth settings can be found here. 
[learn.microsoft.com](https://learn.microsoft.com/en-us/windows/wsl/wsl-config#wslconfig)

## Access the WSL filesystem from Windows
You can not only access the windows filesystem from within the WSL the linux filesystem can also be
accessed from windows.

Just open an Explorer and type `\\wsl$\` in the address bar. 

You can now explore the filesystem.



