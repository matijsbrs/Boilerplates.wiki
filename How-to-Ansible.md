> For this How to it is assumed that 3 ubuntu/debian systems are ready to use. 1 as the ansible host and 2 as remote nodes (node-107,108)
> Both remote hosts have opensshd running and a user admin with password admin2020

# Why Ansible?
* It is free ;-)
* No special tools are required on the remote systems
* Very lightweight
* Highly secure 

## Terms
| Term | Description |
| -------- | -------- |
| Module     | One or more Ansible commands to be executed on the remote host. |
| Task | A single procedure to be completed. |
| Fact | Information from the remote host |
| Role | Used to organize tasks and related files which can be called in a playbook |
| Inventory | file containing all the remote hosts |
| Handler | a task which is called if a notifier is present |
| Tag | A given name for a task. |
| Notifier | Section attributed to a task which calls a handler if the output is changed |


## Installing ansible on Ubuntu / Debian systems
1. Perform an update
```
$ sudo apt update
```

2. Install the software-properties-common package
```
$ sudo apt install software-properties-common
```

3. Install ansible personal package archive
```
$ sudo apt-add-repository ppa:ansible/ansible
```

4. Install ansible
```
$ sudo apt update
$ sudo apt install ansible
```

## Creating a basic inventory

Create a file named: `inventory.yaml` with the following content:

```
---
nodes:
  hosts:
    node-107:
      ansible_host: 172.16.2.195
    node-108:
      ansible_host: 172.16.2.196
      
  vars:
    ansible_ssh_user: "admin"
    ansible_ssh_pass: "admin2020"
    ansible_become_pass: "admin2020"
```

## Setting up a basic configuration

Create a file named: `ansible.cfg` with the following content:
```
[defaults]
inventory = inventory.yaml
host_key_checking = False

```

This tells ansible to use the inventory.yaml file. and to ignore host_key_checking.

## Verifying the inventory
You can display the inventory as Anisble sees it using the ansible-inventory CLI Command.

```
admin@LinuxHost:~/ansible_test$ ansible-inventory --list
{
    "_meta": {
        "hostvars": {
            "node-107": {
                "ansible_become_pass": "admin_pass",
                "ansible_host": "172.16.2.1",
                "ansible_ssh_pass": "admin_pass",
                "ansible_ssh_user": "admin_user"
            },
            "node-108": {
                "ansible_become_pass": "admin_pass",
                "ansible_host": "172.16.2.2",
                "ansible_ssh_pass": "admin_pass",
                "ansible_ssh_user": "admin_user"
            }
        }
    },
    "all": {
        "children": [
            "nodes",
            "ungrouped"
        ]
    },
    "nodes": {
        "hosts": [
            "node-107",
            "node-108"
        ]
    }
}
```


## Performing ad-hoc commands
One of the simplest ways Ansible can be used is by using ad-hoc commands. These can be used when you want to issue some commands on a server or a bunch of servers. Ad-hoc commands are not stored for future uses but represent a fast way to interact with the desired servers.

You can make sure that the hosts are accessible from the ansible server by issuing a ping command on all hosts.

```
admin@LinuxHost:~/ansible_test$ ansible  all -m ping
node-107 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
node-108 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

# Using a Playbook
Ansible playbook's are a set of tasks which are executed and checked.

## Create a simple playbook
start with creating a yaml file containing the playbook we call it 'install-basics.yaml'

```
---
- hosts: nodes
  become: yes
  vars:
    install_arch: "amd64"
  tasks:
    - name: Install base toolset
      apt:
        name: "{{ packages }}"
        state: present
        update_cache: yes
      vars:
        packages:
        - vim
        - tmux
        - git
        - htop
        - curl
  
    - name: Remove unneeded software
      apt:
        name: "{{ packages }}"
        state: absent
      vars:
        packages:
        - nmap
        - fail2ban
        - iptraf-ng
```

This playbook installs vim,tmux,git,htop and curl. 
It also removes nmap,fail2ban and iptraf-ng 

## Running a playbook

When running the playbook, all the hosts in (nodes from the inventory list) will receive the commands to install and remove the given packages.

```
admin@LinuxHost:~/ansible_test$ ansible-playbook install-basics.yaml 

PLAY [nodes] ********************************************************************************************

TASK [Gathering Facts] **********************************************************************************
ok: [node-107]
ok: [node-108]

TASK [Install base toolset] *****************************************************************************
ok: [node-107]
ok: [node-108]

TASK [Remove unneeded software] **************************************************************************
ok: [node-107]
ok: [node-108]

PLAY RECAP **********************************************************************************************
node-107       : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
node-108       : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```

All the tasks where successfully executed on all hosts. 



