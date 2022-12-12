# Ip Routing in docker (internal to the container)
How to connect a docker container with a VPN (wireguard in docker)?
In this example the wireguard container has a the (docker-network) ip: _172.1.1.250_. The wireguard network is: _10.6.0.0/24_

## VPN integration
Using docker is ideal for this purpose. It allows for internal networks to be linked. 
First set up an instance of wireguard on the docker (other how to)
Then we'll add a route to the specific vpn container from the container which needs access to the VPN network.

## Using ip route to: Guacamole -> Wireguard -> Remote host
Connecting Guacamole to the remote host is quite easy. 
Using the `ip route` command on the base image. 

When changing network settings in a container the `--privileged` argument must by used. 
Assuming the wireguard server is on the same (docker-)network as guacamole and the ipaddress of the wireguard container is `172.1.1.250` 
using the following command:

```
$ docker exec -it --privileged guacamole ip route add 10.6.0.0/24 via 172.1.1.250
```

The route will be added to the running container and connections to the devices on the vpn network can be made. 
It is nice from a security perspective that the 'unencrypted' payload never leaves the server. it stays in the virtual Docker networks.

## ip route add
The `ip route add` command is quite easy to understand. <br>
To simply add a route to a network use: `sudo ip route add [target network]/[subnet] via [ip of gateway]`<br>
After this the route is added until reboot. 

## Automating the proces
I'm not quite sure yet on how to do this, it will be added in the future.

# Ip Routing _without_ the 'ip route' command
Some containers do not support the ip route command. In this case an other trick is needed. This can be done by running ip route on the docker host computer. With the use of the netns command. This allows to use a network namespace. 
see: [netsh manual](https://man7.org/linux/man-pages/man8/ip-netns.8.html)

## Using netns to: Guacamole -> Wireguard -> Remotehost 
This route is a bit more complex:
1. Find the pid of the Guacamole container
2. Create a netns directory
3. Link the container to the folder
4. Add the route
5. Remove the link / Cleanup

In commands this boils down to:
```
Step #1
$ pid=`docker inspect -f '{{.State.Pid}}' guacd`

Step #2
$ mkdir -p /var/run/netns

Step #3
$ ln -s /proc/$pid/ns/net /var/run/netns/$pid

Step #4
$ ip netns exec $pid ip route add 10.6.0.0/24  via 172.1.1.250

Step #5
$ rm /var/run/netns/$pid
```

The cleanup is highly recommended. As long as the container active / running the folder isn't needed. And the on a restart the pid will change. And the scripts needs to be run again.
