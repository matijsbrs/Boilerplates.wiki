# Proxmox

## Description
is an open-source software server for virtualization management. <br>
It is a hosted Type-2 hypervisor that can run operating systems including Linux and Windows on x64 hardware. It is a Debian-based Linux distribution with a modified Ubuntu LTS kernel and allows deployment and management of virtual machines and containers. Proxmox VE includes a web console and command-line tools, and provides a REST API for third-party tools. Two types of virtualization are supported: container-based with LXC (starting from version 4.0 replacing OpenVZ used in version up to 3.4, included), and full virtualization with KVM.

## LXC containers
To improve efficiency some of the virtual machines are actually LXC Containers. The advantage of the LXC containers is the ability to share the server its resources among the different instances. Most of the time the containers do not need many recourses. <br>
the current layout ensures high performance without the need of large servers. 

### Stuff to think about with LXC
A disadvantage of the LXC approach is the fact that the Kernel of the Server (PVE) needs to handle all the heavy lifting. In some cases this can lead to resource limits. A common issue is the limit of open files. <br>
To fix this problem some settings need to be changed. <br>
see: [Setup proxmox](Proxmox-setup#changing-the-openfile-limits)
