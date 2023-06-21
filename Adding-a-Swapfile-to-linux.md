# Adding a swapfile to your running Linux instance

## Why?

Well I ran into an issue at work. Whilst upgrading the software of a Siemens Sitmatic iot2050. I wrote a script to convert some XML files. As the script was quite the quick and dirty approach and the XML file was large. it gobbled up the remaining RAM of the unit. 

At the moment I had no other option than do the quick fix of adding a swapfile (which isn't default on a simatic iot2050)

The following 5 steps bought my the extra time I needed to fix the underlaying memory issues. 

## Steps

You can add swap space in Linux by creating a swap file or a swap partition. Here are the steps to create a swap file:

1. Create a file of certain size using dd command as shown below:

`sudo dd if=/dev/zero of=/swapfile bs=1024 count=1048576`

This will create a 1GB swap file.

2. Change permission of the File:

`sudo chmod 600 /swapfile`

3. Create a swap filesystem:

`sudo mkswap /swapfile`

4. Provide an entry in /etc/fstab:

`echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab`

5. Enable swap space in Linux using swapon command:

`sudo swapon /swapfile`

You are now done! The swapfile is added and you'll now have 1024 Mb Swapspace.