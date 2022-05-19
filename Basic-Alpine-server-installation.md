# Setup Alpine v3.15 

Recently I needed to install a Virtual machine for work with the sole purpose of running docker. 
Normally my go to OS is a slim install of Ubuntu Server. This time I took an other approach. Alpine Linux.
I use Alpine quite often in the containers I use. As it only uses 8 Mb! And more and more started to appreciate the Small Simple and Secure standpoint. 

## Server installation
Installing Alpine on Hyper-V turnout to be super easy and amazingly quick. 
Added a new user (admin) and setup sudo

`alpine-srv:~# adduser -D --home /home/admin/ --shell /bin/ash admin`
`alpine-srv:~# apk add sudo`
`alpine-srv:~# echo '%wheel ALL=(ALL) ALL' > /etc/sudoers.d/wheel`
`alpine-srv:~# adduser admin wheel`

## Preparations for use with Ansible
I more and more prefer automated systems management. So nowadays I try to write an Ansible playbook every time I know I need to the procedure an other time again.

For Ansible to work properly python needs to be installed.

`alpine-srv:~# apk add python3

Easy as that.

