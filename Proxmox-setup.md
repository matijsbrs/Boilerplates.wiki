# Setting up Proxmox
The beginning of the year I had to install a Proxmox server. In the pursuit of efficiency the decision was made to prefer LXC Containers over 'true' VM's 
This worked out great, with exceptional performance. <br>
The only problem I ran into was the open file limits. This wiki page describes a way to overcome the issue. 

## Changing the openfile limits
To fix the openfiles limit issue on the physical host (the pve) do:<br>

1. Add to */etc/sysctl.conf*:
    ```
    fs.inotify.max_queued_events = 1048576
    fs.inotify.max_user_instances = 1048576
    fs.inotify.max_user_watches = 1048576
    vm.max_map_count = 262144
    ```
2. Add to */etc/security/limits.conf*:
    ```
    *       soft    nofile  1048576 unset
    *       hard    nofile  1048576 unset
    root    soft    nofile  1048576 unset
    root    hard    nofile  1048576 unset
    *       soft    memlock 1048576 unset
    *       hard    memlock 1048576 unset
    ```
3. For the container which needs the upgrade/change in limits do:
    ```
    add to /etc/pve/lxc/[containerID].conf
    lxc.prlimit.nofile: 30000
    ```
5. Reboot the physical host.
6. Check to see if the change worked:
    ```
    root@pve:~# ulimit -aS
    real-time non-blocking time  (microseconds, -R) unlimited
    core file size              (blocks, -c) 0
    data seg size               (kbytes, -d) unlimited
    scheduling priority                 (-e) 0
    file size                   (blocks, -f) unlimited
    pending signals                     (-i) 321686
    max locked memory           (kbytes, -l) 10302566
    max memory size             (kbytes, -m) unlimited
    open files                          (-n) 1048576 <- Excellent! this was 1024
    pipe size                (512 bytes, -p) 8
    POSIX message queues         (bytes, -q) 819200
    real-time priority                  (-r) 0
    stack size                  (kbytes, -s) 8192
    cpu time                   (seconds, -t) unlimited
    max user processes                  (-u) 321686
    virtual memory              (kbytes, -v) unlimited
    file locks                          (-x) unlimited
    ```