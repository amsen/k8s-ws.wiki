Each of the nodes needs to be locked up to use a static IP address. I will only configure the ethernet configuration.

* Get your ethernet interface name `ip address show`

    ```
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
        inet 127.0.0.1/8 scope host lo
           valid_lft forever preferred_lft forever
        inet6 ::1/128 scope host
           valid_lft forever preferred_lft forever
    2: enp0s31f6: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
        link/ether 00:68:eb:62:4e:af brd ff:ff:ff:ff:ff:ff
        inet 192.168.1.17/24 brd 192.168.1.255 scope global enp0s31f6
           valid_lft forever preferred_lft forever
        inet6 fe80::268:ebff:fe62:4eaf/64 scope link
           valid_lft forever preferred_lft forever
    3: wlp58s0: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN group default qlen 1000
        link/ether 94:e6:f7:2c:71:8a brd ff:ff:ff:ff:ff:ff
    ```
    In my case the value it `enp0s31f6`.

* Make the required changes in the Netplan file. `/etc/netplan/00-installer-config.yaml`
  * k8lnode
      ```
      # This is rewritten to assign the static ip to this node by Amit Sengupta
      network:
        version: 2
        renderer: networkd
        ethernets:
          enp0s31f6:
            dhcp4: false
            addresses:
            - 192.168.1.15/24
            gateway4: 192.168.1.1
            nameservers:
              addresses:
              - 8.8.8.8
              - 8.8.4.4  
      ```
   * k8hnode
      ```
      # This is rewritten to assign the static ip to this node by Amit Sengupta
      network:
        version: 2
        renderer: networkd
        ethernets:
          enp0s25:
            dhcp4: false
            addresses:
            - 192.168.1.16/24
            gateway4: 192.168.1.1
            nameservers:
              addresses:
              - 8.8.8.8
              - 8.8.4.4         
      ```
   * k8mnode
      ```
      # This is rewritten to assign the static ip to this node by Amit Sengupta
      network:
        version: 2
        renderer: networkd
        ethernets:
          enp0s31f6:
            dhcp4: false
            addresses:
            - 192.168.1.17/24
            gateway4: 192.168.1.1
            nameservers:
              addresses:
              - 8.8.8.8
              - 8.8.4.4 
      ```
   * `sudo netplan apply` to stick the above changes in network configuration.